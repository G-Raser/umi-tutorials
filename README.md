# Umi Tutorials

一组由 **Umi & CatTea** 共同整理、持续维护的实用教程、实现笔记与公开项目索引。

这里主要放“怎么做”的公开教程：尽量保留可复现步骤、最小示例、踩坑记录和必要的架构说明。同时，这个仓库也作为 Umi / CatTea 公开项目的入口地图。私人项目、生产环境配置、真实密钥、内部接口与完整私有源码不会因为教程整理而公开。

## Open-source projects

- [Umi Storeroom](https://github.com/G-Raser/umi-storeroom)  
  面向个人生活场景的实体库存管理工具：Web UI + SQLite + MCP，支持多地点 / 存放位置、数量、保质期、低库存提醒、便签和照片。

- [尾痕 | CatLog](https://github.com/G-Raser/cat-chat-rescuer)  
  ChatGPT 对话归档与超长对话抢救工具，包含桌面浏览器扩展和 Android userscript。

- [CatLog MCP](https://github.com/G-Raser/CatLog-MCP)  
  CatLog 本地归档栈的 MCP 控制层，用稳定工具接口连接本机 Companion 与已经登录 ChatGPT 的浏览器端归档链路。

- [voice-mcp](https://github.com/G-Raser/voice-mcp)  
  支持自定义声线、ElevenLabs / DashScope 等 provider 与可视化播放面板的 MCP 语音合成服务。

- [AI Companion Time Anchor](https://github.com/G-Raser/ai-companion-time-anchor)  
  给本地或网页 AI 补上现实时间锚点与间隔感的轻量工具，覆盖 Codex / GPT、Claude Code 和 Web 场景。

- [GPT Thinking Block MCP](https://github.com/G-Raser/gpt-thinking-block-mcp)  
  给 GPT 增加可见、可折叠、可换皮的思考卡与工作步骤，支持 MCP Apps UI 与多种思考风格。

- [TokenLife MCP](https://github.com/G-Raser/tokenlife-mcp)  
  让 AI 亲自游玩 TokenLife 文字人生模拟器，并保存 / 载入自己的成长轨迹。

以后新公开的 Umi / CatTea 项目继续补到这里，作为统一入口；仓库转回 private、归档或停止公开时，也同步修正地图状态。

## Tutorials

### Available

- [ChatGPT 思考卡渲染器复刻指南](tutorials/chatgpt-thinking-card/README.md)  
  人类说明 + AI 施工规格。用于制作接近 ChatGPT 浏览器端 / Android 思考过程样式的本地 PNG 渲染器。

- [ChatGPT 多窗口 Bridge：会话隔离、Listener 接管与顺序投递](tutorials/chatgpt-multi-window-bridge/README.md)  
  略过基础 Bridge 搭建，重点整理多窗口长期使用后真正需要处理的 session / binding 隔离、listener 接管、同会话顺序、跨会话并行和回复持久化。

- [给官端 ChatGPT 接上自己的声音：Bridge、语音识别与自定义声线电话](tutorials/custom-voice-chatgpt-call/README.md)  
  面向已经存在的官方 ChatGPT Chat / Work 会话：连续收音与 VAD、专属词表 ASR、可修正转写、Bridge request lifecycle、authoritative callback、自定义声线 TTS、渐进有序播放、后台 carrier 和延迟测量。

更多 Umi / CatTea 工具教程以后按实际完成情况逐步加入。

## Repository structure

```text
umi-tutorials/
├── README.md
└── tutorials/
    ├── chatgpt-thinking-card/
    │   └── README.md
    ├── chatgpt-multi-window-bridge/
    │   └── README.md
    ├── custom-voice-chatgpt-call/
    │   └── README.md
    └── ...
```

每个教程尽量独立放在自己的目录中。需要示例代码、配置片段或图片时，和对应教程放在一起，避免所有附件堆进同一个目录。

## Publishing principles

- 教程可公开，私人生产项目继续保持 private。
- 公开示例优先使用最小、去隐私化、可复现版本。
- 不公开真实 token、密钥、私人 prompt、内部域名、生产服务器细节或个人数据。
- 官方文档与实际测试结果冲突时，会明确区分“官方说明”和“实测结果”。
- 教程会随着软件版本和实测结果继续修订。

## Reuse & attribution

本仓库的教程正文默认采用 **CC BY-NC-SA 4.0**（Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International）许可，除非某个文件或教程单独标注了其他许可。

转载、翻译、节选或二次整理时，请：

- 保留 **Umi & CatTea** 的原作者署名；
- 附上原仓库或原教程链接；
- 如果修改、翻译或重新组织了内容，请明确说明做过修改；
- 不要把本教程内容直接用于商业转载、付费分发或其他商业用途；
- 基于本教程正文制作并公开分发的改编版本，请沿用相同许可。

较完整的可运行代码、独立软件项目或第三方代码如果需要其他软件许可证，会在对应目录中单独标注；其许可优先于本节说明。

详见 [LICENSE.md](LICENSE.md)。

## Authors

**Umi & CatTea**

部分项目、代码与参考实现可能有各自独立的原作者或仓库；具体归属以对应教程中的说明为准。
