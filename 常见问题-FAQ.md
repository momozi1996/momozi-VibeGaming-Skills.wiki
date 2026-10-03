# 常见问题 FAQ

## 安装与运行

**Q：安装后找不到 skill？**
A：检查 ① 小写文件夹 / ID；② 是否多嵌套了一层同名目录；③ 整个 `assets/` 是否齐全；④ Agent 实际技能目录与重扫机制。可先直接读取 `SKILL.md` 使用。

**Q：只有源码、没有画面？**
A：保持本地服务运行，通过 **HTTP** 打开。只有 `huochegame` 明确支持直接双击离线 HTML；moshou / 变体需先安装和构建。修改源码后**不要误看旧 dist**。

**Q：输出目录已存在？**
A：脚本为防覆盖而停止。新建一个不同路径；续作在已有工程里增量修改，不要再次 create/play。

**Q：macOS 的 `/tmp` 或符号链接路径被工具拒绝？**
A：这些生成器采取严格符号链接保护。请使用工作区的真实路径，例如 `~/game-projects/新目录`；不要为方便删除安全检查。

**Q：哈希不符或缺素材？**
A：重新取完整分发文件；检查是否遗漏 Git LFS / 分片。不要改 manifest"消除错误"，不要随意换 CDN 或生成占位素材。

---

## 大文件

**Q：yimoGame / quanwangGame 下载下来是 404 或不能用？**
A：这两个包因 GitHub 单文件 100MB 限制，以分片形式存放在 `bigfiles-split/`。执行：
```bash
cd bigfiles-split && bash restore.sh
```
生成 `.restored/` 目录并自动校验 SHA-256，再用还原出的文件安装。详见 [快速开始](Quick-Start)。

---

## 运行环境

**Q：需要什么环境？**
A：Python 3.9+ 与支持 WebGL 的浏览器（推荐 Chrome）。3D 包请启用硬件加速。部分包开发需 Node 20.19+ / 22 LTS。具体见各包 `使用说明.md`。

**Q：手机能玩吗？**
A：各包支持范围不同。四款 2D 与格斗推荐**横屏**；格斗触控只控制 P1，P2 需数字小键盘。**csgame 与 wangzhegame 仅桌面键鼠，无触屏**；huochegame 有触屏踏板，但实体手机尚未全面实测。

---

## 运行 / 构建

**Q：`npm ci` 很慢或失败？**
A：首次安装需要网络或已有缓存。没有完整离线 npm 缓存时，请联网后重试；不要擅自 `npm update`。部分包（quanwang / yimo）提供随包离线缓存，用各自脚本安装。

**Q：端口被占用？**
A：换端口，如 `--port 0`（自动选空闲端口）。不要结束其他项目进程。

**Q：改完源码画面没变？**
A：需在 OUT 重新 `npm run build` 或 `node build.mjs` 后再启动；不要直接看旧 dist。

---

## 玩法与能力

**Q：能做官方魔兽 / 伊莫 / 拳皇 / CS2 / 王者荣耀完整版吗？**
A：不能这么表述。这里是**有限范围的单人原型、赛车/小游戏或两角色原创素材格斗 Demo**，没有官方授权、MMO 服务器、联网回滚等。

**Q：环境音怎么开？**
A：各包默认关闭声音（尊重减少动态效果的系统偏好），只在你主动点击后播放。

---

## 版权与商用

**Q：可以商用 / 公开转载整个包吗？**
A：不能一概回答可以。本仓库采用**分层授权**：自有代码与原创内容为 MIT；随包第三方内容按各自许可；`wangzhegame` 等含 Riot 专有素材，**仅供本地演示与学习，不含任何官方授权，不可商用或再分发**。

**Q：怎么看某个包能不能用？**
A：逐包权利清单见主仓库 [docs/RIGHTS.md](https://github.com/momozi1996/momozi-VibeGaming-Skills/blob/main/docs/RIGHTS.md)。发布前请完成对应代码与素材授权确认。

---

## 贡献

**Q：怎么报 Bug 或提建议？**
A：见 [Contributing](Contributing)。提交时附 skill ID、OS、浏览器、复现命令与截图。

---

*未覆盖到你的问题？欢迎到仓库 [Issues](https://github.com/momozi1996/momozi-VibeGaming-Skills/issues) 提问。*