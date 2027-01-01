# Dailens

**简体中文** · [繁體中文](docs/i18n/README.zh-TW.md) · [English](docs/i18n/README.en.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [Español](docs/i18n/README.es.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md)

**在 ChatGPT 或 WorkBuddy 里写日记、收集想法、安排明天。** Dailens 把想法和当时的日记连在一起。几周后，你仍然能找回那句话，看看它后来变成了什么。

[下载 ChatGPT 版](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-ChatGPT.zip) · [下载 WorkBuddy 版](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-WorkBuddy.zip) · **v1.2.1** · 个人非商业使用免费

## 从一句日记开始

> 帮我记篇日记，最后一句也存成想法。
>
> 今天坐在窗边听了会儿雨，心里安静了些。想录一段雨声，写作时听。

日记会保留全文，最后一句也会单独存为想法，带上原文出处。以后可以这样接着聊。

| 想做什么 | 试着这样说 |
| --- | --- |
| 找回出处 | 我第一次想录雨声那天，日记里怎么写的？ |
| 推进项目 | 把录雨声做成一个小项目，周末先录一分钟。 |
| 调整计划 | 昨晚没睡好，帮我重排今天的事，标出起止时间。 |
| 回顾一周 | 这周做成了什么？哪些事帮我恢复了精力？ |
| 写个人月记 | 这个月，我离目标近了多少？还有哪些时刻让我感到快乐？ |

日结和计划草稿都能修改，核对好当前预览后再回复 `确认`。要暂停财务记录，可以说 `先不记收支`。

## 选一个版本

| | ChatGPT | WorkBuddy |
| --- | --- | --- |
| 适合 | 手机和电脑共用一份记录 | 主要在自己的电脑上使用 |
| 需要 | 能创建 Sites 和个人插件的 ChatGPT 或 Codex 环境 | WorkBuddy 桌面端、[Node.js](https://nodejs.org/) 24.14+、本机脚本权限 |
| 数据保存位置 | 自己账号下的私有站点数据库 | 本机用户目录下的 `.dailens/vault.sqlite`，明文存储 |
| 包内说明 | `INSTALL.md` | `dailens/README.md` |

下载对应的 ZIP 即可。两个版本的资料库彼此独立。包内说明以简体中文为主，记录日期按北京时间（UTC+8）计算。

### 安装 ChatGPT 版

把 ZIP 作为附件交给具备上述权限的 ChatGPT 或 Codex。如果无法读取 ZIP，解压后用 Codex 打开文件夹。复制以下指令。

```text
请检查 Dailens 安装包，按 INSTALL.md 在我自己的账号下新建仅本人可见的站点和空库。不要改动已有应用。装好后验证连接，先别初始化。
```

核对站点访问权限，按提示连接插件。新开对话，选择刚安装的 Dailens。手机和电脑登录同一账号，使用同一个插件即可共用记录。

### 安装 WorkBuddy 版

安装 Node.js 后重启 WorkBuddy。在「技能 → 添加技能 → 上传技能」选择 ZIP 并启用 Dailens。若界面只接受文件夹，选择解压后直接包含 `SKILL.md` 的 `dailens` 文件夹。新建任务并选择 Dailens。

```text
检查 Dailens 安装，告诉我能用多少个工具，先别初始化。
```

正常应识别到 **35 个工具**。若脚本无法执行，按包内说明检查本机 MCP 连接器。此版本依赖电脑运行，电脑关机后手机无法读取本机库。

### 第一次使用

先问「我的资料库初始化了吗？只查状态」。确认是自己的新库后，说「从头开始，带我做初始化」。已有记录就说「接着上次继续」。你可以用自己的内容试写一条日记，换个对话再问「给我看刚才那条日记的原文」。

## 隐私与备份

- 对话和调用工具时返回的相关内容仍由所选 AI 平台处理。请妥善保管设备和账号。
- 想在手机和电脑之间传递备份，可按包内 `SYNC.md` 把快照手动导出、加密，再上传到自己的 **GitHub 或 Gitee 私有仓库**。1.2.1 不会自动双向同步，也不支持一键恢复。取回文件后请保留原库。
- [反馈问题](https://github.com/MakeABit-AI/Dailens/issues/new)时，请写明平台、版本、复现步骤和预期结果。Issues 公开可见，请勿上传日记、备份、密钥或个人联系方式。

## 使用许可

个人非商业使用免费。商业使用须事先获得付费书面授权。请通过 [商业授权申请](https://github.com/MakeABit-AI/Dailens/issues/new?title=%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7) 简述用途和预计人数，报价与合同私下沟通。完整条款见包内 `LICENSE.txt` 和 `NOTICE.md`。推荐给朋友时，请分享[项目链接](https://github.com/MakeABit-AI/Dailens)。
