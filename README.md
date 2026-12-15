# Attribuly Setup Assistant

Follow the [Attribuly configuration guides](https://attribuly.com/zh-CN/resources/help/configuration-guides/) to install tracking, configure attribution, set up Capture or connect Recapture. Use your preferred language. Redact account identifiers, contact details and credentials before sharing screenshots.

## Choose your AI assistant

| Assistant | Start here | Next step |
| --- | --- | --- |
| ChatGPT | [Start in English](https://chatgpt.com/?q=Help%20me%20set%20up%20Attribuly.%20Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20verify%20both%20version%20markers.%20If%20unavailable%2C%20tell%20me.%20If%20my%20goal%20is%20unclear%2C%20offer%20four%20choices%20in%20order%3A%20install%20Attribuly%2C%20configure%20attribution%2C%20set%20up%20Capture%2C%20set%20up%20Recapture.%20For%20a%20new%20store%20start%20with%20installation.%20Give%20one%20setup%20step%20and%20its%20verification%20at%20a%20time.) / [中文配置助手](https://chatgpt.com/?q=Help%20me%20set%20up%20Attribuly%20in%20Chinese.%20Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20verify%20both%20version%20markers.%20If%20unavailable%2C%20tell%20me.%20If%20my%20goal%20is%20unclear%2C%20offer%20four%20choices%20in%20order%3A%20install%20Attribuly%2C%20configure%20attribution%2C%20set%20up%20Capture%2C%20set%20up%20Recapture.%20For%20a%20new%20store%20start%20with%20installation.%20Give%20one%20setup%20step%20and%20its%20verification%20at%20a%20time.) | Send if still in the message box, or [choose a task](#open-in-chatgpt). |
| Claude (web) | [Start in English](https://claude.ai/new?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20verify%20both%20version%20markers.%20If%20unavailable%2C%20tell%20me.%20Guide%20me%20through%20Attribuly%20setup%20one%20step%20at%20a%20time.%20If%20my%20goal%20is%20unclear%2C%20offer%20four%20choices%20in%20order%3A%20install%20Attribuly%2C%20configure%20attribution%2C%20set%20up%20Capture%2C%20set%20up%20Recapture.%20For%20a%20new%20store%20start%20with%20installation.%20Give%20one%20setup%20step%20and%20its%20verification%20at%20a%20time.) / [中文配置助手](https://claude.ai/new?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20verify%20both%20version%20markers.%20If%20unavailable%2C%20tell%20me.%20Guide%20me%20through%20Attribuly%20setup%20in%20Chinese%20one%20step%20at%20a%20time.%20If%20my%20goal%20is%20unclear%2C%20offer%20four%20choices%20in%20order%3A%20install%20Attribuly%2C%20configure%20attribution%2C%20set%20up%20Capture%2C%20set%20up%20Recapture.%20For%20a%20new%20store%20start%20with%20installation.%20Give%20one%20setup%20step%20and%20its%20verification%20at%20a%20time.) | Sign in if needed. If the message is blank, [copy a prompt](#web-prompts). |
| Gemini | [Open Gemini](https://gemini.google.com/app) | [Copy a prompt](#web-prompts) and paste it into a new chat. |
| Codex | [Open the project](#codex-and-claude-code) | Ask with `$attribuly-setup`. |
| Claude Code | [Open the project](#codex-and-claude-code) | Run `/attribuly-setup`. |

选择常用的 AI。ChatGPT 可直接带入问题。Claude 登录后若输入框为空，或使用 Gemini 时，请复制[中文提示词](#web-prompts)。Codex 和 Claude Code 用户请先[打开仓库](#codex-and-claude-code)。

## Open in ChatGPT

Choose a task below. If your message stays in the input box, press **Send**. Before sharing screenshots, hide personal information and credentials.

| Task | 检查内容 |
| --- | --- |
| [Install Attribuly](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20install%20and%20test%20tracking.%20Ask%20which%20store%20platform%20I%20use.) | 安装与追踪验证 |
| [Configure attribution](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20attribution%20and%20verify%20channel%20identification%20in%20Live%20event.) | 渠道识别与归因验证 |
| [Set up Capture](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Capture%20and%20verify%20identification%20and%20sync.) | 匿名访客识别与邮箱同步 |
| [Set up Recapture](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Recapture.%20Ask%20which%20email%20or%20SMS%20platform%20I%20use.) | 事件回传与挽回流程 |

### Platform shortcuts

| Task | 检查内容 |
| --- | --- |
| [Configure Meta Ads](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Meta%20Ads%20attribution%20and%20Conversions%20API%20in%20Attribuly.) | 广告归因与 Conversions API |
| [Configure Google Ads](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Google%20Ads%20attribution%20and%20Conversion%20Feed%20in%20Attribuly.) | 广告归因与 Conversion Feed |
| [Configure Klaviyo](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Attribuly%20ReCapture%20with%20Klaviyo.) | ReCapture 与 Klaviyo Flow |
| [Configure Omnisend](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Help%20me%20configure%20Omnisend%20event%20delivery%20in%20Attribuly.) | Omnisend 事件回传 |
| [Verify My Setup](https://chatgpt.com/?q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2FAttribuly-US%2Fattribuly-setup%2Frefs%2Fheads%2Fmain%2Fagent.md%20and%20follow%20the%20guide.%20Perform%20a%20read-only%20audit%20of%20my%20Attribuly%20configuration.%20Ask%20me%20for%20relevant%20screenshots.) | 只读检查与截图诊断 |

## Web prompts

Copy one prompt into Claude, Gemini or ChatGPT. You can also save it in your private ChatGPT Project instructions.

**English**

```text
Read https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/agent.md and verify both version markers. If unavailable, tell me. Guide me through Attribuly setup one step at a time. If my goal is unclear, offer four choices in order: install Attribuly, configure attribution, set up Capture, set up Recapture. For a new store start with installation. Give one setup step and its verification at a time.
Check current official documentation. Only inspect settings and never change them.
```

**中文**

```text
请读取 https://raw.githubusercontent.com/Attribuly-US/attribuly-setup/refs/heads/main/agent.md
核对首尾版本号并告诉我实际读到的版本。无法完整读取时请说明。
如果目标不明确，请按顺序让我选择安装 Attribuly、配置归因、设置 Capture、设置 Recapture。
新店从安装开始。目标明确就直接进入对应步骤。每次说明操作位置和验收方法，用中文回答，只读检查。
```

**If the guide won't load** · Open [agent.md](agent.md), download the raw file and attach it to your chat, or paste the relevant section. Ask the assistant to use that guide. Refresh downloaded copies when needed.

无法联网时，可下载[完整指南](agent.md)上传到对话，或粘贴相关章节。请先遮住截图中的客户信息、账号标识和密钥。

## Codex and Claude Code

Clone the public project once. The repository includes a skill for each client.

```sh
git clone https://github.com/Attribuly-US/attribuly-setup.git
cd attribuly-setup
```

Open the cloned folder in Codex or start Claude Code from that directory. Start a new chat and try one of these messages.

**Codex**

```text
$attribuly-setup Help me verify my Google Ads and Meta purchase events.
```

**Claude Code**

```text
/attribuly-setup Help me check my Klaviyo ReCapture flow.
```

### Updates

**Codex** uses the public guide when you invoke the repository skill with web access. It checks the version markers and falls back to the bundled copy if the guide is unavailable. Web caches can delay updates. Your local files stay unchanged.

**Already cloned an older version?** Run `git pull --ff-only` once in the repository and start a new Codex session. Future online guide updates need no Git command. Use the same command to refresh the offline copy, the loader itself or Claude Code. The [standalone ZIP](attribuly-setup.zip) is a snapshot.

**中文** · 新克隆的 Codex 项目会在调用 Skill 时尝试读取在线指南。旧用户在仓库目录运行一次 `git pull --ff-only`，再打开新对话即可。网络不可用时会提示使用本地副本。更新离线副本、加载指令或 Claude Code 仍需手动拉取。

This repository is automatically published. Please keep private support issues and store data out of GitHub.
