<p align="center"><img src="assets/codie.png" width="92" alt=""></p>
<h1 align="center">Codie for Tabby</h1>
<p align="center">Run Codex and Claude Code over SSH with a separate chat, plan and file list for each task.</p>
<p align="center"><a href="https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Windows.zip"><strong>Download for Windows</strong></a> &nbsp; · &nbsp; <a href="https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Universal.zip"><strong>Download for Mac</strong></a> &nbsp; · &nbsp; <a href="https://github.com/hoodinifool/codie/releases/latest">Release notes</a></p>

Codie adds a chat window to [Tabby](https://github.com/Eugeny/tabby) on Windows and macOS. Pick an open SSH connection, choose a folder on your Linux server and describe what you want done. Codex or Claude Code works on the files in that folder. You can follow the work in chat and switch back to your terminal with one shortcut.

**Free offline dictation with Whisper.** Click the microphone, describe your task and click **Done**. Whisper turns your speech into an editable draft on your computer. Your audio stays on your device, and dictation needs no API key.

> Make the gallery load faster on mobile. Show me the results before we deploy.

In this example, Codex has finished four of five steps. You can compare the before-and-after numbers, download the report and decide whether to deploy. Meanwhile, Claude Code is reviewing the mobile layout in another chat.

![Codie showing active tasks on the left, a performance report in chat and a five-step plan on the right](assets/codie-dark.png)

[See the same task in light mode with the Files panel open](assets/codie-light.png)

## What you can do

- **Show what you mean.** Paste a screenshot into chat and dictate what you want to change. Type `/language` to choose a dictation language independently of the interface.
- **Plan before making changes.** Open **Plan** or type `/steps`. Review and edit the proposed checklist, then approve it. The next step stays visible above the chat.
- **Run tasks in parallel.** Give Codex and Claude Code separate tasks. Switch between connected servers without stopping work. Each server keeps its own chats, drafts and queue.
- **See what needs your attention.** Open **Needs input** to answer questions or review permission requests. Queue a follow-up while the agent is busy.
- **Get files back from the server.** Click a report in a reply to download it. Open **Files** to find earlier results or view an image full screen.
- **Choose how each task runs.** Select the model, reasoning effort and work mode where supported. Adjust notifications, themes and panel widths in Codie.

The interface supports English, French, German, Spanish, Russian and Simplified Chinese.

## Install Codie 0.9.12

Open Tabby once to create your profile. Quit it completely, including the Windows tray icon, then extract the entire ZIP.

| Platform | Full installer | Smaller download | Run |
| --- | --- | --- | --- |
| Windows x64 | [Windows · 180 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Windows.zip) | [Update · 4.3 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Update.zip) | `Install.cmd` or `Update.cmd` |
| macOS 13.3+ · Apple silicon and Intel | [Universal · 180 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Universal.zip) | [Mini · 4.2 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Mini.zip) | `Install.command` |

**For a first install, choose Windows or macOS Universal.** Both include the multilingual Whisper Small model. Windows Update and macOS Mini reuse the model if available. Otherwise, they need an internet connection to download it from Hugging Face (about 181 MiB).

[SHA-256 checksums](https://github.com/hoodinifool/codie/releases/download/v0.9.12/SHA256SUMS.txt) are available for all four ZIPs.

Use the packages above. GitHub’s **Code → Download ZIP** contains this guide and screenshots.

## Start a conversation

1. On your Linux server, sign in to Codex CLI or Claude Code. The server needs Bash and SFTP. The Claude Code integration also uses Node.js 18 or later.
2. Open Tabby and connect through a built-in **SSH profile**. Codie needs access to the SSH session, so running `ssh` inside a local shell will not work.
3. Click **Codie** next to the new tab button, or press **Ctrl+Shift+K** on Windows or **⌘⇧K** on Mac. Press the same shortcut to return to the terminal.
4. **To switch to English**, type `/language` in the chat. Choose **English** under **Язык интерфейса** and click **Сохранить** (Save). The interface starts in Russian on a fresh profile.
5. Choose **New task**, select your agent and working folder, and send a message.

## Where your data goes

Whisper works offline once the model is installed. Codie discards the recording after transcription. Sending the text to Codex or Claude Code requires an SSH connection to your server.

The agent runs on the selected server using your existing account. Attaching a file immediately transfers it to that server over SFTP.

Tabby stores drafts, plans, notes and queued prompts in its local profile without separate encryption. Check the server and working directory before approving a command. Keep credentials out of prompts and screenshots.

Codie can start a Codex background service on the server. Keep SSH connected for Claude Code and for Codex sessions running in direct mode.

## Help and removal

If the toolbar button is missing, quit Tabby completely, reopen it and connect through an SSH profile. To disable Codie, quit Tabby and run `Disable.cmd` on Windows or `Disable.command` on Mac.

[Report an issue](https://github.com/hoodinifool/codie/issues/new) with your OS, Tabby version, Codie version and steps to reproduce it. Remove personal data and server details first.

## License

Codie is an independent plugin licensed under [PolyForm Shield 1.0.0](LICENSE). You can use it for free at home and at work, and adapt it for your own needs. The license restricts using Codie to offer a competing product or service, even for free.

Third-party components retain their own licenses. Each download includes their notices in the `vendor` and `voice` folders.
