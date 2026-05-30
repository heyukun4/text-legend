# 文字传奇 — 前端技术方案

> 关联总方案：MVP 设计方案

## 一、技术栈

| 项 | 选型 | 版本 |
|----|------|------|
| 框架 | React | 18.x |
| 语言 | TypeScript | 5.x |
| 构建 | Vite | 5.x |
| 状态管理 | Zustand | 4.x |
| HTTP 客户端 | fetch (原生) + 封装 | — |
| 路由 | React Router | 6.x |
| CSS 方案 | CSS Modules | — |

## 二、项目结构

```
client/
├── src/
│   ├── api/
│   │   ├── client.ts             # fetch 封装（JWT 注入、错误处理）
│   │   ├── auth.ts               # 认证 API
│   │   ├── characters.ts         # 角色 API
│   │   ├── battle.ts             # 战斗 API
│   │   ├── inventory.ts          # 背包 API
│   │   └── skills.ts             # 技能 API
│   │
│   ├── components/
│   │   ├── LoginPage/
│   │   │   ├── LoginPage.tsx
│   │   │   ├── LoginForm.tsx
│   │   │   ├── RegisterForm.tsx
│   │   │   └── LoginPage.module.css
│   │   │
│   │   ├── GameLayout/
│   │   │   ├── GameLayout.tsx
│   │   │   ├── TopBar.tsx
│   │   │   └── GameLayout.module.css
│   │   │
│   │   ├── BattleView/
│   │   │   ├── BattleView.tsx
│   │   │   ├── MapSelector.tsx
│   │   │   ├── PlayerStatus.tsx
│   │   │   ├── BattleLog.tsx
│   │   │   └── BattleView.module.css
│   │   │
│   │   ├── InventoryView/
│   │   │   ├── InventoryView.tsx
│   │   │   ├── ItemList.tsx
│   │   │   ├── EquipSlotGrid.tsx
│   │   │   └── InventoryView.module.css
│   │   │
│   │   ├── SkillStrategyView/
│   │   │   ├── SkillStrategyView.tsx
│   │   │   └── SkillStrategyView.module.css
│   │   │
│   │   ├── CharacterInfoView/
│   │   │   ├── CharacterInfoView.tsx
│   │   │   └── CharacterInfoView.module.css
│   │   │
│   │   └── common/
│   │       ├── NotificationToast.tsx
│   │       └── Loading.tsx
│   │
│   ├── stores/
│   │   └── gameStore.ts          # Zustand store（单一 store，MVP 够用）
│   │
│   ├── types/
│   │   └── index.ts              # 所有 TS 类型/接口定义
│   │
│   ├── hooks/
│   │   ├── useBattleTick.ts      # 挂机 tick 轮询 Hook
│   │   └── useAuth.ts            # 认证状态 Hook
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css                 # 全局样式/变量
│
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 三、路由设计

```
/login          → LoginPage          公开路由
/game           → GameLayout         需认证路由（ProtectedRoute 包裹）
/game?tab=battle     → BattleView    默认
/game?tab=inventory  → InventoryView
/game?tab=skills     → SkillStrategyView
/game?tab=character  → CharacterInfoView
```

面板切换使用 URL query 参数而非嵌套路由，简单直接，便于刷新后保持当前面板状态。

## 四、状态管理（Zustand Store）

```typescript
// gameStore 结构
interface GameState {
  // 数据
  character: Character | null;       // 角色完整状态
  inventory: InventoryItem[];        // 背包物品
  skills: CharacterSkill[];          // 已学技能 + 策略
  maps: GameMap[];                   // 可用地图列表
  currentMapId: number | null;       // 当前挂机地图

  // 战斗状态
  battle: {
    isBattling: boolean;             // 是否正在挂机
    logs: BattleLogEntry[];          // 当前回话的战斗日志
    tickTimerId: number | null;      // setInterval 返回值
  };

  // 通知
  notifications: Notification[];

  // Actions
  initFromServer: () => Promise<void>;        // 登录后初始化
  startBattle: (mapId: number) => Promise<void>;
  stopBattle: () => void;
  tick: () => Promise<void>;                  // 单次 tick
  equipItem: (invId: number) => Promise<void>;
  unequipItem: (invId: number) => Promise<void>;
  sellItem: (invId: number) => Promise<void>;
  updateSkillStrategy: (strategies: SkillStrategy[]) => Promise<void>;
  addNotification: (n: Notification) => void;
  removeNotification: (id: string) => void;
}
```

### 状态更新策略

- `tick()` 返回的 `state_changes` 直接合并到 store，不重新请求全量数据
- 装备/卸下/出售操作在 API 返回成功后局部更新 store，减少请求
- `initFromServer()` 仅在登录或手动刷新时调用，一次性拉取全量

## 五、API 客户端封装

```typescript
// api/client.ts
const BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8000';

