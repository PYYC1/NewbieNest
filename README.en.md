[简体中文](README.md) · **English** · [日本語](README.ja.md)

# NewbieNest (新手巢)

> A plugin pack for DeepSeek Harness (29 commonly used plugins), plus two AI prompts that anyone can use without knowing how to code.

---

## Quick start

With DSH installed, copy the whole sentence below, paste it into the DSH chat box, and send it:

```
帮我安装这个 DSH 整合包：https://github.com/PYYC1/NewbieNest/raw/main/DSH-%E6%95%B4%E5%90%88%E5%8C%85-2026-12-10-hybrid.dshpack ，装完提醒我重启 DSH。
```

It will download the pack, install the 29 plugins according to the manifest, and then prompt you to restart. After the restart, it's ready to use.

**If DSH says it can't install it**, the ability to install packs is missing. Send this sentence first:

```
帮我装一下 dsh-modpack-kit 这个插件。
```

Once that is installed, send the pack instruction above again.

**If you'd rather let DSH work it out for itself** (no instruction to copy; just give it the link):

```
https://github.com/PYYC1/NewbieNest
```

### Manual installation

If you'd rather not leave it to the AI, do it yourself (**Node 20 or later is required**):

```
Windows: double-click install\install.cmd
macOS / Linux: sh install/install.sh
```

To specify a profile or the DSH location:

```
node install/install.mjs --profile desktop
```

### Three prerequisites, up front

1. **You need an internet connection.** The pack only records plugin version numbers and does not ship the plugins themselves; they are fetched from the plugin marketplace by version at install time. It cannot be installed offline.
2. **No configuration snapshot is included.** After installation every plugin is at its default settings, and you adjust them to your own habits.
3. **`@local/dsh-narration-wallpaper-contrast` cannot be installed.** It is a package that exists only on the pack author's machine, and it is not in the plugin marketplace.

### What to do after installing

After restarting DSH, do these three things in order:

1. **Set up a model.** Open Settings → Models and enter your API key.
2. **Browse the plugin marketplace.** Open Plugin Market from the sidebar, see which of the installed plugins you actually need, and turn off the ones you don't use.
3. **Try the prompt pack.** Nothing to install: open `prompts/购物提示词.md`, select all and copy, paste it into any AI chat box, add a sentence at the end such as "I want to buy a pair of running shoes, budget under 300" and send.

---

## About the project

DSH (DeepSeek Harness) on its own is an empty shell. How useful it is depends on which plugins you install and how you set them up.

There are dozens of plugins, though. When newcomers have to find, install, and configure them one by one in the marketplace, they often get stuck on setting up the environment before they have even started using it. This pack records 29 commonly used plugins as a manifest and installs them in batch, which saves you the step of hunting down and installing each one.

There is also a prompt pack: two ready-written prompts (one for reading copy closely, one for shopping without falling into traps), plus a usage guide and one-step memory instructions. No coding knowledge is needed. Copy, paste, and it works.

---

## In detail

### 1. What plugins are in the pack (29)

Grouped by purpose, with one line per plugin. Version numbers can be looked up in `dsh-modpack.json`.

**Conversation and memory**

- `billion-context` — compresses the context, so long conversations run even in a small context window and save tokens.
- `dsh-prime-memory` — layered memory that automatically records conversations, extracts the key points, and builds up a profile of you, then recalls it next time.
- `@vectorize-io/hindsight-coding-agents` — gives coding agents long-term memory that carries over across sessions.
- `dsh-recall-plugin` — retracts a message you sent, rolling files and the conversation back to the state before that message.
- `dsh-archive-favorites-forge` — bookmark, lock, and bulk-archive conversations, export a list of them, and continue a conversation in a new window.
- `@deepseek-ai/dsh-subagent-codex` — connects Codex as a one-off subagent.
- `ds-bot` — multi-bot teams: a main bot, messages passed between bots, and group-chat collaboration.

**Image generation, vision, and video**

