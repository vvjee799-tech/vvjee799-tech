<div align="center">
  <h1>Jee Vale</h1>
  <p>独立开发者，构建开源端侧 AI 智能体与原生桌面 / 移动执行客户端。</p>
  <p>
    <img src="https://img.shields.io/badge/focus-AI%20Agents%20%7C%20Native%20Clients-18181b?style=flat-square&labelColor=09090b" alt="Focus: AI Agents | Native Clients" />
    <img src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-18181b?style=flat-square&labelColor=09090b" alt="Platforms: Android | Windows" />
    <img src="https://img.shields.io/badge/stack-Kotlin%20%7C%20C%23%20%7C%20WinUI%203-18181b?style=flat-square&labelColor=09090b" alt="Stack: Kotlin | C# | WinUI 3" />
  </p>
  <p>
    <a href="#projects">开源项目</a> &middot;
    <a href="#stack">技术栈与方向</a> &middot;
    <a href="#contact">联系方式</a>
  </p>
</div>

---

<a id="projects"></a>

## 开源项目

| 项目 | 平台与版本 | 核心职责与量化特征 | 链接 |
| --- | --- | --- | --- |
| **Floryx** | Android 8.0+ (API 26+)<br>`v1.4.1` &middot; MIT | 端侧多模态 AI 执行客户端：10 家预设服务商 + OpenAI 兼容接口（DeepSeek 1M 上下文、Room v20 检查点压缩）；无障碍控件树 + 两阶段视觉定位（4 MiB 截屏上限、Shizuku 13.1.5 / libsu 6.0.0）；内置 PRoot 5.1 + Alpine Linux 3.24.2（4 并发 / 600 s 上限）；SAF 目录有界读写与 SHA-256 写回校验；定时任务保留最近 200 条执行记录 | [仓库](https://github.com/vvjee799-tech/Floryx) &middot; [下载](https://github.com/vvjee799-tech/Floryx/releases/latest) |
| **VitroHUD** | Windows 10 / 11 x64<br>`v1.0.0` / `v1.1.0-beta.2` &middot; MIT | 原生 WinUI 3 桌面 AI 侧栏：通过本机进程桥接复用已登录的 Claude Code、ChatGPT / Codex、DeepSeek Harness 与 Google Antigravity 会话，零额外 API 费用；双 HWND 分层玻璃渲染（DirectComposition + Win2D 1.4.0）、可分离流体入口与模型余量观测、独立 MTA 子进程探测、原草稿防覆盖与脱敏运行日志（7 天 / 20 文件 / 20 MB） | [仓库](https://github.com/vvjee799-tech/VitroHUD) &middot; [下载](https://github.com/vvjee799-tech/VitroHUD/releases) |

---

<a id="stack"></a>

## 技术栈与工程方向

| 方向 | 主要技术栈 | 工程关注点 |
| --- | --- | --- |
| Android 端侧智能体 | `Kotlin 2.0`、`Jetpack Compose`、`Room`、`AccessibilityService`、`Shizuku`、`PRoot`、`SAF` | 任务状态机持久化、长上下文检查点治理、屏幕视觉定位与有界本地文件工作区 |
| Windows 原生桌面交互 | `C#`、`.NET 10`、`WinUI 3`、`DirectComposition`、`Win2D`、`Win32 / UIA` | 双 HWND 分层合成、多进程隔离 IPC（Named Pipes / 回环 CDP / ACL 文件桥接）与低侵入窗口交互 |
| 验证与交付体系 | `GitHub Actions`、`Headless Chrome`、`PowerShell`、`Node.js` | 离线确定性回归矩阵、脱敏诊断日志与自包含发布产物校验 |

> [!NOTE]
> 所有公开项目均采用 MIT 许可证，且均为独立社区开源实现，与所适配的第三方客户端或模型服务商无官方隶属关系。

---

<a id="contact"></a>

## 联系方式

- 问题追踪与功能建议：前往对应项目的 GitHub Issues
- 邮件联系：[annyw333@gmail.com](mailto:annyw333@gmail.com)
