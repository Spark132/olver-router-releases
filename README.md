# Olver Router

A Windows desktop app that runs your AI coding agents for you and tries to spend as few tokens as possible doing it. It works with **Claude** (through Claude Code) and **ChatGPT** (through Codex), on the subscriptions you already pay for.

**[Download for Windows](https://github.com/Spark132/olver-router-releases/releases/latest/download/Olver-Router-setup.exe)** · [All versions](https://github.com/Spark132/olver-router-releases/releases)

![A project: the main agent split one request into two tasks](docs/project.jpg)

*The screenshots show sample data.*

## Contents

[What it is for](#what-it-is-for) · [Install](#install) · [What it does](#what-it-does) · [How it works](#how-it-works) · [Safety and privacy](#safety-and-privacy) · [How it is built](#how-it-is-built) · [Limits](#limits)

## What it is for

AI plans have weekly limits, and most of them is wasted in two ways: a strong model doing small jobs, and long chats being read again and again. Olver Router aims at the same quality of work for fewer tokens:

- It picks a model and effort that fit each task.
- It keeps sessions short, and sums up the old part when work moves elsewhere.
- It splits a project into separate chats, so each one only reads what it needs.
- It shares work between Claude and ChatGPT, and when one reaches its limit the other carries on.

If you would rather choose yourself, pick a model by hand and the app uses that one.

## Install

1. Install [Claude Code](https://claude.com/claude-code) and sign in (`claude auth login`). The app needs it.
2. Install [Git](https://git-scm.com/download/win). Undo and parallel work use it.
3. Optional: install the Codex app from OpenAI and sign in with ChatGPT, to share work with ChatGPT.
4. [Download the installer](https://github.com/Spark132/olver-router-releases/releases/latest/download/Olver-Router-setup.exe) and run it. Windows may warn about an unknown publisher: choose **More info**, then **Run anyway**.

You use your own accounts and your own limits. Nothing is shared with whoever sent you the app.

## What it does

### Chats and projects

- **Chats** work in a folder on your PC, like Claude Code does: they read files, change them and run commands.
- **Projects** have a **main agent**. You tell it what you want; it opens or reuses chats, gives each one a task, and does research and small jobs itself. It can rename, move and archive the project's chats, but not delete them.
- **Speed** sets how many agents work at once: Saver (one), Faster or Fastest (up to three). Faster finishes sooner and uses more tokens.
- **Pause**, **Continue** and **Stop all** control the whole project.
- A message sent while an agent is working is taken as a change: it takes it in and goes on.
- **Queued jobs** run in the background, and in a normal chat can run a check command (such as `npm test`) afterwards.

### Choosing models

| Work | Claude | ChatGPT |
|---|---|---|
| Simple: small edits, texts, short questions | Haiku | GPT Luna |
| In between: a small feature, a clear bug, research | Sonnet | GPT Sol |
| Needs judgement: systems, unclear bugs, looks, 3D | Opus | GPT Astra |

- On **Auto**, a small cheap model reads your message and chooses. The chat says which model it took and why.
- **By hand**, you choose the model in the menu under the message box. It is remembered for that chat.
- **Effort** (Auto, Low to Extra) sets how hard the model thinks.
- For some bigger work on Auto, a strong model writes the plan and another one builds it.
- Opus is preferred for 3D modelling and game design, ChatGPT for interface work. Pictures are made by ChatGPT.
- At a plan's limit, the other plan takes over with a summary of what was done. It never moves to a paid API key.

### While it works

- You see its steps, what it is doing now and a clock.
- With full access, agents save progress pictures, shown in the chat, so you can correct them early.
- After work that used tools, a small model checks whether the agent stopped too early, and sends it back if so.
- A Windows notification tells you when a chat finishes or stops with a problem.
- Closing the window keeps the app beside the clock. If it is closed for real, unfinished work goes on the next time it opens.

### Your files

- Every reply that changed files lists them, with **Undo** and **Redo**.
- Two agents in one folder do not overwrite each other: the second works in a copy, and the changes are joined line by line.
- **Tidying folders:** the AI proposes moves from the file names, you see a preview, and it moves them only after you approve. It can be undone, and it never deletes or overwrites.

### Writing to it

- Attach files and folders by dragging, pasting or the paperclip.
- **Voice:** talk, and your words appear in the message box. Needs a free Gemini key.
- Select text in a reply to quote it or ask about it on the side.
- **Fork** a chat, or hand it off to a new one with a short summary, or open it in Claude Desktop.

### Overview

Tokens used by model and by day, your projects and recent tasks.

![Overview: tokens by model and by plan](docs/overview.jpg)

### Notes

Open an Obsidian vault or any folder of Markdown files: edit, link and search notes, and see them as a graph.

![Notes shown as a graph](docs/notes.jpg)

### Free models (optional)

With a free Gemini or OpenRouter key (Settings), free models choose models, name chats and answer simple questions, so your plans last longer.

### Updates

The app checks for a new version when it opens and then once an hour. With **Update automatically** on (Settings), it installs while you are not using it. Off, you click **Update ready, restart**. Updates are signed, and the app refuses one that is not.

## How it works

```mermaid
flowchart TD
    You([Your message]) --> Pick[Small model picks model and effort]
    Pick --> Chat{Project?}
    Chat -- no --> Agent[Claude Code or Codex works in your folder]
    Chat -- yes --> Main[Main agent plans]
    Main --> Jobs[Queue of tasks, up to 3 at once]
    Jobs --> Agent
    Agent --> Check[Did it stop too early?]
    Check -- yes --> Agent
    Check -- no --> Reply([Reply, changed files, Undo])
```

The app does not talk to the models with its own account. It starts the official command line tools on your PC and reads what they report:

- **Claude:** `claude` in print mode, with a stream of JSON events. A chat resumes the same session.
- **ChatGPT:** `codex exec --json`, with the login of the Codex app.
- **Chat only and free models:** plain web requests.

Moving a chat to a weaker model means that model reads the whole chat again, so the app only does it when that is actually cheaper (`worth_moving_down` in `router.rs`).

## Safety and privacy

**Full access is the default.** Agents can run commands, work outside the folder and use the tools you connected to Claude Code or Codex. Each tool's own automatic check stops many risky actions, not all. You can switch a chat to:

| Access | What the agent can do |
|---|---|
| Full access | Commands, files, internet, your connected tools. Uses more tokens |
| Can edit files | Claude gets file tools only; ChatGPT may also run commands, without internet |
| Read only | Looks, changes nothing |

- Chats are stored only on your PC, in `%APPDATA%\com.olverweb.router`.
- Undo history is stored in `%LOCALAPPDATA%\com.olverweb.router`, for 30 days. It leaves out what Git ignores, and very large files.
- API keys and ChatGPT tokens are encrypted with Windows (DPAPI), never logged and never shown to the interface.
- The app does not read or forward Claude.ai cookies or tokens.
- Free model providers may keep what you send and train on it. Mark a chat or project **Private** to keep it away from them. Voice is off there.
- Check that your use fits the current terms of Anthropic, OpenAI and Google. This is an independent project, not made or endorsed by them.

## How it is built

The source code is in a private repository; this page describes it.

| Part | Choice |
|---|---|
| Desktop shell | Tauri 2 (the Windows WebView2) |
| Backend | Rust, Tokio |
| Interface | React 19, TypeScript, Tailwind CSS 4, Vite |
| Storage | SQLite |
| Updates | Tauri updater, signed releases on GitHub |

| File in `src-tauri/src` | What is in it |
|---|---|
| `main.rs` | Commands the interface calls, runs, takeover between plans, updates |
| `router.rs` | Rules the picking model follows, finishing check, cache cost |
| `plan.rs` | The project's main agent |
| `claude.rs`, `codex.rs` | Starting each tool and reading its stream |
| `jobs.rs` | Queue of background tasks |
| `space.rs` | Undo, separate copies, joining changes |
| `moves.rs` | Folder tidying |
| `free.rs` | Gemini and OpenRouter, voice to text |
| `notes.rs` | Vaults, links, search, graph |
| `store.rs` | The database |
| `secrets.rs` | Encrypted keys and tokens |

The interface is in `src`. `api.ts` has two versions of the backend: the real one, and a mock with sample data used in a browser.

## Limits

- Windows only.
- Claude Code is required; ChatGPT through Codex is optional.
- The token savings come from a few small measurements, not long use.
- Undo does not cover files Git ignores, Git projects inside the folder, or changes made inside other programs.
- The list of free models is fixed and may stop working if a provider changes it.