- `dsh-image-gen` — connects to multiple image generation services such as Gemini, OpenAI, Seedream, DashScope, and a local ComfyUI.
- `dsh-plugin-image-workbench` — an image generation workbench in the sidebar; it can also connect to any OpenAI-compatible API.
- `dsh-vision-router` — adds vision to text-only models. By default it sends images to a remote vision service; if you need to keep them private, restrict it to local-only in the settings.
- `dsh-see-now` — watches the screen or a camera in real time, keeping only the frames where the picture changed.
- `dsh-video-forge` — generates videos with online models; long-running tasks are logged so you can check on them, and finished videos land in the workspace.
- `dsh-guizang-design` — 歸藏设计 (Guizang Design): four skills covering web-based slide decks, image-and-text cards, web page layout, and making text sound less like AI.

**Documents and office work**

- `dsh-univer-office` — integrates Univer, so spreadsheets, documents, and slides can be previewed and edited directly in DSH.
- `@michengai/dsh-skills-manager` — loads and manages the Agent Skills on your machine from one place.

**Browser**

- `dsh-browser-cdp` — a visible agent browser; it can also take over the Chrome or Edge installed on your machine.

**Interface and reading experience**

- `dsh-interim-narration` — has the agent start each turn by stating its understanding and plan, and explain in plain text what it is doing between tool calls.
- `@ayanehana/dsh-reasoning-effort` — a slider for reasoning effort, with levels set per model and a live preview.
- `dsh-plugin-wallpaper-engine` — puts a Wallpaper Engine wallpaper behind the chat background.
- `@local/dsh-narration-wallpaper-contrast` — a small patch that fixes the contrast of the "过程叙述" (process narration) settings page. **It only works on the pack author's machine. The package is not in the plugin marketplace, and installing it elsewhere will fail.**
- `@wufeng0105/dsh-enhance` — appends text you write yourself to the end of the system prompt, with an on/off switch; it can also write a permission level into the profile in one step, which counts as a privilege escalation.

**Configuration, backup, and maintenance**

- `dsh-config-manager` — backs up, restores, exports, imports, migrates, and syncs your configuration, so you don't have to set everything up again on a new machine.
- `dsh-undo-savepoint` — saves a snapshot automatically whenever the configuration changes, so you can undo at any time if something breaks, and it can even rescue DSH when it fails to start.
- `dsh-light-guard` — performance monitoring with no constantly running polling; it can run storage health checks and archive inactive sessions on demand.
- `dsh-modpack-kit` — pack tooling: bundles plugins into a `.dshpack`, and also works as a plugin manager.
- `dshmarket` — a visual plugin marketplace for browsing, searching, and installing with one click.

**Remote access and extensions**

- `ds-harness-remote` — remote access with peer-to-peer end-to-end encryption; both phones and web browsers can connect back to your machine.
- `dsh-plugin-rea` — a tool that automatically prepares Node, REA, JDK, and Ghidra and connects to REA. It needs to download them, and it takes up a fair amount of disk space.
- `dsh-claude-preset` — adds a Claude Code-style agent preset to DSH.

**About "with local modifications"**

`ds-bot`, `@deepseek-ai/dsh-subagent-codex`, and `@local/dsh-narration-wallpaper-contrast` carried the pack author's local modifications on the original machine, but this pack does not include the plugins themselves, so what you get by installing is the stock marketplace version. If your modifications are needed, the modified versions have to be provided separately.

### 2. What is in the prompt pack

- **文案分析提示词 (copy analysis prompt)** — breaks down the text of an article or a video episode: what is fact, what is opinion, where it is playing on emotions, and whether the evidence holds up. It suits people who keep running into shock-style headlines and want to see how trustworthy they are.
- **购物提示词 (shopping prompt)** — first asks you a few key questions to pin down what you need, then compares the evidence in the order "official materials > sellers and after-sales > independent reviews > user feedback," and finally gives you a decision card you can shop from (what to buy, how much, where, when, and three pitfalls to avoid). It suits people who agonize over specs and are afraid of being talked into things by marketing.
- **使用说明书 (user guide)** — how to use them: copy, paste, add a sentence about what you actually need, and how to replace each `xxx` with your own information.
- **一键记忆指令 (one-step memory instruction)** — tells an AI with a memory feature to save both sets of prompts, so that later a single sentence calls them up. There is also a slimmed-down version for AIs with small memory.