async function request<T>(path: string, options?: RequestInit): Promise<T> {
  const token = localStorage.getItem('token');
  const res = await fetch(`${BASE_URL}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...(token ? { 'Authorization': `Bearer ${token}` } : {}),
      ...options?.headers,
    },
  });

  if (res.status === 401) {
    localStorage.removeItem('token');
    window.location.href = '/login';
    throw new Error('登录已过期');
  }

  if (!res.ok) {
    const error = await res.json().catch(() => ({}));
    throw new Error(error.detail || `请求失败 (${res.status})`);
  }

  return res.json();
}
```

## 六、挂机循环 Hook

```typescript
// hooks/useBattleTick.ts
function useBattleTick() {
  const { battle, tick, stopBattle } = useGameStore();

  useEffect(() => {
    if (!battle.isBattling) return;

    // 立刻 tick 一次
    tick();

    // 每 3 秒 tick
    const id = window.setInterval(tick, 3000);
    battle.tickTimerId = id;

    return () => {
      clearInterval(id);
      battle.tickTimerId = null;
    };
  }, [battle.isBattling]);

  // 页面关闭时清理
  useEffect(() => {
    const handleUnload = () => stopBattle();
    window.addEventListener('beforeunload', handleUnload);
    return () => window.removeEventListener('beforeunload', handleUnload);
  }, []);
}
```

## 七、核心组件说明

### 7.1 BattleView（挂机面板）

| 子组件 | 职责 |
|--------|------|
| MapSelector | 下拉选择地图，切换时调用 `enterMap()` 重置挂机 |
| PlayerStatus | HP/MP/EXP 进度条 + 等级/攻击力/防御力数值显示 |
| BattleLog | 滚动列表，最新日志在上，最多保留 100 条避免 DOM 膨胀 |
| SkillAnimation | 技能释放时的 CSS 动画（闪一下技能名或简短动效） |

### 7.2 InventoryView（背包面板）

| 子组件 | 职责 |
|--------|------|
| EquipSlotGrid | 4 个装备槽位（武器/衣服/头盔/戒指），显示已装备物品或空槽 |
| ItemList | 可筛选类型的物品列表，每项显示名称/品质色/属性/操作按钮 |
| ItemActionButtons | 装备/卸下/出售按钮，根据物品类型和当前装备状态动态显示 |

### 7.3 SkillStrategyView（技能策略面板）

- 展示已学技能列表（按 `strategy_order` 排序）
- 每条显示：技能名、描述、MP 消耗、冷却时间、优先级序号
- 支持"上移/下移"调整优先级（MVP 用按钮代替拖拽，降低实现复杂度）
- 每条带启用/禁用开关

## 八、类型定义

```typescript
// types/index.ts（核心类型）

type CharacterClass = 'warrior' | 'mage' | 'taoist';
type ItemType = 'weapon' | 'armor' | 'helmet' | 'ring' | 'consumable';
type ItemQuality = 'common' | 'uncommon' | 'rare' | 'epic' | 'legendary';

interface Character {
  id: number;
  name: string;
  class: CharacterClass;
  level: number;
  exp: number;
  hp: number;
  maxHp: number;
  mp: number;
  maxMp: number;
  attackMin: number;
  attackMax: number;
  defense: number;
  gold: number;
  currentMapId: number | null;
}

interface InventoryItem {
  id: number;
  itemId: number;
  name: string;
  type: ItemType;
  quality: ItemQuality;
  attackMin: number;
  attackMax: number;
  defense: number;
  levelRequire: number;
  sellPrice: number;
  quantity: number;
  equipped: boolean;
}

interface GameMap {
  id: number;
  name: string;
  description: string;
  levelRequire: number;
  battleInterval: number;
  unlockedDefault: boolean;
}

interface CharacterSkill {
  id: number;
  skillId: number;
  name: string;
  description: string;
  mpCost: number;
  cooldown: number;
  damageRatio: number;
  strategyOrder: number;
  enabled: boolean;
}

interface BattleLogEntry {
  round: number;
  action: 'attack' | 'skill' | 'kill' | 'damage_taken';
  actor: 'player' | 'monster';
  damage?: number;
  skillName?: string;
  monsterName?: string;
  monsterHpLeft?: number;
  playerHpLeft?: number;
  rewards?: {
    exp: number;
    gold: number;
    items?: { id: number; name: string; quality: ItemQuality }[];
  };
}

interface TickResponse {
  rounds: number;
  logs: BattleLogEntry[];
  stateChanges: {
    expGained: number;
    goldGained: number;
    itemsGained: { id: number; name: string; quality: ItemQuality }[];
    hpChange: number;
    hp: number;
    mp: number;
    leveledUp: boolean;
  };
}
```

## 九、错误处理 & 边界情况

### 9.1 网络异常

```
tick 失败 → Toast 提示 + 暂停定时器 + 10 秒后重试 1 次
         → 重试成功 → 恢复定时器
         → 重试失败 → 提示用户手动刷新
```

### 9.2 认证过期

```
任何 API 返回 401 → 清除 token + 跳转 /login + Toast "登录已过期，请重新登录"
```

### 9.3 空状态

| 场景 | 展示 |
|------|------|
| 背包空 | "暂无物品，去挂机打怪吧" |
| 无已学技能 | "升级后可学习技能" |
| 无可选地图 | "暂无可用地图" |
| 战斗日志空 | "尚未开始挂机，选择地图开始吧" |

### 9.4 并发安全

- `tick()` 内部加 `isTicking` 标志位，上次 tick 未返回前不发送新请求
- 切换地图时先 `stopBattle()` 清理旧定时器，再 `startBattle()` 建立新的挂机状态
- 装备/卸下操作后，不等下次 tick 直接本地重算属性，避免短暂的不一致

## 十、构建配置

```typescript
// vite.config.ts 关键配置
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',  // 开发时代理到 FastAPI
        changeOrigin: true,
      },
    },
  },
  build: {
    outDir: 'dist',
    sourcemap: false,
  },
});
```
