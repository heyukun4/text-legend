# 文字传奇 — 后端技术方案

> 关联总方案：MVP 设计方案

## 一、总述

后端采用 **FastAPI + SQLAlchemy + MySQL** 技术栈，以 **分层架构** 组织代码。系统核心职责：认证鉴权、角色管理、挂机战斗结算、装备/背包管理、技能策略配置。

整体设计遵循以下原则：
- **战斗权威**：所有战斗计算在服务端完成，前端只负责展示
- **无状态认证**：JWT 令牌，不依赖服务端 Session，便于后续水平扩展
- **异步优先**：数据库访问和 IO 操作全链路异步

---

## 二、整体架构

### 2.1 架构分层图

![后端整体架构分层图](images/arch-layers.svg)

### 2.2 分层职责速查

| 层 | 目录 | 职责 | 不做什么 |
|----|------|------|----------|
| 中间件 | `middleware/` | CORS、JWT 校验、异常统一响应 | 不处理业务逻辑 |
| 路由 | `routers/` | 参数校验（Pydantic）、调用服务层、组装响应 | 不写业务逻辑 |
| 服务 | `services/` | 全部业务逻辑、事务管理、跨模型操作 | 不直接操作 HTTP |
| 模型 | `models/` | 表结构定义、ORM 关系映射 | 不写业务逻辑 |
| Schema | `schemas/` | 请求/响应数据结构定义、字段校验 | 不写业务逻辑 |

---

## 三、模块设计

### 3.1 模块总览 & 依赖关系

![模块依赖关系图](images/module-deps.svg)

### 3.2 认证模块 (Auth)

**职责：** 用户注册、登录、JWT 令牌签发与校验。

![认证模块流程图](images/auth-flow.svg)

**子功能：**

| 功能 | 输入 | 输出 | 异常 |
|------|------|------|------|
| 注册 | `username, password` | `{token}` | 409 用户名已存在 |
| 登录 | `username, password` | `{token, character}` | 401 用户名或密码错误 |
| JWT 验证 | HTTP Header `Authorization` | 注入 `user_id` 到请求上下文 | 401 Token 无效或过期 |

**JWT 设计：**
- 算法：HS256
- 过期：7 天
- Payload：`{sub: user_id, username: username, exp: timestamp}`
- 不存储到数据库（无状态）

### 3.3 角色模块 (Character)

**职责：** 角色创建、属性查询、属性重算（含装备加成）。

![角色模块设计图](images/character-module.svg)


**职业初始属性：**

| 职业 | HP | MP | 攻击 Min | 攻击 Max | 防御 |
|------|----|----|---------|----------|------|
| 战士 | 100 | 50 | 5 | 10 | 5 |
| 法师 | 60 | 120 | 8 | 15 | 2 |
| 道士 | 80 | 80 | 6 | 12 | 3 |

### 3.4 战斗引擎模块 (Battle Engine) ⭐核心

**职责：** 挂机战斗结算，是系统最核心的模块。包含地图进入、在线 tick 结算、离线批量结算、技能选择、伤害计算、掉落判定。

![战斗引擎Tick结算流程](images/battle-tick-flow.svg)

**Step 1 — 计算轮数：**

```
elapsed = now - last_tick_at

if elapsed > 300s:        ← 离线结算（超过5分钟）
    rounds = elapsed / map.battle_interval
    结算全部轮次，返回汇总
else:                     ← 在线结算
    rounds = max(1, elapsed / map.battle_interval)
    逐轮结算，返回详细日志
```

**Step 2 — 单轮结算流程（_resolve_round）：**

![单轮战斗结算流程](images/battle-round-flow.svg)

**Step 3 — 组装响应：**

```
TickResponse:
  rounds: N
  logs: [BattleLogEntry, ...]       ← 在线返回详细，离线返回汇总
  state_changes:
    exp_gained, gold_gained         ← 增量
    items_gained: [ItemBrief, ...]  ← 新增物品
    hp_change, hp, mp               ← 当前值
    leveled_up: bool                 ← 是否升级
```

**子模块划分：**