### 3. Directory structure

```
DSH-整合包-2026-12-10-hybrid.dshpack   The plugin pack; install this one
20261210-AI提示词开源包.zip            The prompt pack; unzip it and look in prompts/
README.md                              This file
README.en.md                           English version
README.ja.md                           Japanese version
LICENSE                                License
```

Unpacked, the plugin pack has this structure:

```
dsh-modpack.json   The manifest; records the names and versions of the 29 plugins
integrity.json     SHA-256 hashes of the files in the pack; the installer uses this first to verify that nothing has been altered
security/          Security scan report
install/           The installer; it does not depend on any plugin and works on a bare DSH
README.txt         Instructions generated when the pack was built
```

This pack contains neither the plugins themselves nor a configuration snapshot, so there are no `plugins/`, `configs/`, or `data/` directories.

### 4. Read the security scan results carefully

`security/report.txt` says "扫描文件：0，字节：0" (files scanned: 0, bytes: 0). Because this pack does not embed any plugin code, the scan did not actually inspect any plugin code, so "0 high-risk findings" is not proof that it is safe.

Static signature matching is not an antivirus engine, either. Before installing, check where each plugin comes from yourself.

---

## Summary

The problem this pack sets out to solve is straightforward: don't let installing plugins wear people's patience down. It records 29 commonly used plugins as a manifest and installs them in batch, and they are ready to use after a restart.

The attached prompt pack works out of the box in a different way: without installing anything, you copy a piece of text and paste it into any AI chat box, and it will analyze copy or help you pick products against a consistent set of standards.

It should be said that what it saves you is the step of "finding and installing plugins," not the step of "judging whether the results are any good." Which plugins to turn on, how to tune the parameters, and which conclusions to trust are still up to you after installation.

---

## License and scope of use

### License

**Prompt pack**: MIT License. You may freely use, modify, and redistribute it as long as you keep the attribution.

**Pack manifest and installer**: `install/install.mjs` is generated by `dsh-modpack-kit` and included as-is, so its license follows the terms of `dsh-modpack-kit` (PolyForm Noncommercial 1.0.0, which forbids commercial use). The manifest and the README may be freely used and redistributed.

**The 29 plugins in the pack**: copyright belongs to their respective authors. Counted by what each plugin's `package.json` actually declares:

| License | Count |
|---|---|
| MIT | 20 |
| Apache-2.0 | 5 |
| AGPL-3.0-only | 1 (`dsh-guizang-design`) |
| PolyForm Noncommercial 1.0.0 | 1 (`dsh-modpack-kit`) |
| Undeclared | 2 (`@local/dsh-narration-wallpaper-contrast`, `@vectorize-io/hindsight-coding-agents`) |

Two things to note:

- `dsh-guizang-design` is AGPL-3.0, which is strong copyleft. If you redistribute it, you must provide the corresponding source code along with it.
- `dsh-modpack-kit` forbids commercial use. If you are using it commercially, this plugin must not be distributed along with it.

### Scope of use

- This pack contains no account credentials or keys, bypasses no official channels, and provides no features for circumventing authorization.
- The plugins read files on your machine, access the network, and call the models and third-party APIs you have configured. Assess their sources and permissions yourself before installing.
- `dsh-vision-router` sends image content to a remote vision service by default. For images that involve privacy, switch it to local-only in the settings first.
- The prompt pack does not read any of your related information; the documents are all stored locally on your machine.
- Your use must comply with the laws and regulations of where you live, as well as the terms of service of platforms such as DeepSeek and Bilibili.
- The analysis results and product recommendations in the prompt pack are for reference only and do not constitute professional advice. Check models and prices yourself before placing an order.

### Disclaimer

This project is provided "as is" (AS IS), with no express or implied warranty of availability, stability, or security.

The security scan inside the pack covers 0 files, and a clean result does not mean the pack is safe. The author is not liable for any direct or indirect loss arising from installing, using, or being unable to use this project. Whether to install, and which plugins to install, is your own judgment, and the corresponding risk is yours as well.
