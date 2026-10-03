# 快速开始 Quick Start

> 目标：**5 分钟内，从拿到仓库到玩上一款游戏。**

第一次尝试，推荐选 **huochegame（云海电车）**：最轻、可双击离线玩，无需 npm。

---

## 第 0 步：准备环境

| 需要 | 版本 |
|---|---|
| Python | 3.9+ |
| 浏览器 | Chrome（已启用硬件加速；现代 Edge / Safari 也可） |
| Node.js（仅部分包需要） | Node 20.19+ / 22 LTS |

> 3D 包建议开启浏览器硬件加速。csgame 与 wangzhegame 仅支持桌面键鼠。

---

## 第 1 步：选择并取得游戏包

从仓库根目录取得 ZIP 及同名 `.zip.sha256` 校验文件。每个独立包都是一个完整 skill。

### ⚠️ 大文件说明（yimoGame / quanwangGame 必看）

`yimoGame.zip`（163MB）与 `quanwangGame.zip`（165MB）因 GitHub 单文件 100MB 限制，以分片形式存放在 `bigfiles-split/`。**不要直接点仓库里的 .zip 链接（会 404）**，请先还原：

```bash
cd bigfiles-split
bash restore.sh
# 生成 .restored/ 目录，内含还原后的原始文件，并自动校验 SHA-256
```

再用还原出的 `.restored/yimoGame.zip`、`.restored/quanwangGame.zip` 继续安装。

---

## 第 2 步：校验完整性（强烈建议）

```bash
# macOS
shasum -a 256 -c huocheGame.zip.sha256
# Linux
sha256sum -c huocheGame.zip.sha256
# Windows PowerShell
Get-FileHash .\huocheGame.zip -Algorithm SHA256   # 对照 .sha256 中的值
```

哈希用于检测下载损坏或内容变更，不是作者签名。

---

## 第 3 步：安装 skill

解压得到小写名称的目录（例如 `huochegame/`），把**整个目录**复制到 Agent 的技能目录：

- **Codex**：`$CODEX_HOME/skills/`（未设置时通常为 `~/.codex/skills/`）
- **其他 Agent**：按其文档指定的技能目录

正确结构（不要多嵌套一层同名目录）：

```text
<你的Agent技能目录>/
└── huochegame/
    ├── SKILL.md
    ├── agents/
    ├── assets/
    ├── references/
    └── scripts/
```

> 也可以从完整仓库安装（自动校验+复制，不联网）：见仓库 README「方式二」。

---

## 第 4 步：在聊天框调用

```text
使用 $huochegame，在新目录 my-cloudline 完整生成云间慢行。
保留群岛、电车、手动驾驶、停站换客、工坊改装与存档，直接启动让我玩。
```

Agent 会读取 skill、生成独立项目并启动本地游戏。

> 安装 skill 不是运行游戏本身；调用后由 Agent 执行生成/启动步骤。

---

## 第 5 步：直接运行（不经过模型）

先令 `KIT` 指向**一个完整 skill 的目录**，`OUT` 指向**工作区中尚不存在的新目录**：

```bash
KIT="/实际路径/huochegame"
OUT="$HOME/game-projects/my-new-game"
```

然后按包类型运行（macOS / Linux 示例；Windows 把 `python3` 改成 `py -3`）：

**云海电车 huochegame（推荐第一次）**
```bash
python3 "$KIT/scripts/game.py" play --out "$OUT" --port 4430
# 打开 http://127.0.0.1:4430/cloudline.html
# 也可以直接双击生成的 cloudline.html 完全离线游玩
```

**四款 2D 包（survivor / towerdefense / platform / farm）**
```bash
python3 "$KIT/scripts/game.py" create --out "$OUT"
python3 "$OUT/start.py" --port 4310
# 打开 http://127.0.0.1:4310/
```

**格斗 quanwanggame**
```bash
python3 "$KIT/scripts/game.py" play --out "$OUT" --port 4496
# 打开 http://127.0.0.1:4496/
```

**战术 FPS csgame**
```bash
python3 "$KIT/scripts/game.py" play --out "$OUT" --port 4410
# 打开 http://127.0.0.1:4410/，点击 DEPLOY TO SITE
```

**单机 MOBA wangzhegame**
```bash
python3 "$KIT/scripts/game.py" play --out "$OUT" --port 4422
# 打开 http://127.0.0.1:4422/
```

**3D 萌宠 yimogame**
```bash
python3 "$KIT/scripts/reproduce.py" play --out "$OUT" --port 4493
# 打开 http://127.0.0.1:4493/
```

**猫猫赛车 / 奇幻 / allgame（需 npm）**
```bash
python3 "$KIT/scripts/project.py" create --mode exact --out "$OUT"
cd "$OUT" && npm ci --no-audit --no-fund && npm run build && npm run dev -- --host 127.0.0.1 --port 4301 --strictPort
# 打开 http://127.0.0.1:4301/
```

> 以上服务需保持运行，Ctrl+C 停止。**这些 localhost 地址是运行命令后的本机地址，不是面向所有读者的在线演示链接。**

---

## 快捷键速查（常用）

- **WASD / 方向键**：移动
- **鼠标拖动**：观察视角 · **滚轮**：缩放/前进
- **Esc / P**：暂停
- 各包详细键位见对应包的 `使用说明.md`

---

## 下一步

- 想玩其他游戏 → [游戏指南 Game Guides](Game-Guides)
- 想自己做一个 → [从零做一个新游戏](Make-a-New-Game)
- 遇到问题 → [FAQ](FAQ)