<div align="center">

# 👋 cjosn

**把 Agent 装进手机。**

Android · Flutter · 移动端 AI 运行时 · PRoot 引擎 · 3D 建模工作台

[![Profile views](https://komarev.com/ghpvc/?username=cjosn&style=flat-square&color=0ea5e9&label=views)](https://github.com/cjosn)
[![Followers](https://img.shields.io/github/followers/cjosn?style=flat-square&color=22c55e&label=followers)](https://github.com/cjosn?tab=followers)
[![Stars](https://img.shields.io/github/stars/cjosn?style=flat-square&color=f59e0b&label=stars)](https://github.com/cjosn)

</div>

## 我在做什么

我不太相信"手机上的 AI 只能是个聊天壳"。所以我在做两件事：**把完整引擎搬到手机上**，以及**让手机成为桌面 Agent 的终端**。

<table>
<tr>
<td width="50%" valign="top">

### 🐋 [大肥鱼 · Dafeiyu](https://github.com/cjosn/babywhale)

Android 上的 DeepSeek Harness 客户端。免 Root 的 PRoot 本机引擎，手机上直接跑 Agent：文件、终端、计划任务、子智能体、插件、MCP、Blender 建模工作台。

[![Stars](https://img.shields.io/github/stars/cjosn/babywhale?style=flat-square&label=stars&color=f59e0b)](https://github.com/cjosn/babywhale)
[![Release](https://img.shields.io/github/v/release/cjosn/babywhale?style=flat-square&color=0ea5e9)](https://github.com/cjosn/babywhale/releases/latest)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

</td>
<td width="50%" valign="top">

### 📱 [Codex Pocket](https://github.com/cjosn/codex-phone)

独立的 Codex 移动端。真实后端是 OpenAI `codex app-server`，通过 Node bridge 走 JSON-RPC + SSE，手机本地模式在 PRoot Ubuntu 内运行。

[![Stars](https://img.shields.io/github/stars/cjosn/codex-phone?style=flat-square&label=stars&color=f59e0b)](https://github.com/cjosn/codex-phone)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

</td>
</tr>
</table>

## 技术栈

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Rust](https://img.shields.io/badge/Rust%2FWASM-000000?style=flat-square&logo=rust&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-EA7600?style=flat-square&logo=blender&logoColor=white)
![Linux](https://img.shields.io/badge/PRoot%20%2F%20Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## 数据

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=cjosn&show_icons=true&hide_border=true&theme=tokyonight&include_all_commits=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=cjosn&layout=compact&hide_border=true&theme=tokyonight&langs_count=8" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=cjosn&hide_border=true&theme=tokyonight" height="165" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=cjosn&theme=tokyo-night&hide_border=true&area=true" width="98%" />

</div>

## 关注点

- **移动端 Agent 运行时**：PRoot / proot-distro 上跑真实 Linux，而不是模拟 API
- **工程化交付**：能升级、能回滚、数据不丢；补丁可审计、状态可回读
- **端侧 3D**：Blender headless + glTF/GLB 管线，WASM 里做几何校验，手机上看成品
- **真实可用**：宁可少一个花哨功能，也不要一个跑不起来的演示

<div align="center">

---

想聊移动端 Agent、端侧建模，或者只是想试试大肥鱼 —— 欢迎开 Issue。

</div>