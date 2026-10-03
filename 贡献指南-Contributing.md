# 贡献指南 Contributing

> 欢迎提供具体的运行问题、游戏创作需求和改进建议。提交问题时请附上 skill ID、操作系统、浏览器、复现命令和必要截图，**不上传密钥、私人存档或完整依赖目录**。

---

## 我可以贡献什么

- 🐛 **报 Bug / 提改进**：游戏运行问题、创作需求、文档建议
- 🎨 **新增游戏包**：把一个新玩法做成完整 skill
- 📖 **完善文档**：改说明、写教程、更新 wiki

---

## 报告问题（最简单）

1. 在仓库 [Issues](https://github.com/momozi1996/momozi-VibeGaming-Skills/issues) 新建 issue
2. 用模板填写，务必包含：
   - 使用的 **skill ID**（如 `huochegame`）
   - **操作系统 + 浏览器**及版本
   - **复现命令**与必要的**截图**
   - 期望行为 vs 实际行为

> 不要上传：API 密钥、私人存档、完整 `node_modules` 目录。

---

## 新增一个游戏包（进阶）

每个包都是一套完整 skill，新增时请保持与现有包一致的结构：

```text
skills/<id>/
├── SKILL.md               # 主指令，Agent 从这里开始
├── agents/openai.yaml     # 展示元信息（可选）
├── assets/                # 源码、美术、字体、声音
├── references/            # 玩法/美术/工程/坑点等指引
├── scripts/               # 生成、启动、校验工具
└── SKILL-MANIFEST.json    # 包清单
```

**新增流程**

1. 从仓库根目录 fork + clone
2. 复制一个最接近的现有包作为模板
3. 替换玩法 / 美术 / 场景，**确认玩法闭环成立**
4. 补 `package.json`、`SKILL-MANIFEST.json`、`使用说明.md`、`references/rights.md`
5. 运行 `python3 scripts/audit_packages.py --check-lock` 自检
6. 更新 `packages.json`、`release-manifest.json`、README 游戏目录表
7. 提交 PR

> ⚠️ **新增包务必处理权利**：原创内容写明权属与许可证；第三方素材给出许可依据。见 [版权注意](#版权注意)。

---

## 维护 / 发布（维护者）

- **版本冻结**、**干净导出**、**公开分发检查**：见主仓库 [docs/PUBLISHING.md](https://github.com/momozi1996/momozi-VibeGaming-Skills/blob/main/docs/PUBLISHING.md)
- **校验整套仓库**：
  ```bash
  python3 scripts/audit_packages.py --check-lock
  ```
  它检查 ZIP、源目录、调用 ID、文档链接和发行清单，**不替代实际试玩**。
- **新增/修改包后**：重新打 ZIP 并生成 `.sha256`，同步更新 `packages.json` 与 `release-manifest.json`。**不要**只改文件而沿用旧哈希。

---

## 版权注意

- 新增的包若含**第三方素材**（研究图、Riot 素材、字体、npm 依赖），必须给出许可依据，不可自动视为全仓授权。
- 分层授权说明见 [LICENSE.md](https://github.com/momozi1996/momozi-VibeGaming-Skills/blob/main/LICENSE.md)。
- 逐包权利清单见 [docs/RIGHTS.md](https://github.com/momozi1996/momozi-VibeGaming-Skills/blob/main/docs/RIGHTS.md)。
- 具体使用范围以权利人实际授权及适用法律为准。

---

## 代码规范（简要）

- 保持与现有包一致的结构与命名（安装目录 / 调用 ID 统一小写）
- 不擅自 `npm update`（依赖锁定）
- 不修改 skill 里的"冻结参考工程"，改动在新项目目录中进行