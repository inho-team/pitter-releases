# Changelog

Changes in each Pitter release, newest first. Installers and `SHA256SUMS` are on the [releases page](https://github.com/inho-team/pitter-releases/releases).

Add a `## vX.Y.Z` section here before the release tag is pushed. Describe what changes for the person using Pitter. Leave out internal links, pull request titles and source code details.

## v0.6.9

### Opening Pitter

- Pitter opens even when another program uses the port it used last time. Before, it asked you to quit Pitter although it was not running.
- When Pitter cannot start, the reason is shown in the language of the app.

### Phones and other computers

- A phone you connect from now on can look at everything, but needs the admin unlock to send messages, change files, run anything or control a screen. To change this, use **Lock sending, editing, execution and control** next to the phone on the computer that runs Pitter. Phones you have already connected keep their access.
- Agents that use the `pitter` command on another computer can now read and message only the chats on that computer. To let them reach chats elsewhere, turn on **Allow chats on other computers** for it on the computer that runs Pitter. Computers that were already allowed everything stay that way.

### Terminals

- The terminal list shows which program is running and in which folder, on the computer, in the phone app and in `pitter terminal list`. On Windows, the folder may be missing for some shells.

### Chat

- In a wide window, choose **View link details** on a GitHub card to see it beside the conversation.
- If Pitter watches that pull request, the card also shows its title and the number of changed lines.

### Agents

- When an agent fails the same task three times in a row, Pitter stops handing it out again. Look at what went wrong, then ask your bot to try once more if you want to continue.

## v0.6.8

### Opening Pitter

- A small start window appears as soon as you open Pitter and shows what it is doing until your workspace is ready.
- With **Install when idle** turned on, Pitter also looks for a new version when you open it and installs it first. Choose **Skip and open** if you do not want to wait. On Windows, it does not do this while terminals from an earlier run are still open.
- On Windows, a pause of about a third of a second at every start is gone.

### Chat

- Direct messages and channels group messages into bubbles and show who is taking part.
- When you reply, the message you are answering appears above the message box.
- If you have scrolled up, a button takes you to the latest message.
- A message that holds only a GitHub issue or pull request link appears as a card.
- In the phone app, the message box and the send button share one row. Mentions, skills and resizing are in the **+** menu.

### Tickets and notifications

- Open **Activity** in a ticket to see what changed, who changed it and when.
- Approvals, questions and paused work that wait for you are listed together in **Notifications**. Selecting one opens its conversation.

### Projects

- In **Settings → Projects**, add a folder and choose the team, lead bot, model and reply language that new work in that project starts with.
- You can also do this from a phone. The connected computer asks you to confirm the folder first.

### Settings

- On a phone, settings are split into pages you can search.
- On a computer, the last item in the settings list is no longer hidden behind the footer.
- If usage cannot be loaded, Pitter tells you whether to sign in again or refresh.

### Fixes

- A double click on a button that opens a question no longer closes the question at once.

## v0.6.7

### Updates

- After an update, Pitter opens the new version's screens right away. In v0.6.6, an old screen could stay open and Settings could fail to load.
- If a panel fails to load, you can retry it without losing the rest of your workspace.

### Chat

- Expand a changed file to see its added and removed lines. Copy the change, or choose **Show full diff** when it is long.
- When a bot is waiting for an answer, an empty message box points you to the question above it.
- **Hand off to agent** now follows the dark theme and fits on phone screens.
- On iPhone, tapping the message box in Safari no longer zooms the page.

### Projects and folders

- **Settings → Projects** shows your projects as cards and opens the first one for you.
- After you clean up folders, Pitter shows how many were removed, how many are still being removed and the estimated space freed.
- If a folder path cannot be opened, it stays in the field so you can correct it. You can also return to the current folder.

### Browser extensions

With more than one extension on, toolbar buttons keep updating their badges, titles and popups. Before, loading another extension could stop them without a message.

### Before you update

This version updates the database on your computer, and older versions of Pitter cannot open it afterwards. Back up your Pitter data first if you may need to go back.

## v0.6.6

### Find conversations and tools

- Open **Notifications** to see replies across workspaces. Filter by **Unread** or **Needs you**, then select a reply to open its thread.
- Use **Workspaces** to switch projects, rename a workspace or change its folder. Removing a workspace from the list leaves the files on disk.
- **Channels** brings channels and direct messages together. Open **Team** to manage bots and groups.
- In **Settings → General → App rail**, choose whether to show Database, SFTP, SSH, Drive and Work floor. SFTP opens the file browser and SSH opens a terminal. Hiding a tool keeps your saved connections.

### Ticket handoffs

Bots can pick up pending messages after a restart. Automated workspace tasks also send fewer completion alerts.

## v0.6.5

### Choose when to update

Open the update page in Settings to turn on either option. Both are off by default.

- **Install when idle** installs a downloaded update after ten minutes without keyboard or mouse input. Pitter waits if you have unsaved text, work in progress or audio playing. On Windows, close local terminals in Pitter when you are ready to update.
- **Update linked computers** updates the Pitter service on compatible computers one at a time. It skips a computer while its agents are working or you are viewing its screen.

### Chat and command line

- In the phone demo, the handoff button now sits beside your draft. A successful stop request no longer looks like an error.
- Use `pitter task send <id> --body-file message.txt --interrupt` to stop a running task and send new instructions. If Pitter cannot confirm the stop or another message is waiting, it leaves your new message unsent.
- Commands run with `--json` now report failures as JSON so scripts can read the reason.

### Install this version

On a Mac with v0.6.4, choose **Update**. If a disk image opens, quit Pitter and drag the new app into Applications to replace the previous copy.

On Windows x64, save your work and compare the installer's SHA-256 with `SHA256SUMS` on the [releases page](https://github.com/inho-team/pitter-releases/releases/tag/v0.6.5) before running it. Windows may warn you that the installer is unsigned.

## v0.6.4

You can start a chat in a project folder and resume work on a Mac or Windows PC without installing or running Orca.

When you start a new thread, the bot can refer to parts of its recent conversations in that room. For a follow-up about a specific answer, reply in its original thread.

### Install the update

- **Mac.** If you use v0.6.3 or earlier, quit Pitter, open the downloaded disk image and drag Pitter into Applications to replace the previous copy. Reopen Pitter. For later updates, Pitter can replace itself and reopen after you choose **Update**. If the disk image opens instead, repeat the manual steps.
- **Windows x64.** Save your work before installing. Windows may warn you that the installer is unsigned. Check its SHA-256 against `SHA256SUMS` on the [releases page](https://github.com/inho-team/pitter-releases/releases) before running it.

### Reconnect your devices

After your first upgrade to this version, pair your phones and remote computers again. Review remote access permissions before sharing a screen or running commands.

- **Phone.** Generate a new one-time QR code on the computer that hosts your projects. Scan it with your trusted phone. Repeat for each host.
- **Remote desktop.** If you run a local server and want to use another computer, choose **Connect to Another Computer…** in the Pitter menu on Mac or the tray menu on Windows. Select **Change**, quit Pitter completely and reopen it. If you already use a remote server, stay in remote mode. To pair again, use a fresh pairing link from the computer you want to connect to. Switching hosts does not move your chats or files.

## v0.6.3

### Install this version to keep getting updates

Pitter now looks for updates on this repository's [releases page](https://github.com/inho-team/pitter-releases/releases). Versions up to v0.6.2 look in the previous location, which will close. If your app says no release is available, download the installer from the releases page and install it over your current version. Your chats and settings stay on your computer.

From this version on, Pitter checks that an update was signed by the Pitter release key before installing it.

### New

- **Local projects.** Open a folder or Git checkout you approve on your computer, then read, edit and work on it from chat.
- **Run and debug.** Run Node and Python programs from **Logs**, stop at a breakpoint, step through the code and draft a question for the assistant. You can also record the timing and status of requests from one Pitter browser tab.
- **App permissions.** For each app on your computer, choose whether a chat must ask, can only read, can control it for a limited time, or is blocked. Blocked apps and windows are hidden when you share the screen.
- **Action history.** See the steps a chat took in your apps and erase the record.
- **Remote execution.** Invite another computer to run work in your projects. Invite only a computer you trust, because its terminal commands run as you and can change files outside the project.
- **Google Drive.** Browse, upload, rename and move files. Choose which folders agents can read or upload to.
- **Chat archive.** Save a private copy of your chats with `pitter export chats` and check it offline with `pitter export verify`. The file is readable text, so keep it in a private folder.
- **Daily search trends.** Choose countries in Settings to get ideas for videos. Every country is off until you choose it.
- **First steps.** The setup guide helps you start a chat on your computer. After you pair a phone, you can practice answering an approval without running a task.

### Changed

- Antigravity replaces Gemini CLI. Bots that used Gemini CLI now use Antigravity with its default model. Check their settings before you give them new work.
- Buttons, headers, dialogs and toolbars look and behave the same way across screens.
- Notifications leave out the model name, so more of the question or result fits.
- Before you add an MCP server, Pitter shows what it will run or connect to.

### Fixed

- Pitter recovers windows that stop responding and closes more reliably.
- Scheduled work missed while the computer was asleep runs if it is up to 60 minutes late on the same day.
- Messages to an agent are confirmed as sent, and work that shares a folder runs one task at a time.
- Conversations keep the same width and follow live progress only while you are at the bottom.
- A GitHub account stays connected after a temporary connection error.

### Security and privacy

- Stricter checks on pairing attempts, local connections, file paths and the permissions given to agents.
- Bug reports hide more kinds of addresses and credentials. Read the preview before you post, because reports are public.
