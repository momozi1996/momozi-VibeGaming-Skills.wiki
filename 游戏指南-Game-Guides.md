# 游戏指南 Game Guides

> 12 个独立包，每包都是一个完整 skill。每页统一模板：**这是什么 / 怎么装 / 怎么玩 / 怎么改 / 已知限制**。

## 完整目录

| # | 包 | 调用 ID | 类型 | ZIP | 离线 | 详细 |
|---|---|---|---|---|---|---|
| 1 | [maomao3dgame](#1-maomao3dgame--猫猫卡丁车) | `$maomao3dgame` | 3D 猫猫卡丁车 | 17.3 MiB | ✅ dist | [说明](../wangzheGame-使用说明.md) |
| 2 | [moshougame](#2-moshougame--奇幻冒险) | `$moshougame` | 3D 奇幻冒险 | 27.1 MiB | 需构建 | [说明](../使用说明.md) |
| 3 | [allgame](#3-allgame--赛车冒险双基础) | `$allgame` | 赛车+冒险双基础 | 44.4 MiB | 分基础 | [说明](../allGame-使用说明.md) |
| 4 | [survivorgame](#4-survivorgame--月灯守夜人) | `$survivorgame` | 生存割草 | 0.8 MiB | ✅ | [说明](../创作游戏-使用说明.md) |
| 5 | [towerdefensegame](#5-towerdefensegame--灯火小径) | `$towerdefensegame` | 塔防 | 0.8 MiB | ✅ | [说明](../创作游戏-使用说明.md) |
| 6 | [platformgame](#6-platformgame--云屿邮差) | `$platformgame` | 平台跳跃 | 0.6 MiB | ✅ | [说明](../创作游戏-使用说明.md) |
| 7 | [farmgame](#7-farmgame--风物小园) | `$farmgame` | 农场经营 | 0.8 MiB | ✅ | [说明](../创作游戏-使用说明.md) |
| 8 | [yimogame](#8-yimogame--风栖原野) | `$yimogame` | 3D 萌宠探索 | 163.3 MiB · 分片 | ✅ | [说明](../yimoGame-使用说明.md) |
| 9 | [quanwanggame](#9-quanwanggame--霓虹对决) | `$quanwanggame` | 2D 街机格斗 | 165.2 MiB · 分片 | ✅ | [说明](../quanwangGame-使用说明.md) |
| 10 | [csgame](#10-csgame--战术fps) | `$csgame` | 3D 战术 FPS | 17.5 MiB | ✅ | [说明](../CSGame-使用说明.md) |
| 11 | [huochegame](#11-huochegame--云间慢行) | `$huochegame` | 3D 电车驾驶 | 7.8 MiB | ✅ 单文件 | [说明](../huocheGame-使用说明.md) |
| 12 | [wangzhegame](#12-wangzhegame--峡谷演武) | `$wangzhegame` | 单机 5v5 MOBA | 29.4 MiB | ✅ | [说明](../wangzheGame-使用说明.md) |

---

### 1. maomao3dgame — 猫猫卡丁车

- **这是什么**：3D 猫猫卡丁车。选人、漂移、道具、完赛、触屏、摄影。
- **怎么装**：`$CODEX_HOME/skills/` 安装 `maomao3dgame/`。exact 有预编译 dist，可 `python3 -m http.server 4301 --directory dist` 直接玩。
- **怎么玩**：选角色 → 驶入赛道 → 漂移+道具 → 完赛。支持触屏。
- **怎么改**：换主题可用 `sakura` 换肤；改树木、赛道地标、UI 需改源码后 `npm run build`。
- **已知限制**：变体需 npm；首次构建需网络或已有缓存。

---

### 2. moshougame — 奇幻冒险

- **这是什么**：3D 第三人称奇幻任务。战斗、采集、任务、奖励、存档。
- **怎么装**：安装 `moshougame/`，首次需安装依赖并构建。
- **怎么玩**：移动战斗 → 采集 → 接交任务 → 领奖励 → 存档。
- **怎么改**：庭院/森林场景、角色、任务内容均可改；改后重新构建。
- **已知限制**：基线不含 dist，首次需要 npm 网络。

---

### 3. allgame — 赛车冒险双基础

- **这是什么**：同一个 skill 内含 `racing` 与 `adventure` 两套可改造的 3D 基础，适合延展相近玩法。
- **怎么装**：安装 `allgame/`，用 `game.py create --family racing|adventure` 选择基础。
- **怎么玩**：赛车或第三人称冒险，具体玩法随基础不同。
- **怎么改**：选择基础后，在生成项目内改场景/角色/机制，重新构建。
- **已知限制**：不是要求它凭空同时实现所有游戏类型。

---

### 4. survivorgame — 月灯守夜人

- **这是什么**：生存割草。自动攻击、升级选卡、冲刺星环、首领终局。
- **怎么装**：`game.py create --out "$OUT"` + `start.py`。无需 npm。
- **怎么玩**：生存战斗 → 升级选卡 → 撑到首领终局。
- **怎么改**：支持主题 `moon` / `ember`。
- **已知限制**：标题选项不会自动生成新人物或关卡。

---

### 5. towerdefensegame — 灯火小径

- **这是什么**：塔防。建塔、升级拆除、完整敌潮、胜负结算。
- **怎么装**：`game.py create --out "$OUT"` + `start.py`。无需 npm。
- **怎么玩**：村庄路线 → 建塔 → 升级 → 抵御敌潮 → 结算。
- **怎么改**：支持主题 `lantern` / `snow`。
- **已知限制**：无。

---

### 6. platformgame — 云屿邮差

- **这是什么**：平台跳跃。三关、二段跳、收集、敌人、检查点、钥匙、终点。
- **怎么装**：`game.py create --out "$OUT"` + `start.py`。无需 npm。
- **怎么玩**：跑跳 → 收集 → 过关 → 抵达终点。
- **怎么改**：支持主题 `cloud` / `dusk`。
- **已知限制**：无。

---

### 7. farmgame — 风物小园

- **这是什么**：农场经营。种植浇水、生长收获、售卖订单、修缮、存档。
- **怎么装**：`game.py create --out "$OUT"` + `start.py`。无需 npm。
- **怎么玩**：种田 → 浇水 → 收获 → 接订单 → 修缮小镇。
- **怎么改**：支持主题 `spring` / `autumn`。
- **已知限制**：无。

---

### 8. yimogame — 风栖原野

- **这是什么**：3D 萌宠探索。3D 角色场景、捕捉、伙伴联结、地图图鉴、委托通关、存档。
- **怎么装**：⚠️ 大文件分片，先 `bash restore.sh` 还原，再 `reproduce.py play`。无需 npm 即可玩。
- **怎么玩**：探索 → 捕捉 → 联结变身 → 完成委托 → 通关。
- **怎么改**：开发需 `reproduce.py install --project "$OUT"`（使用随包离线缓存）。
- **已知限制**：含官方 Steam 研究图，公开再分发需确认权利（见 RIGHTS.md）。

---

### 9. quanwanggame — 霓虹对决

- **这是什么**：2D 街机格斗。原生角色动画、街机选人、人机/双人/训练、必杀连击、回合胜负。
- **怎么装**：⚠️ 大文件分片，先 `bash restore.sh` 还原，再 `game.py play`。
- **怎么玩**：选人 → 对战（人机/双人/训练）→ 必杀连击 → 回合胜负。
- **怎么改**：开发需 `node "$KIT/scripts/install-offline.mjs" "$OUT"`。
- **已知限制**：格斗触控只控制 P1；P2 需数字小键盘；推荐横屏。

---

### 10. csgame — 战术 FPS

- **这是什么**：3D 单人战术 FPS。原创沙色院落、1对3 AI、买枪、狙击、拆弹、回合胜负。
- **怎么装**：`game.py play --out "$OUT" --port 4410`。只需 Python + WebGL2 桌面浏览器 + 键鼠。
- **怎么玩**：WASD 移动 / 鼠标瞄准 / 左键射击 / 右键开镜 / R 换弹 / 1-2 切枪 / E 拆弹 / B 买枪 / Tab 记分 / Esc 暂停。点击 **DEPLOY TO SITE**。
- **怎么改**：改源码后在 OUT 执行 `npm ci` + `npm run build`。
- **已知限制**：仅桌面键鼠，无触屏；COUNTERLINE 为致敬演示，不代表 Valve 授权。

---

### 11. huochegame — 云间慢行

- **这是什么**：3D 群岛电车。手动驾驶、停站换客、奖励、工坊改装。
- **怎么装**：`game.py play --out "$OUT" --port 4430`。也可直接双击生成的 `cloudline.html` 完全离线游玩，无需 npm。
- **怎么玩**：W/↑ 动力，S/↓/空格 制动，←/→ 环绕相机，V 视角，E 车门，M 静音，Esc/P 暂停；有触屏踏板。
- **怎么改**：改源码后在 OUT 运行 `node build.mjs`，不需要 npm 依赖。
- **已知限制**：HTTP / file 存档域不同。

---

### 12. wangzhegame — 峡谷演武

- **这是什么**：单机 5v5 MOBA。五英雄、三路 AI 与兵线、技能、商店、推塔、枢纽胜负。
- **怎么装**：`game.py play --out "$OUT" --port 4422`。Python 直接服务 dist，必须 HTTP 根路径，不能双击 HTML。
- **怎么玩**：默认 WASD/方向键移动，1–4 技能，F/G 闪现/治疗；C 切经典 QWER+D/F，P 商店，B 回城。
- **怎么改**：改源码后在 OUT 执行 `npm ci` + `npm run build`（Node 20.19+）。
- **已知限制**：⚠️ **含 Riot 专有插画/头像/技能装备图标/JSON 及派生素材，仅供本地演示与学习，不含 Riot 授权，不可商用或再分发。** 仅桌面键鼠，无触屏，无多人服务。