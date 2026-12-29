### Hi, I'm zhangyanhui 👋

JetBrains IDE 插件与 AI 编程工具方向的开发者。专注把 AI 能力（尤其是 dsh / DeepSeek Harness）接进日常开发工作流。

---

## 🚀 Featured: DSH Pilot

**DSH Pilot** 是 dsh（DeepSeek Harness）的 IntelliJ 平台扩展，把 dsh 的模型能力与 Web 智能体界面接进 IntelliJ IDEA、PyCharm 等 JetBrains IDE。

- **AI 生成提交信息**：分析已勾选的 Git 变更，一键生成带分支前缀和 `【AI辅助】` 后缀的规范提交信息；优先直连 dsh 模型，失败自动回退 headless；支持自定义提示词、输出语言与 `commit-prompt.txt`。
- **dsh Web 窗口**：在 IDE 右侧工具栏内嵌 dsh Web UI，自动启动并选中当前项目为工作区；适配 IDE 主题，失败可重试并复制诊断信息。
- **轻量配置**：插件不内置模型与密钥，模型、接口地址、API 密钥统一沿用本机 dsh 的配置。

### 界面示例

**AI 生成提交信息**

![AI 生成提交信息示例](https://raw.githubusercontent.com/zhangyanhui/DSH_Pilot/main/images/commit-message-example.jpg)

**dsh Web 窗口**

![dsh Web 窗口示例](https://raw.githubusercontent.com/zhangyanhui/DSH_Pilot/main/images/dsh-web-example.jpg)

### 安装

1. IDE 中打开 `Settings > Plugins > Marketplace`，搜索 **DSH Pilot** 并安装，重启 IDE。
2. 本机需先安装并配置好 dsh：

   ```bash
   npm i -g @deepseek-ai/dsh
   ```

3. 环境要求：IntelliJ 平台 2021.3+、dsh 0.1.5+、Node.js 20+，并已在 dsh 中配置可用的模型与凭据。

仓库地址：[zhangyanhui/DSH_Pilot](https://github.com/zhangyanhui/DSH_Pilot)

---

## 其他项目

- [deepseek_wechat_bot](https://github.com/zhangyanhui/deepseek_wechat_bot) — 基于 OCR 和 DeepSeek 的微信聊天机器人（Python）
- [weibo-auto-publisher](https://github.com/zhangyanhui/weibo-auto-publisher) — 集成 AI 生成的微博自动发布系统（Python）
- 日课一诗 — 诗词答题闯关微信小程序（JavaScript）

---

## 联系

- Email: [yohannzhang@qq.com](mailto:yohannzhang@qq.com)