```
battle_engine.py
├── class BattleEngine
│   ├── tick()              → 入口：计算轮数 + 分发
│   ├── _resolve_round()    → 单轮结算
│   ├── _select_monster()   → 权重随机选怪
│   ├── _select_skill()     → 策略优先级选技能
│   ├── _calc_damage()      → 伤害公式计算
│   ├── _calc_loot()        → 掉落判定
│   └── _build_response()   → 组装响应
│
└── _character_locks: dict  → asyncio.Lock 按角色防并发
```

### 3.5 背包/装备模块 (Inventory)

**职责：** 背包物品管理、装备/卸下操作（含属性重算）、物品出售。

![背包/装备模块设计图](images/inventory-module.svg)

**装备约束（应用层校验）：**

| 规则 | 校验位置 |
|------|----------|
| 同类型仅一件 equipped | 装备前检查 `SELECT COUNT(*) WHERE type=X AND equipped=true` |
| 角色等级 ≥ 物品需求 | 装备前对比 `character.level >= item.level_require` |
| 只操作自己的物品 | 所有操作校验 `inventory.character_id == current_user_id` |
| 不可出售装备中物品 | 出售前校验 `equipped == false` |

### 3.6 技能策略模块 (Skills)

**职责：** 已学技能列表查询、技能释放策略配置（优先级排序 + 启用/禁用）。

![技能策略模块设计图](images/skills-module.svg)

**技能学习触发：** MVP 阶段角色升级时，由 `battle_engine.tick()` 检测 `leveled_up=true` 后调用 `skill_service.auto_learn(character)`，自动学习该等级对应的新技能。非手动学习，简化交互。

### 3.7 种子数据模块 (Seed Data)

**职责：** 提供地图、怪物、物品、技能的初始数据，以 Python 字典/列表硬编码方式供首次启动或重置时导入。

![种子数据加载流程](images/seed-data-flow.svg)

| 数据表 | 导入方式 | 说明 |
|--------|----------|------|
| items | Python list → 逐条 INSERT | 物品属性固定，无运行时新增 |
| skills | Python list → 逐条 INSERT | 技能属性固定 |
| monsters | Python list → 逐条 INSERT | 怪物属性固定 |
| maps | Python list → 逐条 INSERT | monsters 字段为 JSON `[{"monster_id":1,"weight":70}]` |

---

## 四、数据模型 ER 图

![数据模型ER图](images/er-diagram.svg)

---

## 五、请求生命周期（以 tick 为例）

![请求生命周期](images/request-lifecycle.svg)

---

## 六、总结

### 6.1 模块职责汇总

| 模块 | 核心职责 | 关键文件 |
|------|----------|----------|
| 认证 | 注册/登录/JWT | `auth_service.py`, `routers/auth.py` |
| 角色 | 创建/查询/属性重算 | `character_service.py`, `routers/characters.py` |
| 战斗引擎 ★ | tick结算/技能选择/伤害/掉落/离线 | `battle_engine.py`, `routers/battle.py` |
| 背包 | CRUD/装备校验/卸装/出售 | `inventory_service.py`, `routers/inventory.py` |
| 技能策略 | 列表/优先级/启用禁用/自动学习 | `skill_service.py`, `routers/skills.py` |
| 种子数据 | 初始数据导入 | `seed_data/*.py` |

### 6.2 技术要点

| 要点 | 方案 |
|------|------|
| 异步 | 全链路 async/await（FastAPI + aiomysql + SQLAlchemy async） |
| 事务 | SQLAlchemy AsyncSession，每个请求一个事务，tick 内多表写在同一事务 |
| 并发 | asyncio.Lock 按 character_id 粒度，防止同一角色并发 tick |
| 错误 | 自定义 AppException 体系，全局异常处理器统一 JSON 响应 |
| 安全 | bcrypt 哈希密码、JWT 7天过期、CORS 白名单 |
| 迁移 | Alembic 管理 DDL，种子数据用 Python 脚本导入静态数据 |

### 6.3 扩展预留

MVP 设计为后续扩展预留了空间：
- 新地图/怪物 → 写入 `maps`/`monsters` 表即可，引擎无需修改
- 新职业 → `Character.char_class` 已是 ENUM 可扩展；`skills.skill_class` 同样
- 新装备类型 → `Item.item_type` ENUM 可扩展
- 死亡系统 → `_resolve_round` 中增加 `character.hp <= 0` 检测分支
- PvP/排行榜 → 新增独立模块，不侵入现有引擎
