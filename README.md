<p align="center"><img src="assets/codie.png" width="92" alt=""></p>
<h1 align="center">Codie for Tabby</h1>
<p align="center">Chat with Codex and Claude Code over SSH, right inside your terminal.</p>
<p align="center"><a href="https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Windows.zip"><strong>Download for Windows</strong></a> &nbsp; · &nbsp; <a href="https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Universal.zip"><strong>Download for Mac</strong></a> &nbsp; · &nbsp; <a href="https://github.com/hoodinifool/codie/releases/latest">Release notes</a></p>

Codie uses the SSH connection you already have open in [Tabby](https://github.com/Eugeny/tabby). Pick a project on your server, ask an agent to make a plan, then follow each step as it runs. Switch back to the terminal with one shortcut.

![Codie in Tabby with an example conversation, project list and five-step task plan](assets/codie-dark.png)

[See the light theme and Files panel](assets/codie-light.png)

## Install Codie 0.9.12

Open Tabby once to create your profile. Quit it completely, including the Windows tray icon, then extract the entire ZIP.

| Platform | Full installer | Smaller download | Run |
| --- | --- | --- | --- |
| Windows x64 | [Windows · 180 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Windows.zip) | [Update · 4.3 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-Update.zip) | `Install.cmd` or `Update.cmd` |
| macOS 13.3+ · Apple silicon and Intel | [Universal · 180 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Universal.zip) | [Mini · 4.2 MiB](https://github.com/hoodinifool/codie/releases/download/v0.9.12/Codie-0.9.12-macOS-Mini.zip) | `Install.command` |

**Choose the full installer for a first install.** It includes the multilingual Whisper model for local dictation. The smaller packages reuse an existing model or download it from Hugging Face. [SHA-256 checksums](https://github.com/hoodinifool/codie/releases/download/v0.9.12/SHA256SUMS.txt) are available for all four ZIPs.

Use the packages above. GitHub’s **Code → Download ZIP** contains this guide and screenshots.

## Start a conversation

1. On your Linux server, sign in to Codex CLI or Claude Code. The server needs Bash and SFTP. The Claude Code integration also uses Node.js 18 or later.
2. Open Tabby and connect through a built-in **SSH profile**. Codie needs access to the SSH session, so running `ssh` inside a local shell will not work.
3. Click **Codie** next to the new tab button, or press **Ctrl+Shift+K** on Windows or **⌘⇧K** on Mac. Press the same shortcut to return to the terminal.
4. **To switch to English**, type `/language` in the chat. Choose **English** under **Язык интерфейса** and click **Сохранить** (Save). The interface starts in Russian on a fresh profile.
5. Choose **New task**, select your agent and working folder, and send a message.

## What you can do

- **Keep track of long tasks.** Open **Plan** or type `/steps`. Review a proposed checklist, edit it and approve it when you are ready. The next step stays visible above the chat.
- **Manage several sessions.** Switch servers from the bottom left, find chats that need your input and queue a follow-up while an agent works.
- **Share files.** Paste a screenshot, preview an image at full size or download a report directly from a reply. The **Files** panel keeps links together.
- **Control each chat.** Choose a model, reasoning effort and work mode when supported by the agent. Review permission requests before approving actions.
- **Set up your workspace.** Drag either edge of the chat to resize it. Double-click a divider to reset it. Choose a theme, notification volume and separate languages for the interface and dictation.

The interface supports English, French, German, Spanish, Russian and Simplified Chinese.

## Where your data goes

The agent runs on the selected server using your existing account. Attaching a file immediately transfers it to that server over SFTP. Dictation runs on your computer. You can edit the transcript before sending it.

Tabby stores drafts, plans, notes and queued prompts in its local profile without separate encryption. Check the server and working directory before approving a command. Keep credentials out of prompts and screenshots.

Codie can start a Codex background service on the server. Keep SSH connected for Claude Code and for Codex sessions running in direct mode.

## Help and removal

If the toolbar button is missing, quit Tabby completely, reopen it and connect through an SSH profile. To disable Codie, quit Tabby and run `Disable.cmd` on Windows or `Disable.command` on Mac.

[Report an issue](https://github.com/hoodinifool/codie/issues/new) with your OS, Tabby version, Codie version and steps to reproduce it. Remove personal data and server details first.

## License

Codie is an independent plugin licensed under [PolyForm Shield 1.0.0](LICENSE). You can use it for free at home and at work, and adapt it for your own needs. The license restricts using Codie to offer a competing product or service, even for free.

Third-party components retain their own licenses. Each download includes their notices in the `vendor` and `voice` folders.
