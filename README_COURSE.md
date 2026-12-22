# SwimComposer 官方演示的课程部署

本仓库是 **IEEE VIS 2026 Full Paper / IEEE TVCG (in press)**
*Authoring Narrative Visualization in Motion: Visual Storytelling in Swimming Videos*
的官方交互演示的课程部署副本。系统、界面、源码与视觉素材归原作者所有；
本次工作只做独立部署、运行验收及课程汇报，不将应用宣称为原创实现。

**打开系统**：https://jkpink.github.io/swimcomposer-demo/

## 来源与许可

- 上游：https://github.com/nemozjh/SwimComposer ，固定提交 `553fe0d8a6e625a071ac1eedbb664628ae3dc0d2`（2026-10-13）。
- 部署范围：上游 `swimcomposer_sourcecode/` 原样复制，根目录另加课程 README、`.nojekyll`，并保留上游 `LICENSE` 与 `NOTICE.txt`。未修改交互应用的源码、界面或演示数据。
- 原创 SwimComposer 代码的 MIT License 与署名保留在 [LICENSE](LICENSE)；第三方库、示范视频与视觉资产的独立说明见 [NOTICE.txt](NOTICE.txt)。演示媒体不是重新授权为 MIT。
- 部署操作不表示收录于官方可复现徽章列表，也不改变论文/出版商材料各自的权利归属。

## 使用

纯静态文件，无需安装、登录、API key、模型或后端。演示通过 GitHub Pages 提供；
也可在本机仓库目录运行 `python3 -m http.server 8000 --bind 127.0.0.1` 后打开
http://127.0.0.1:8000/ 。内置示范比赛和预设保存在 `assets/competitions/`、`assets/presets/`；
页面中的 EXPORT 由浏览器内应用自身生成，本仓库没有新增服务器或追踪能力。
官方完整数据准备管线不在本部署副本中；界面展示的是作者提供的 compact demonstration race。

## 实测与课堂说明

测试证据与课程材料由部署者单独保存，不放在本网站中作为应用功能。
官方部署地址为 https://nemozjh.github.io/SwimComposer/ （另见作者仓库 README）。
本仓库地址仅为课程演示用的独立部署。
