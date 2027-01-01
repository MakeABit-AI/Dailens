# Dailens

[简体中文](../../README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

**Keep a journal, capture ideas and plan tomorrow in ChatGPT or WorkBuddy.** Save a line from a journal entry as an idea. Weeks later, you can still find the original words and see what became of them.

[Download for ChatGPT](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-ChatGPT.zip) · [Download for WorkBuddy](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-WorkBuddy.zip) · **v1.2.1** · Free for personal, noncommercial use

## Start with a journal entry

> Log this in my journal and save the last sentence as an idea, too.
>
> I sat by the window listening to the rain for a while today. It helped me unwind. I’d like to record the rain and play it back while I write.

Dailens keeps the whole entry and links the idea back to it. Here are a few ways to pick up that thread later.

| What you want to do | What you might say |
| --- | --- |
| Find the source | What did I write the day I first thought of recording the rain? |
| Start a project | Turn the rain recording into a small project. I’ll start with one minute this weekend. |
| Rework a plan | I slept badly. Can you rework today’s schedule and include start and end times? |
| Review the week | What did I get done this week? What gave me energy? |
| Reflect on the month | How much closer did I get to my goals this month? What brought me joy? |

You can edit your daily review and plan before saving. Reply `确认` (“I confirm”) only when you approve the current preview. To pause income and expense tracking, use `先不记收支`.

## Choose your edition

| | ChatGPT | WorkBuddy |
| --- | --- | --- |
| Best for | Using the same records on your phone and computer | Keeping records on your computer |
| Requirements | ChatGPT or Codex with permission to create Sites and personal plugins | WorkBuddy desktop, [Node.js](https://nodejs.org/) 24.14+ and permission to run local scripts |
| Storage | The database of a private Site under your account | `.dailens/vault.sqlite` in your home directory, stored unencrypted |
| Setup guide in the ZIP | `INSTALL.md` | `dailens/README.md` |

Download one ZIP. The two editions keep separate records. Most instructions inside the packages are in Simplified Chinese. Dailens uses Beijing time (UTC+8) to date entries.

### Set up ChatGPT

Attach the ZIP in ChatGPT or Codex with the permissions listed above. If your client can’t read the ZIP, extract it and open the folder in Codex. Send this request.

```text
Check the Dailens package and follow INSTALL.md. Create a private Site accessible only to me and an empty database under my account. Leave existing apps untouched. Verify the connection and wait before starting the initial setup interview.
```

Check who can access the Site, then connect the plugin when prompted. Select the new Dailens plugin in a fresh chat. Use the same account and plugin on your phone and computer to access the same records.

### Set up WorkBuddy

Restart WorkBuddy after installing Node.js. Go to **Skills → Add skill → Upload skill**, select the ZIP and enable Dailens. If your version accepts only folders, extract the ZIP and choose the `dailens` folder containing `SKILL.md`. Start a new task, select Dailens and send this request.

```text
Check my Dailens installation and tell me how many tools are available. Don’t start the setup interview yet.
```

You should see **35 tools**. If scripts won’t run, check the local MCP connector instructions in the package. This edition runs on your computer. Your phone can’t access its local database while the computer is off.

### First use

Ask “Has my Dailens vault been initialized? Just check its status.” For a new vault, say “Walk me through setup from the beginning.” For an existing one, say “Pick up where we left off.” Try saving a short entry, then open a new conversation and ask “Show me the exact text of the entry I just saved.”

## Privacy and backups

- Your AI platform processes your messages and the relevant results returned by tools. Protect access to your device and account.
- To move a backup between devices, follow `SYNC.md` in the ZIP. Manually export and encrypt a snapshot, then upload it to your own **private GitHub or Gitee repository**. Version 1.2.1 has no automatic two-way sync or one-click restore. Keep your original vault even after downloading a backup.
- When [reporting a problem](https://github.com/MakeABit-AI/Dailens/issues/new), include your platform, version, steps to reproduce and expected result. Issues are public. Leave out journal entries, backups, credentials and personal contact details.

## License

Personal, noncommercial use is free. Commercial use requires a paid written license in advance. [Request a commercial license](https://github.com/MakeABit-AI/Dailens/issues/new?title=%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7) with a brief description of your intended use and estimated user count. Discuss pricing and contracts privately. See `LICENSE.txt` and `NOTICE.md` in the ZIP for full terms. To recommend Dailens, share the [project link](https://github.com/MakeABit-AI/Dailens).
