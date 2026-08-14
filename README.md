# TT-Character-Manager

SillyTavern 角色卡管理器插件，提供角色卡的查看、筛选、编辑、标签管理、翻译、画廊管理等一站式解决方案。
## 接入 OpenCode Zen/Go（Failed to fetch 修复）

如果 AI API（翻译 / 智能概览）直连时报 `Failed to fetch`（通常是网关不返回 CORS 头导致），
请在设置中选择 **连接方式 = 经酒馆转发 (Tavern)**：

- 请求会改由酒馆后端代发（`/api/backends/chat-completions/generate`），不再受浏览器跨域限制。
- API Base URL 填写 OpenAI 兼容地址（如 `https://opencode.ai/zen/go/v1`），API Key 照常填写。
- 点“连接”获取模型列表、翻译与智能概览均走该通道。

> 该功能同时兼容 SillyTavern 与 TauriTavern（Rust 后端已支持 `custom` 转发源）。
## 安装

将整个 `TT-Character-Manager` 文件夹复制或克隆到：

```text
SillyTavern/public/scripts/extensions/third-party/TT-Character-Manager/
```

刷新 SillyTavern 页面，在扩展设置中找到“角色卡管理器”。

> 本仓库为 [ST-Character-Manager](https://github.com/kirafishy/ST-Character-Manager) 的个人修改版，仅用于个人使用。
