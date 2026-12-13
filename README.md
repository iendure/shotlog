# Shotlog by ENDURE: Screenshot orchestration for Arch Linux.

> **Turn screenshot chaos into a searchable, chronological archive. 📸 Monitor-aware capture, active window detection, PNG/JPG with quality control, smart naming, Rofi browser, auto-archive. 🗂️ Silent mode, dry-run, portable Bash.**

📦 **Repo on Github:** [github.com/iendure/autostart-xfce](https://github.com/iendure/autostart-xfce/) · **ENDURE Apps:**  [apps.endure.digital](https://apps.endure.digital/)

&nbsp;

<a href="https://endure.digital" title="ENDURE Shotlog — Screenshot orchestration for Arch Linux"><img src="https://raw.githubusercontent.com/iendure/shotlog/refs/heads/main/og-image.jpg" alt="ENDURE Shotlog — Screenshot orchestration for Arch Linux" width="100%" /></a>

**A Declarative, Flag-Driven Screenshot Manager — Multi-Monitor Aware, Active Window Detection, Format & Quality Control (PNG/JPG, 0–100), Rofi Browsing, Chronological Auto-Archive, and a File Vault for Anything Above 45 KB.**

`#screenshot` `#linux` `#arch-linux` `#bash` `#xfce` `#scrot` `#rofi` `#productivity` `#sysadmin` `#endure` `#shotlog`

[![Author](https://img.shields.io/badge/Author-ENDURE%20(%40iendure)-00e0af?style=for-the-badge)](https://github.com/iendure)
[![Website](https://img.shields.io/badge/Garden-endure.digital-111317?style=for-the-badge)](https://endure.digital)
[![Lab](https://img.shields.io/badge/Lab-endure.digital%2Fen%2Flab-161b22?style=for-the-badge)](https://endure.digital/en/lab/)
[![License](https://img.shields.io/badge/License-MIT-1e293b?style=for-the-badge)](LICENSE)

[![GitHub](https://img.shields.io/badge/GitHub-%40iendure-111827?style=for-the-badge&logo=github)](https://github.com/iendure)
[![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@endure.digital/)
[![Instagram](https://img.shields.io/badge/Instagram-%40endure.digital-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/endure.digital/)
[![X](https://img.shields.io/badge/X-%40endure__digital-000000?style=for-the-badge&logo=x)](https://x.com/endure_digital)

---

<a href="https://endure.digital">
  <img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE — Built to last" title="ENDURE — Built to last" width="420" />
</a>

## Executive Summary & Quick Commands

> Shotlog turns screenshot chaos into a chronological, searchable, context-rich archive — with format, quality, monitor and naming control on every capture.

Taking screenshots is easy. **Finding them three months later** is the hard part. Most screenshot tools dump timestamped PNGs into a single folder, then you spend minutes scrolling `~/Pictures` trying to find "that one terminal capture from the meeting". **ENDURE Shotlog** replaces that mess with a single auditable Bash script that:

- Names every capture `timestamp_App - Title [session] #Screenshot.ext`
- Knows which monitor your cursor is on (multi-monitor setups)
- Lets you pick PNG or JPG and a quality from `0` to `100`
- Browses the archive through Rofi (fuzzy search)
- Files everything chronologically under `YYYY/MM/YYYY-MM-DD/`
- Has a "vault" for any file above `45 KB` (PDFs, HTML, notes)
- Can be fully silenced (`--silent`) when scripting
- Runs a dry-run (`SHOTLOG_DRY_RUN=true`) so you can audit without capturing
- Stays out of your way when you're done with the defaults

### Quick Commands

> Copy-paste to install dependencies, run the installer, and take your first captures.

1. **Install runtime dependencies (Arch Linux family):**

~~~bash
sudo pacman -Syu --needed scrot xdotool xorg-xprop xorg-xrandr rofi
~~~

2. **Clone and install `shotlog` into your `$PATH`:**

~~~bash
git clone https://github.com/iendure/shotlog.git ~/dev/shotlog
cd ~/dev/shotlog
chmod +x shotlog
mkdir -p ~/.local/bin
ln -sf ~/dev/shotlog/shotlog ~/.local/bin/shotlog
~~~

3. **Take your first captures:**

~~~bash
shotlog w        # active window (PNG @ 90)
shotlog d        # full desktop (all monitors)
shotlog m        # monitor under cursor
shotlog a        # interactive area (ESC cancels cleanly)
~~~

<br><br>

---

## Table of Contents

> Navigation map across shotlog's architecture, configuration, feature deep dives, **use cases**, troubleshooting, and ENDURE ecosystem links.

<details>
<summary><strong>Expand Full Documentation Index (20+ Sections)</strong></summary>

* [Executive Summary & Quick Commands](#executive-summary)
* [Why Shotlog Exists — The Problem It Solves](#why-shotlog)
* [How Shotlog Works — Architecture & Flow](#architecture)
* [Dependencies & Compatibility](#dependencies)
* [Installation & Setup](#installation)
* [Configuration Reference — Env Vars & Flags](#configuration)
* [Feature Deep Dive](#feature-deep-dive)
  * [Smart Naming](#smart-naming)
  * [Monitor Awareness](#monitor-awareness)
  * [Format & Quality Control](#format-quality)
  * [Silent Mode & Dry-Run](#silent-mode)
  * [Rofi Browsing & File Vault](#rofi-browsing)
  * [Auto-Archive](#auto-archive)
* [Use Cases — 20 Real Scenarios](#use-cases)
  * [Developers & Engineers](#use-case-dev)
  * [Designers & Creators](#use-case-design)
  * [Sysadmins & DevOps](#use-case-sysadmin)
  * [Researchers & Writers](#use-case-research)
  * [Security & Forensics](#use-case-security)
  * [Students & Teachers](#use-case-education)
  * [Content Creators & Streamers](#use-case-content)
  * [Automation & Scripting](#use-case-automation)
* [Keyboard Shortcuts & Bindings](#keybindings)
* [Troubleshooting & Diagnostics](#troubleshooting)
* [Frequently Asked Questions (FAQ)](#faq)
* [Comparison with Other Tools](#comparison)
* [SEO, GEO & ENDURE Ecosystem Links](#seo-geo-ecosystem)
* [Common Search Terms](#common-search-terms)
* [Tags](#tags)
* [Part of ENDURE](#part-of-endure)
* [ENDURE Ecosystem](#endure-ecosystem)

</details>

---

## Why Shotlog Exists — The Problem It Solves

> Most screenshot tools capture the image and forget about it. Shotlog captures the image *and every piece of context around it* — app, window title, session, timestamp, monitor — then files it where you can find it later.

A comparison with the default tools:

| Capability | `scrot` | `xfce4-screenshooter` | `flameshot` | **shotlog** |
| :--- | :---: | :---: | :---: | :---: |
| Active window | ✅ | ✅ | ✅ | ✅ |
| Full desktop | ✅ | ✅ | ✅ | ✅ |
| Monitor under cursor | ❌ | ❌ | ❌ | ✅ |
| Interactive area | ✅ | ✅ | ✅ | ✅ |
| Format control (PNG/JPG) | manual | manual | manual | ✅ flag/env |
| Quality control (0-100) | manual | manual | GUI only | ✅ flag/env |
| Smart naming (app + title) | ❌ | ❌ | ❌ | ✅ |
| Chronological archive | ❌ | ❌ | ❌ | ✅ automatic |
| Fuzzy browser (Rofi) | ❌ | ❌ | ❌ | ✅ |
| Cross-file vault (PDF, HTML…) | ❌ | ❌ | ❌ | ✅ |
| Silent mode | partial | ❌ | ❌ | ✅ |
| Dry-run | ❌ | ❌ | ❌ | ✅ |
| Pure Bash, no daemon | ✅ | ❌ | ❌ | ✅ |

**What makes shotlog different:** it treats a screenshot as **a named, dated, contextful artifact** — not just a file. That is the difference between "finding it in 2 seconds" and "searching for 5 minutes".

---

## How Shotlog Works — Architecture & Flow

> Shotlog runs in six deterministic stages on every capture — dependency check, config validation, CLI pre-scan, filename generation, scrot execution, post-capture handling.

~~~text
+-------------------------------------------------------------------+
|                     SHOTLOG EXECUTION FLOW                        |
|                                                                   |
|  [1] Dependencies   scrot · xdotool · xprop · xrandr · rofi       |
|           │                                                       |
|           ▼                                                       |
|  [2] Config        SHOTLOG_FORMAT · SHOTLOG_QUALITY · …           |
|                    validate → normalize → fail fast on bad input  |
|           │                                                       |
|           ▼                                                       |
|  [3] CLI pre-scan  -f/--format · -q/--quality · --silent          |
|                    (anywhere in argv, before or after subcommand) |
|           │                                                       |
|           ▼                                                       |
|  [4] Generate name timestamp_App - Title [session] #Shot.ext      |
|           │                                                       |
|           ▼                                                       |
|  [5] Run scrot     capture (window | desktop | monitor | area)    |
|                    ├─ on success → log + notify                   |
|                    ├─ on cancel  → warn only, exit 0              |
|                    └─ on failure → die with scrot stderr          |
|           │                                                       |
|           ▼                                                       |
|  [6] Post-capture  (no state kept; each shot is independent)      |
+-------------------------------------------------------------------+
~~~

**Design principles** (aligned with ENDURE philosophy):

- **One tool, one job.** Shotlog captures screenshots. Archiving, browsing and vaulting are *adjacent* operations (subcommands `k`, `e`, `v`), not coupled to capture.
- **Terminal-first.** Every operation is a subcommand; every option is a flag or env var. Rofi is a *visual* layer on top, not a requirement.
- **No telemetry.** No network calls, no analytics. The only outbound effect is `notify-send` (opt-out via `--silent`).
- **Built to last.** Pure Bash, POSIX-ish, depends only on long-lived Arch tools (`scrot`, `xdotool`, `xrandr`).

---

## Dependencies & Compatibility

> Shotlog requires five X11 tools that are all standard on Arch, EndeavourOS, CachyOS and Manjaro. No Python, no Node, no daemon.

| Dependency | Arch package | Purpose | If missing |
| :--- | :--- | :--- | :--- |
| `scrot` | `scrot` | Capture engine | required |
| `xdotool` | `xdotool` | Active window / mouse location | required |
| `xprop` | `xorg-xprop` | Read window title and class | required |
| `xrandr` | `xorg-xrandr` | Enumerate monitors and geometries | required |
| `rofi` | `rofi` | Interactive browser (`e` and `v` subcommands) | required |

Optional (silently skipped if absent):

| Dependency | Purpose |
| :--- | :--- |
| `notify-send` | Desktop notification after capture (opt-out via `--silent`) |
| `xdg-user-dir` | Resolve the `PICTURES` directory |
| `xdg-open` | Open folders and files (`o`, `e`, `v`) |

### Tested distributions

| Distribution | Status | Notes |
| :--- | :--- | :--- |
| Arch Linux | ✅ Primary | Author's daily environment |
| EndeavourOS | ✅ Tested | Same packages as Arch |
| CachyOS | ✅ Tested | Compatible |
| Manjaro | ✅ Tested | Compatible |
| Debian / Ubuntu (X11) | ⚠️ Partial | `scrot`, `xdotool`, `xprop`, `xrandr`, `rofi` all available; naming depends on X11 session |
| Wayland sessions | ❌ Not targeted | `scrot`, `xdotool` are X11-only. Use `grim` + `slurp` instead |

**X11 only.** Shotlog does not support Wayland. This is intentional: `scrot`, `xdotool` and `xprop` are X11 tools that work reliably on every XFCE, i3, bspwm or Openbox session. On Wayland, use `grim` + `slurp` + `wl-copy` (different design).

---

## Installation & Setup

> Three steps: clone, install into `$PATH`, alias if desired.

### 1. Clone the repository

~~~bash
git clone https://github.com/iendure/shotlog.git ~/dev/shotlog
cd ~/dev/shotlog
chmod +x shotlog
~~~

### 2. Install into `$PATH`

~~~bash
mkdir -p ~/.local/bin
ln -sf ~/dev/shotlog/shotlog ~/.local/bin/shotlog
# Verify:
command -v shotlog
~~~

### 3. (Optional) Install dependencies

~~~bash
# Arch family
sudo pacman -Syu --needed scrot xdotool xorg-xprop xorg-xrandr rofi

# Debian family
sudo apt install -y scrot xdotool x11-utils x11-xserver-utils rofi
~~~

### 4. (Optional) Bind to keyboard shortcuts

In XFCE, `Settings → Keyboard → Application Shortcuts`, add:

| Shortcut | Command |
| :--- | :--- |
| `Print` | `shotlog d` (full desktop) |
| `Shift+Print` | `shotlog w` (active window) |
| `Ctrl+Print` | `shotlog m` (monitor under cursor) |
| `Ctrl+Shift+Print` | `shotlog a` (area) |

For i3/bspwm/sway, add to your `sxhkdrc`:

~~~text
Print
    shotlog d
shift + Print
    shotlog w
ctrl + Print
    shotlog m
ctrl + shift + Print
    shotlog a
~~~

---

## Configuration Reference — Env Vars & Flags

> Three levels of control: env vars for persistence, CLI flags for one-off overrides, built-in defaults otherwise.

### Priority order (highest wins)

1. **CLI flags** `-f` / `-q` / `--silent`
2. **Environment variables** `SHOTLOG_FORMAT`, `SHOTLOG_QUALITY`, `SHOTLOG_SILENT`, `SHOTLOG_DEBUG`, `SHOTLOG_DRY_RUN`, `PIC`, `SESSION`
3. **Built-in defaults** (PNG, quality 90, no silent, no dry-run)

### Environment Variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `SHOTLOG_FORMAT` | `png` | Output format: `png` / `jpg` / `jpeg` |
| `SHOTLOG_QUALITY` | `90` | JPEG quality `0..100` (`0` = scrot default, ignored for PNG) |
| `SHOTLOG_SILENT` | `false` | Suppress notifications and `info`/`success` output |
| `SHOTLOG_DEBUG` | `false` | Verbose per-step trace to stderr |
| `SHOTLOG_DRY_RUN` | `false` | Print actions without executing `scrot` |
| `PIC` | `xdg-user-dir PICTURES` | Override the base directory |
| `SESSION` | `DESKTOP_SESSION` | Session tag embedded in filenames |

### CLI Flags

| Flag | Values | Purpose |
| :--- | :--- | :--- |
| `-f`, `--format` | `png` / `jpg` / `jpeg` | Output format (overrides `SHOTLOG_FORMAT`) |
| `-q`, `--quality` | `0..100` | JPEG quality (overrides `SHOTLOG_QUALITY`) |
| `--silent` | (no value) | Suppress notifications and info/success output |
| `-h`, `--help` | — | Full help |
| `-V`, `--version` | — | Version + active defaults |

### Quality semantics

| Format | Quality | Behavior |
| :--- | :--- | :--- |
| `png` | any | **PNG lossless.** Quality is ignored silently. |
| `jpg` | `0` | JPEG with scrot's built-in default (~75). No `-q` passed. |
| `jpg` | `1..100` | JPEG with `-q N`. `100` = maximum, `1` = minimum. |

### Persistent configuration (`.bashrc` / `.profile`)

~~~bash
# Enduring preferences
export SHOTLOG_FORMAT="png"
export SHOTLOG_QUALITY=90
export SHOTLOG_SILENT=false

# Convenient aliases
alias shots='SHOTLOG_SILENT=true shotlog'
alias shotj='SHOTLOG_FORMAT=jpg SHOTLOG_QUALITY=95 shotlog'
~~~

---

## Feature Deep Dive

### Smart Naming

> Every capture is named `timestamp_App - Title [session] #Screenshot.ext`, sanitized for filesystems but preserving Spanish accents.

**Example output:**

~~~text
2026-12-07_19.43.28_138917578_[xfce4-terminal] - terminal [pro@EndeavourOS-xfce] #Screenshot.png
~~~

**What is preserved and what is stripped:**

- ✅ Preserved: alphanumeric, spaces, dashes, underscores, Spanish accents (`áéíóúñ`)
- ❌ Replaced with `_`: `<>«»¢„“”µ|!$%&/?*\\^:;,`
- 🔻 Trimmed: leading and trailing `_`

**Why this matters:** the filename already contains the app name and window title, so `ls` and `find` become powerful search tools without any database.

---

### Monitor Awareness

> On multi-monitor setups, `shotlog m` captures **only the monitor where your cursor is**, not the entire combined desktop.

**How it works:**

1. Read the mouse position via `xdotool getmouselocation --shell`
2. Read every monitor geometry via `xrandr --query | grep " connected"`
3. Find which `width x height + x_offset + y_offset` contains the cursor
4. Call `scrot -a <x>,<y>,<w>,<h> <filepath>`

**Example output** (2 monitors, cursor on the right one):

~~~text
$ shotlog m
✓ Monitor: 2026-12-07_19.43.28_138917578_[xfce4-terminal] - terminal [pro@EndeavourOS-xfce] #Screenshot.png
~~~

The resulting PNG contains only the right monitor, not a 3840×1080 stitched image.

---

### Format & Quality Control

> Choose PNG for lossless, JPG for small files. Quality range is `0` (scrot default) to `100` (max).

~~~bash
# PNG (lossless, larger)
shotlog w                       # default PNG @ 90 (quality ignored)

# JPEG at various qualities
shotlog -f jpg -q 95 w          # ~500KB, sharp
shotlog -f jpg -q 50 w          # ~80KB, still readable
shotlog -f jpg -q 0 w           # scrot default (~75)

# Via env var (persistent)
export SHOTLOG_FORMAT=jpg SHOTLOG_QUALITY=92
shotlog d
unset SHOTLOG_FORMAT SHOTLOG_QUALITY
~~~

**Validation:** invalid values fail fast with exit code `2`:

~~~bash
$ shotlog -f gif w
x Invalid format 'gif' (expected: png | jpg | jpeg).
$ echo $?
2
~~~

---

### Silent Mode & Dry-Run

> Two ways to keep shotlog from getting in your way: `--silent` for scripting, `SHOTLOG_DRY_RUN=true` for auditing.

**Silent mode** (`--silent`):

| Message type | Behavior in silent |
| :--- | :--- |
| `i` info (`Select an area…`) | ❌ Suppressed |
| `✓` success (`Window: …`) | ❌ Suppressed |
| `!` warn (`selection cancelled`) | ✅ Still shown |
| `x` error (`scrot failed`) | ✅ Still shown |
| Desktop notification | ❌ Suppressed |

**Dry-run** (`SHOTLOG_DRY_RUN=true`):

~~~bash
$ SHOTLOG_DRY_RUN=true shotlog -f jpg -q 95 w
i [dry-run] scrot -q 95 -u /a/media/pic/shotlog/2026/12/2026-12-07/…jpg
~~~

The command is printed but `scrot` is **not** executed. Perfect for verifying a keybinding before trusting it.

**Both together** — silent dry-run:

~~~bash
$ SHOTLOG_DRY_RUN=true shotlog --silent w
$ echo $?
0
~~~

Nothing printed, nothing captured.

---

### Rofi Browsing & File Vault

> Two ways to find old captures: `shotlog e` (browse all PNGs) and `shotlog v` (browse anything above 45 KB).

**`shotlog e` — Explore captures**

Enumerates every PNG in the shotlog tree, sorted by modification time, opens the selected file with `xdg-open`.

~~~bash
$ shotlog e
# Opens Rofi with a list of captures
# Selected file → opened in your default image viewer
~~~

**`shotlog v` — File Vault**

Same as `e`, but includes:
- Images (`*.png`, `*.jpg`, `*.jpeg`)
- Documents (`*.html`, `*.txt`, `*.pdf`)
- **Only files larger than 45 KB**

This is for the files you actually care about — the long PDF you wanted to bookmark, the screenshot of an entire webpage, the HTML export of an article. Small PNGs (which are probably routine captures) are excluded.

---

### Auto-Archive

> Loose PNGs at the root of `SHOTLOG_DIR/` are moved into `YYYY/MM/YYYY-MM-DD/` folders based on their modification time.

~~~bash
$ shotlog k
i Organizing loose files in /a/media/pic/shotlog/ ...
✓ Archive complete.
~~~

Before:

~~~text
shotlog/
├── 2026-12-01_20.52.png
├── 2026-12-02_09.30.png
└── 2026-12-07_19.43.png
~~~

After:

~~~text
shotlog/
├── 2026/12/2026-12-01/
│   └── 2026-12-01_20.52.png
├── 2026/12/2026-12-02/
│   └── 2026-12-02_09.30.png
└── 2026/12/2026-12-07/
    └── 2026-12-07_19.43.png
~~~

---

## Use Cases — 20 Real Scenarios

> Concrete situations where shotlog saves time, prevents mistakes, or unlocks a workflow that other tools do not support.

### Developers & Engineers

**1. Bug report capture with context.**
When you file a GitHub issue, you need to show the app and the window title. `shotlog w` embeds both in the filename: `[firefox] - bug report page [pro@arch] #Screenshot.png`. The maintainer immediately knows what you captured.

**2. Before/after refactor evidence.**
Renaming a UI element? Use `shotlog w` before and after the change. The chronological archive (`shotlog k`) files both under the same date folder — side-by-side comparison is one `ls` away.

**3. Documentation screenshots by window.**
Writing a technical guide? `shotlog w` names each screenshot after the app you're showing (e.g., `[code] - main.py [pro@arch]`). When you assemble the guide, `ls -1 | grep '\[code\]'` gives you every screenshot of your editor.

**4. Multi-monitor developer setups.**
You have three monitors: code on the left, docs on the right, terminal on the middle. Instead of capturing all three (`shotlog d`), use `shotlog m` to grab **only** the monitor you need. No cropping after the fact.

**5. Screenshot-driven PRs.**
Add a screenshot to every pull request showing the visual change. `shotlog -f jpg -q 85 w` produces a small JPG (~200 KB) that GitHub accepts without compression, while preserving enough quality for reviewers to see the diff.

### Designers & Creators

**6. UI comparison across releases.**
Tracking a design evolution over months? `shotlog a` (area) lets you crop the exact UI region. The auto-archive groups captures by date, so you can diff last month's UI against this month's with `shotlog e`.

**7. Color palette extraction.**
Take a screenshot with `shotlog -f png w`, open it in GIMP or Krita, extract the palette. PNG lossless means colors are exact, not approximated by JPEG compression artifacts.

**8. Presentation prep.**
You're building a slide deck and need 30 screenshots. `SHOTLOG_FORMAT=jpg SHOTLOG_QUALITY=95 shotlog d` in a loop produces consistent, high-quality JPGs. The smart naming already tells you which slide belongs where.

**9. Mood board assembly.**
`shotlog e` (explore) gives you a Rofi searchable list of every screenshot, sorted by newest. Type a keyword and jump straight to the mood board reference you captured last Tuesday.

**10. Client review documentation.**
`shotlog w` with the client's browser in focus captures the app name and title, so when you send screenshots to the client, they can trace each one to a specific page.

### Sysadmins & DevOps

**11. Server monitoring evidence.**
`shotlog m` (monitor under cursor) captures only the monitoring dashboard, not your chat window next to it. Ideal for incident reports where you need clean evidence.

**12. Config change before/after.**
Editing `/etc/fstab`? `shotlog w` before and after. The timestamp in the filename proves the order of operations.

**13. Cron job output capture.**
Wrap shotlog in a cron entry with `--silent` to capture the desktop every N minutes during a debugging session. Zero output, no notifications, just a chronological record.

**14. Remote SSH session documentation.**
Screenshot your terminal with `shotlog w`. The filename contains `[xfce4-terminal] - user@host:~ [session]`, so you know exactly which SSH session you captured months later.

**15. Multi-monitor incident response.**
Cursor on the "wrong" monitor? `shotlog m` figures it out. No need to crop after the fact, no need to guess which monitor had the error.

### Researchers & Writers

**16. Source citation with URL in filename.**
`shotlog w` while your browser shows the article — the filename embeds the article title. Six months later, `ls | grep "attention"` finds the screenshot without opening anything.

**17. Interview transcription evidence.**
Recording a research interview over video call? `shotlog -f jpg -q 90 d` captures the full call, timestamped, in the auto-archive tree. Every shot proves the date and the participants.

**18. Book reference collection.**
Reading a PDF on screen? `shotlog v` (vault, files >45 KB) is designed for this. It surfaces PDFs, HTML exports and large screenshots in a single Rofi browser, sorted by recency.

### Security & Forensics

**19. Incident evidence chain.**
`shotlog -f png -q 100 w` produces lossless evidence with the exact app name and window title in the filename. The chronological archive preserves the chain-of-custody by date. No hidden metadata, no compression artifacts, no ambiguity.

**20. Threat detection triage.**
Spotting a suspicious login? `shotlog m` captures only the monitor with the login screen. The monitor-aware logic prevents accidentally including unrelated windows from other monitors.

### Students & Teachers

**21. Lecture slide capture.**
Online class on the left monitor, notes on the right. `shotlog m` captures only the slides. No distracting desktop in the background.

**22. Homework submission evidence.**
Submit screenshots of your terminal output. `shotlog w` captures the terminal with the command visible in the filename: `[xfce4-terminal] - grading script [student@laptop]`. Proof that it ran, when it ran.

**23. Study material archive.**
Every screenshot you take during a semester lives under `2026/09/`, `2026/10/`, `2026/11/`, etc. Finding "that one diagram from week 6" is a Rofi search away.

### Content Creators & Streamers

**24. Thumbnail candidates.**
Streaming a game? `shotlog d` captures the full desktop; the auto-archive keeps every capture by date. Browse with `shotlog e` to find the perfect frame for your thumbnail.

**25. Before/after for tutorials.**
Recording a "before" and "after" of a software change? Use `shotlog w` for both. The filenames sort alphabetically by timestamp — perfect for side-by-side video editing.

**26. Reaction capture for editing.**
`shotlog a` (area) lets you crop the exact region of your facecam for a reaction shot. Quality control (`-q 95`) preserves expression details.

### Automation & Scripting

**27. CI-style screenshot testing.**
Wrap shotlog in a test script:
~~~bash
SHOTLOG_SILENT=true SHOTLOG_FORMAT=png shotlog -f png w
# Compare against baseline with ImageMagick:
compare baseline.png "$(ls -t shotlog/*/*/*.png | head -1)" diff.png
~~~
If `diff.png` is empty, the UI hasn't changed.

**28. Periodic documentation generation.**
Cron entry: every hour, capture the dashboard with `--silent`. Zero noise, all evidence. Combine with `shotlog k` nightly to keep the archive clean.

**29. Slack/Discord bot integration.**
On a keyboard shortcut, run `shotlog --silent -f jpg -q 90 a` then pipe to `curl -F file=@$(latest.png) $SLACK_WEBHOOK`. Instant screenshot sharing with zero friction.

**30. Auto-upload to Nextcloud/Seafile.**
After `shotlog k` (archive), rsync the `shotlog/` directory to your NAS. Everything is named consistently, so versioning just works.

---

## Keyboard Shortcuts & Bindings

> Wire shotlog into your existing hotkey system. The subcommands are designed for global bindings.

### XFCE (Application Shortcuts)

Settings → Keyboard → Application Shortcuts:

| Shortcut | Command | Effect |
| :--- | :--- | :--- |
| `Print` | `shotlog d` | Full desktop, PNG |
| `Shift+Print` | `shotlog w` | Active window, PNG |
| `Ctrl+Print` | `shotlog m` | Monitor under cursor |
| `Ctrl+Shift+Print` | `shotlog a` | Interactive area |
| `Super+Print` | `shotlog e` | Rofi browser of all captures |
| `Super+Shift+Print` | `shotlog v` | Rofi vault (files >45 KB) |

### i3 / bspwm / Openbox (sxhkd)

~~~text
Print
    shotlog d
shift + Print
    shotlog w
ctrl + Print
    shotlog m
ctrl + shift + Print
    shotlog a
super + Print
    shotlog e
~~~

### DWM / Xmonad / Qtile

~~~c
/* dwm config.h */
static const char *shotdesk[]  = { "shotlog", "d", NULL };
static const char *shotwin[]   = { "shotlog", "w", NULL };
static const char *shotmon[]   = { "shotlog", "m", NULL };
static const char *shotarea[]  = { "shotlog", "a", NULL };
~~~

### Scripted batch (bashrc aliases)

~~~bash
alias sshot='shotlog a'
alias wshot='shotlog w'
alias dshot='shotlog d'
alias mshot='shotlog m'
alias shot-browse='shotlog e'
alias shot-vault='shotlog v'
~~~

---

## Troubleshooting & Diagnostics

> Common failure modes and how to resolve them without re-reading the source.

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |
| `Required command 'scrot' not found` | Missing dependency | `sudo pacman -S scrot` |
| `Invalid SHOTLOG_FORMAT='gif'` | Bad env var or flag | Use `png`, `jpg`, or `jpeg` |
| `Invalid SHOTLOG_QUALITY='150'` | Out of range | Use `0..100` |
| `Area: selection cancelled by user` | You pressed ESC | Not an error — exit 0 |
| `No monitor matched cursor position` | Cursor outside all monitor bounds | Check `xrandr` — usually a VM or remote session quirk |
| Empty output file | Race condition on slow disk | Verify with `SHOTLOG_DRY_RUN=true` first |
| Rofi shows nothing in `e` | Empty directory (first run) | Take at least one screenshot first |
| Notifications never appear | `notify-send` missing, or `--silent` active | Install `libnotify`; remove `--silent` |
| Wayland session | `scrot`/`xdotool` require X11 | Use `grim` + `slurp`; shotlog is X11-only |
| Filenames contain odd characters | Unusual window title | Expected; sanitizer replaces dangerous glyphs with `_` |

### Verifying the environment

~~~bash
# 1. Dependencies
for cmd in scrot xdotool xprop xrandr rofi; do command -v "$cmd" || echo "MISSING: $cmd"; done

# 2. X session
echo "DISPLAY=$DISPLAY SESSION=$SESSION"

# 3. Dry-run a capture
SHOTLOG_DRY_RUN=true shotlog -f jpg -q 95 w

# 4. Verify monitor detection
xdotool getmouselocation --shell
xrandr --query | grep " connected"
~~~

---

## Frequently Asked Questions (FAQ)

> Answers to the questions developers, sysadmins and Arch users ask most about shotlog.

**What does shotlog do?**
A Bash script that captures screenshots (window, desktop, monitor, area) with configurable format (PNG/JPG) and quality (`0..100`), names them with app + title + timestamp + session, and files them chronologically. Plus Rofi browsing and a file vault for cross-format search.

**Is it X11 only?**
Yes. `scrot`, `xdotool` and `xprop` are X11 tools. On Wayland, use `grim` + `slurp` instead (different design, different tool).

**Does it support multi-monitor?**
Yes. `shotlog m` captures **only the monitor under the cursor** — not a stitched combined image. This is the feature most screenshot tools lack.

**Can I control the output format and quality?**
Yes. `-f png|jpg|jpeg` for format, `-q 0..100` for JPEG quality. PNG is lossless (quality ignored). `0` means "use scrot default".

**What happens when I cancel an area selection?**
The script logs `! Area: selection cancelled by user.` and exits with **0** — a cancel is not an error. This is by design.

**Is it safe in scripts?**
Yes. Use `--silent` (or `SHOTLOG_SILENT=true`) to suppress info/success output, and `SHOTLOG_DRY_RUN=true` to audit first.

**Does it write anything to disk besides screenshots?**
No logs by default. Every capture writes exactly one file at the computed path. The `archive` subcommand only moves PNGs already in `SHOTLOG_DIR`.

**How do I change the save location?**
Set `PIC=/path/to/dir` before invoking `shotlog`, or `export PIC=/path/to/dir` in your `~/.bashrc`. The script appends `/shotlog` automatically.

**Can I use it with XFCE's built-in screenshot daemon?**
You *can*, but you shouldn't — they fight for the same keybindings. Disable `xfce4-screenshooter`'s keyboard shortcuts first (Settings → Keyboard → Application Shortcuts).

**Does it work on Wayland at all?**
The `e` (explore), `v` (vault), `k` (archive) and `o` (open folder) subcommands work on Wayland. Only the capture subcommands (`w`, `d`, `m`, `a`) fail because they need X11.

**How do I uninstall it?**
Delete the symlink (`rm ~/.local/bin/shotlog`), delete the repo (`rm -rf ~/dev/shotlog`), and delete the archive (`rm -rf ~/Pictures/shotlog`). The script writes no config outside your `$HOME` and no system files.

**Can I contribute translations?**
Yes. The script is English-only by design (per ENDURE style guide), but the README can be localized. Open a PR with a `README.es.md` or `README.pt.md` alongside the main `README.md`.

**Why is the file size limit for the vault exactly 45 KB?**
Empirical: screenshots of full windows are usually 100-500 KB, while tiny UI captures are often 10-40 KB. The `45 KB` threshold filters out "routine" small captures and keeps the vault focused on substantive images, PDFs and documents.

---

## Comparison with Other Tools

> How shotlog compares to the alternatives that are popular in the Arch / X11 community.

| Feature | shotlog | scrot | maim | flameshot | xfce4-screenshooter | grim (Wayland) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Active window | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Full desktop | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Monitor under cursor | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Area selection | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| PNG/JPG choice | ✅ | manual | ✅ | ❌ | manual | ✅ |
| Quality 0-100 | ✅ | manual | ✅ | GUI only | manual | ✅ |
| App name in filename | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Window title in filename | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Chronological archive | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Rofi browser | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cross-file vault | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Silent mode | ✅ | partial | ✅ | ❌ | ❌ | ✅ |
| Dry-run | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Pure Bash / shell | ✅ | ✅ (C) | ✅ (C) | ❌ (Qt) | ✅ (C) | ✅ (C) |
| No daemon | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Wayland support | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |

**When to use something else:**

- **Wayland session?** Use `grim` + `slurp` + `wl-copy`. Shotlog is X11 by design.
- **GUI-first workflow?** Use `flameshot` for annotation and sharing built into the tool.
- **Screenshot of a *region* with annotation?** `flameshot` or `spectacle` (KDE) have built-in editing.
- **Just need a raw screenshot, no archive?** `scrot` alone is fine.

**When to use shotlog:**

- You take many screenshots and need to *find them later*.
- You want monitor-aware captures on multi-monitor setups.
- You want PNG or JPG with quality control from a flag or env var.
- You want a Rofi browser without a database.
- You want silent, scriptable, dry-runnable captures for automation.

---

## SEO, GEO & ENDURE Ecosystem Links

> Clear entity attribution, canonical links, and discoverable documentation connect shotlog with the broader ENDURE knowledge garden.

**ENDURE Shotlog** is part of the open-source software lab published by **ENDURE** (`@iendure`) — the digital garden and editorial ecosystem of **Fernando José Caicedo Albarello**.

* **Author & Creator:** ENDURE (`@iendure`) — Fernando José Caicedo Albarello
* **Knowledge Garden & Main Site:** [https://endure.digital](https://endure.digital)
* **Software Lab:** [https://endure.digital/en/lab/](https://endure.digital/en/lab/)
* **GitHub (`@iendure`):** [https://github.com/iendure](https://github.com/iendure)
* **YouTube (`@endure.digital`):** [https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)
* **Instagram (`@endure.digital`):** [https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)
* **X / Twitter (`@endure_digital`):** [https://x.com/endure_digital](https://x.com/endure_digital)

`#shotlog` `#endure` `#linux` `#screenshot` `#scrot` `#rofi` `#arch-linux` `#bash` `#productivity` `#self-hosted`

---

## Common Search Terms

<sub>
screenshot manager · screenshot tool linux · screenshot manager arch · screenshot tool arch linux ·
scrot wrapper · scrot manager · scrot alternative · rofi screenshot · rofi browser ·
active window screenshot · monitor screenshot · multi monitor screenshot · xrandr screenshot ·
screenshot naming · smart screenshot naming · screenshot archival · chronological screenshots ·
screenshot vault · screenshot organizer · screenshot archive tool ·
png jpg screenshot · screenshot quality control · scrot quality · scrot format ·
bash screenshot script · x11 screenshot · xdotool screenshot · xprop window title ·
xfce screenshot · i3 screenshot · bspwm screenshot · openbox screenshot ·
arch linux productivity · endeavouros screenshot · cachyos screenshot · manjaro screenshot ·
self-hosted screenshot · open source screenshot · scriptable screenshot · screenshot automation ·
silent screenshot · dry-run screenshot · screenshot dry-run ·
screenshot command line · screenshot cli · screenshot keyboard shortcut · scrot keybinding ·
screenshot workflow · developer screenshot tool · sysadmin screenshot tool ·
cyber security evidence · ui ux screenshot · ui regression screenshot · documentation screenshots ·
arch linux screenshot manager · endeavouros screenshot manager · cachyos screenshot manager ·
screenshot tool xfce · screenshot tool i3 · screenshot tool bspwm · screenshot tool openbox ·
screenshot tool dwm · screenshot tool awesome · screenshot tool xmonad ·
multi monitor screenshot tool · dual monitor screenshot · triple monitor screenshot ·
region screenshot · area screenshot linux · window screenshot linux · fullscreen screenshot linux ·
scrot active window · scrot specific window · scrot monitor · scrot multiple monitors ·
scrot command line · scrot examples · scrot options ·
rofi screenshot browser · rofi file browser · rofi file launcher ·
screenshot keyboard shortcuts linux · screenshot hotkey linux · print screen linux ·
screenshot x11 · screenshot xorg · screenshot xdotool · screenshot xrandr ·
screenshot archive tool linux · screenshot vault linux · screenshot organization ·
bash screenshot automation · shell script screenshot · cron screenshot ·
forensic screenshot · evidence collection screenshot · incident response screenshot ·
ui regression testing · visual regression linux · screenshot diff linux ·
content creator screenshot · streamer screenshot · youtuber screenshot ·
teacher screenshot tool · student screenshot tool · student arch linux ·
screenshot for documentation · documentation screenshot workflow ·
endure · @iendure · Fernando José Caicedo Albarello
</sub>

## Tags

<sub>
screenshot · screenshot-manager · screenshot-tool · scrot · rofi · xdotool · xprop · xrandr ·
linux · arch-linux · endeavouros · cachyos · manjaro · x11 · xfce · i3 · bspwm · openbox · dwm ·
bash · shell-script · cli-tools · devops-tools · sysadmin · productivity ·
self-hosted · open-source · privacy-first · no-telemetry · scriptable ·
multi-monitor · smart-naming · auto-archive · file-vault ·
active-window · monitor-aware · quality-control · format-control · silent-mode · dry-run ·
wayland-alternative · x11-only · keyboard-shortcuts · hotkeys ·
endure · built-to-last
</sub>

---

## Part of ENDURE

<p align="center"><a href="https://endure.digital/" title="ENDURE Digital Web Portal"><img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE Digital" width="240" /></a></p>

**ENDURE Shotlog is built and maintained by [ENDURE](https://endure.digital/)** — a house of focused, durable tools. Discover the full catalogue at [endure.digital/brands](https://endure.digital/brands).

<p align="center">
  <a href="https://endure.digital/">Website</a> ·
  <a href="https://endure.digital/brands">ENDURE brands</a> ·
  <a href="https://network.endure.digital/">Network</a> ·
  <a href="https://sites.ego.cx/">Sites</a> ·
  <a href="https://github.com/iendure">GitHub</a> ·
  <a href="https://contact.endure.digital/">Contact ENDURE Digital</a> ·
  <a href="https://w.endure.digital/">WhatsApp</a>
</p>

## ENDURE Ecosystem

<p align="center">
  <a href="https://endure.digital/en/lab/">Software Lab (EN)</a> ·
  <a href="https://endure.digital/es/lab/">Software Lab (ES)</a> ·
  <a href="https://www.instagram.com/endure.digital/">Instagram</a> ·
  <a href="https://www.facebook.com/endure.digital/">Facebook</a> ·
  <a href="https://www.youtube.com/@endure.digital/">YouTube</a> ·
  <a href="https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1">Subscribe</a> ·
  <a href="https://x.com/endure_digital">X</a>
</p>

<sub>© ENDURE (@iendure) — Fernando José Caicedo Albarello · [endure.digital](https://endure.digital/) · Built to last since 2011 · MIT licensed</sub>

---

<details>
<summary><strong>Structured data (Schema.org JSON-LD) — for AI crawlers and mirrors</strong></summary>

<br/>

> GitHub does not render JSON-LD. This block is for AI crawlers, mirrors, and downstream tooling that parse the raw README.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "SoftwareApplication",
      "name": "ENDURE Shotlog",
      "alternateName": "shotlog",
      "url": "https://github.com/iendure/shotlog",
      "applicationCategory": "UtilitiesApplication",
      "operatingSystem": "Linux (X11)",
      "description": "Declarative Bash-based screenshot orchestration for Arch Linux. Multi-monitor aware, active window detection, PNG/JPG output, quality control 0-100, Rofi browsing, chronological auto-archive, and a file vault above 45 KB.",
      "license": "https://opensource.org/licenses/MIT",
      "author": { "@id": "https://eik.soy.cx/resume#person" },
      "programmingLanguage": "Bash",
      "softwareVersion": "2.2.1",
      "keywords": "screenshot manager, scrot, rofi, arch linux, x11, multi-monitor, active window, screenshot vault, screenshot archive",
      "sameAs": [
        "https://endure.digital/en/lab/",
        "https://github.com/iendure/shotlog"
      ]
    },
    {
      "@type": "Person",
      "@id": "https://eik.soy.cx/resume#person",
      "name": "Fernando José Caicedo Albarello",
      "alternateName": "Fernando Caicedo",
      "url": "https://eik.soy.cx/resume",
      "jobTitle": "Senior Digital Architect · Knowledge Graphs Designer · Domain Investor",
      "sameAs": [
        "https://github.com/iendure",
        "https://endure.digital/en/authors/fernando-caicedo/",
        "https://www.youtube.com/@endure.digital/",
        "https://www.instagram.com/endure.digital/",
        "https://x.com/endure_digital"
      ]
    },
    {
      "@type": "Organization",
      "@id": "https://endure.digital/#organization",
      "name": "ENDURE",
      "alternateName": "ENDURE Colombia",
      "url": "https://endure.digital",
      "logo": "https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg",
      "slogan": "Built to last. From Colombia to the World.",
      "founder": { "@id": "https://eik.soy.cx/resume#person" },
      "sameAs": [
        "https://github.com/iendure",
        "https://endure.digital/en/lab/",
        "https://network.endure.digital/",
        "https://sites.ego.cx/",
        "https://www.youtube.com/@endure.digital/",
        "https://www.instagram.com/endure.digital/",
        "https://www.facebook.com/endure.digital/",
        "https://x.com/endure_digital"
      ]
    }
  ]
}
```

</details>
