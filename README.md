# 文字传奇 — 放置挂机网页游戏

以经典传奇为题材的放置挂机网页游戏。玩家选择职业后进入地图自动战斗，升级、刷装备、配置技能策略，享受数值成长的乐趣。

## 技术栈

| 层 | 技术 |
|----|------|
| 前端 | React + TypeScript + Vite |
| 后端 | Python FastAPI |
| 数据库 | MySQL |
| 认证 | JWT + bcrypt |

## 快速开始

```bash
# 前端
cd client
npm install
npm run dev        # → http://localhost:3000

# 后端
cd server
pip install -r requirements.txt
uvicorn app.main:app --reload   # → http://localhost:8000

# 数据库
# 创建 MySQL 数据库 text_legend，启动服务后种子数据自动导入
```

## 设计文档

| 文档 | 说明 |
|------|------|
| [MVP 总体方案](docs/superpowers/specs/text-legend-design.md) | 项目简介 / 前置调研 / 业务流程 / 技术选型 / 里程碑 |
| [前端技术方案](docs/superpowers/specs/text-legend-frontend-tech.md) | React + TS + Zustand 组件/状态/路由设计 |
| [后端技术方案](docs/superpowers/specs/text-legend-backend-tech.md) | FastAPI 分层架构 / 模块设计 / 战斗引擎 / ER 图 |
| [UI 设计方案](docs/superpowers/specs/text-legend-ui-design.md) | 暗色传奇主题 / 页面布局 / 交互规范 / 色彩体系 |

## MVP 功能

- **职业**：架构支持战/法/道三职业，MVP 先实现战士
- **挂机战斗**：选择地图 → 自动循环打怪 → 后端权威结算
- **装备系统**：武器/衣服/头盔/戒指 4 类型 × 5 品质
- **技能策略**：配置技能释放优先级和开关
- **离线收益**：上线时自动结算离线期间的战斗收益

## 项目结构

```
text-legend/
├── client/          # 前端 React SPA
├── server/          # 后端 FastAPI
└── docs/            # 设计文档
    └── superpowers/
        └── specs/   # 规格方案 + SVG 架构图
```

## MVP 里程碑

1. **项目初始化 + 认证系统** — 脚手架 / 注册登录 / JWT
2. **角色系统 + 基础数据** — 创建角色 / 种子数据导入
3. **战斗引擎 + 挂机循环** — 在线 tick 结算 / 离线收益
4. **装备/背包系统** — 查看 / 装备 / 卸下 / 出售
5. **技能策略系统** — 优先级排序 / 启用禁用
6. **整合测试 + 打磨** — 全流程联调 / 错误处理 / UI 优化
