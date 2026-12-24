<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drthimble/.github/main/profile/drthimble-night.png">
    <img src="https://raw.githubusercontent.com/drthimble/drthimble/main/icon/drthimble-day.svg" alt="" width="120">
  </picture>
</p>

<h1 align="center">Dr.Thimble</h1>

<p align="center">
  <em>Dr. Thaddeus C. Thimble's Marvellous Remembering Engine</em><br>
  A long-term memory for your AI chats, on your own computer.
</p>

<p align="center">
  <a href="https://github.com/drthimble/drthimble/releases/latest"><b>Download</b></a> ·
  <a href="#user-content-install">Install</a> ·
  <a href="#user-content-what-you-need-besides">What you need</a> ·
  <a href="#user-content-everything-on-one-mac">All on one Mac</a> ·
  <a href="https://github.com/drthimble/drthimble#a-recommended-memory-setup">Recommended setup</a>
</p>

You talk to ChatGPT today, to Claude tomorrow and to Claude Code all day long, and none of them
knows what you told the others. Dr.Thimble collects those chats, turns them into a memory you own,
and lets your AI clients look things up in it.

> your AI chats → **Spine** → memory banks and wikis → **Thalamus** → your AI clients

| Project | What it does |
|:-:|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drthimble/.github/main/profile/drthimble-night.png"><img src="https://raw.githubusercontent.com/drthimble/drthimble/main/icon/drthimble-day.svg" alt="" width="56"></picture><br>[**Dr.Thimble**](https://github.com/drthimble/drthimble) | **Start here.** One zip and one script install both programs on macOS, Windows and Linux. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drthimble/.github/main/profile/spine-night.png"><img src="https://raw.githubusercontent.com/drthimble/spine/main/spine_app/web/static/spine-day.svg" alt="" width="56"></picture><br>[**Spine**](https://github.com/drthimble/spine) | Collects your chats from ChatGPT, Claude, Claude Code, Perplexity, Hermes and OpenWebUI, and writes them into [Hindsight](https://github.com/hindsightai/hindsight) memory banks and git wikis. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drthimble/.github/main/profile/thalamus-night.png"><img src="https://raw.githubusercontent.com/drthimble/thalamus/main/src/thalamus/interfaces/web/static/thalamus-day.svg" alt="" width="56"></picture><br>[**Thalamus**](https://github.com/drthimble/thalamus) | The MCP server your AI clients read that memory through: one address, a token and rights per client, and a trust level on every result. |

Spine and Thalamus also work on their own.

## See it

**Spine:** approve a chat for a shared wiki, confirm an edit Spine proposes, and read the topic page it writes.

<a href="https://github.com/drthimble/spine/blob/main/docs/spine-tour.md"><img src="https://raw.githubusercontent.com/drthimble/spine/main/docs/images/spine-tour.gif" alt="A tour of Spine's app: approve a chat for a shared wiki, confirm an edit Spine proposes, and the topic page it writes"></a>

Too fast? The same tours as still pictures, step by step: [Spine](https://github.com/drthimble/spine/blob/main/docs/spine-tour.md) ·
[Thalamus](https://github.com/drthimble/thalamus/blob/main/docs/thalamus-tour.md) · [setting up Spine](https://github.com/drthimble/spine/blob/main/docs/spine-settings.md)

<details>
<summary><b>Thalamus:</b> sources with their trust levels, a user's rights, and a token that connects Claude Code</summary>
<br>
<a href="https://github.com/drthimble/thalamus/blob/main/docs/thalamus-tour.md"><img src="https://raw.githubusercontent.com/drthimble/thalamus/main/docs/images/thalamus-tour.gif" alt="A tour of Thalamus' app: the sources with their trust levels, a user's rights, and a token that connects Claude Code"></a>
</details>

<details>
<summary><b>Setting up Spine:</b> sources, tags and language model, wikis and Hindsight banks, backup</summary>
<br>
<a href="https://github.com/drthimble/spine/blob/main/docs/spine-settings.md"><img src="https://raw.githubusercontent.com/drthimble/spine/main/docs/images/spine-settings.gif" alt="A tour of Spine's settings: sources, tags and language model, wikis and Hindsight banks, backup"></a>
</details>

## What you need besides

These are programs of their own and not included. You run them yourself or use a hosted one. Each is
optional; an LLM and git are enough to start with.

| | For |
|---|---|
| **An LLM** (any OpenAI-compatible server) | summaries, tags and wikis |
| **git** | the wikis, which are git repositories |
| **[Hindsight](https://github.com/hindsightai/hindsight)**, a memory server | the memory banks |
| **An embedding server and a reranker** | the wiki search by meaning, and one search across all sources |

[What happens without each of them](https://github.com/drthimble/drthimble#what-you-need-besides)

## Everything on one Mac

No cloud needed: a Mac mini M4 Pro with 64 GB of memory runs the LLM, the embedding server, the
reranker and Hindsight, all at the same time. It reads about 550 tokens per second, writes about 55,
and a search by meaning takes less than a second.

**[The setup, step by step →](https://github.com/drthimble/drthimble/blob/main/docs/example-mac.md)**

## Install

1. Install git, download the zip of the [latest release](https://github.com/drthimble/drthimble/releases/latest) and extract it.
2. In the extracted folder, run `sh install.sh` (macOS, Linux) or double-click `install.cmd` (Windows).
3. Spine opens in your browser: add your first source on the settings page **Sources**. From then on, start it
   with the shortcut **Dr.Thimble** (on Linux with `spine-app`).

No Python setup needed. [Updating, uninstalling and the details](https://github.com/drthimble/drthimble#install)

---

A private project by Dr. Thimo-Christian Göllnitz ([Goellnitz](https://github.com/Goellnitz)),
largely written by AI coding agents. Issues are welcome, support is best effort, and I do not take
outside contributions for now. For anything that does not belong in a public issue, write to
contact@drthimble.com; please report security problems to security@drthimble.com.
Licensed under the Apache License 2.0.
