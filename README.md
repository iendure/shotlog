<div align="center">

<a href="https://endure.digital">
  <img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE — Built to last" title="ENDURE — Built to last" width="420" />
</a>

# ENDURE Shotlog (`shotlog`) v2.2.0

### *Screenshot orchestration for Arch Linux.*

**A Declarative, Flag-Driven Screenshot Manager — Multi-Monitor Aware, Active Window Detection, Format & Quality Control (PNG/JPG, 0–100), Rofi Browsing, Chronological Auto-Archive, and a File Vault for Anything Above 45 KB.**

[![Author](https://img.shields.io/badge/Author-ENDURE%20(%40iendure)-00e0af?style=for-the-badge)](https://github.com/iendure)
[![Website](https://img.shields.io/badge/Garden-endure.digital-111317?style=for-the-badge)](https://endure.digital)
[![Lab](https://img.shields.io/badge/Lab-endure.digital%2Fen%2Flab-161b22?style=for-the-badge)](https://endure.digital/en/lab/)
[![License](https://img.shields.io/badge/License-MIT-1e293b?style=for-the-badge)](LICENSE)

[![GitHub](https://img.shields.io/badge/GitHub-%40iendure-111827?style=for-the-badge&logo=github)](https://github.com/iendure)
[![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-FF0000?style=for-the-badge&logo=youtube)](https://www.youtube.com/@endure.digital/)
[![Instagram](https://img.shields.io/badge/Instagram-%40endure.digital-E4405F?style=for-the-badge&logo=instagram)](https://www.instagram.com/endure.digital/)
[![X](https://img.shields.io/badge/X-%40endure__digital-000000?style=for-the-badge&logo=x)](https://x.com/endure_digital)

`#screenshot` `#linux` `#arch-linux` `#bash` `#xfce` `#scrot` `#rofi` `#productivity` `#sysadmin` `#endure` `#shotlog`

</div>

<p align="center">
  <a href="https://endure.digital" title="ENDURE Shotlog — Screenshot orchestration for Arch Linux">
    <img src="https://raw.githubusercontent.com/iendure/shotlog/refs/heads/main/og-image.jpg" alt="ENDURE Shotlog — Screenshot orchestration for Arch Linux" width="100%" />
  </a>
</p>

---

## Executive Summary & Quick Commands

> Shotlog turns screenshot chaos into a chronological, searchable, chronologically-dated archive — with format, quality, monitor and naming control on every capture.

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
sudo pacman -Syu --needed scrot xdotool xprop xrandr rofi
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

---

## Table of Contents

> Navigation map across shotlog's architecture, configuration surface, feature deep dives, troubleshooting, and ENDURE ecosystem links.

<details>
<summary><strong>Expand Full Documentation Index (15+ Sections)</strong></summary>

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
* [Real-World Scenarios](#scenarios)
* [Troubleshooting & Diagnostics](#troubleshooting)
* [Frequently Asked Questions (FAQ)](#faq)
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

- **One tool, one job.** Shotlog captures screenshots. Archiving, browsing, and vaulting are *adjacent* operations (subcommands `k`, `e`, `v`), not coupled to capture.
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

**Dry-run archive:**

~~~bash
$ SHOTLOG_DRY_RUN=true shotlog k
i Organizing loose files in /a/media/pic/shotlog/ ...
i [dry-run] mv '/a/media/pic/shotlog/2026-12-07_19.43.png' '/a/media/pic/shotlog/2026/12/2026-12-07/'
✓ Archive complete.
~~~

Nothing actually moved.

---

## Real-World Scenarios

> Concrete uses where shotlog saves time and prevents mistakes.

### 1. Power developer documentation

You write a technical book. Every chapter has screenshots. `shotlog w` names each capture after the active editor window and the file you're editing. When you assemble the book, `ls` gives you exactly the filenames you need.

### 2. Cyber-security evidence collection

You need to capture evidence during a live incident. `shotlog -f jpg -q 100 w` produces high-quality JPEGs with the suspicious app name and window title embedded. The chronological archive keeps each day's evidence isolated under its own folder.

### 3. UI/UX comparison over time

You're tracking a UI change across releases. `shotlog m` (monitor under cursor) captures only the UI, not the surrounding desktop. `shotlog e` opens a Rofi browser sorted by newest first, so you can compare side-by-side.

### 4. Cross-domain research

You read articles, save web page screenshots, note key quotes. `shotlog v` gives you a single fuzzy-searchable vault of *all* the files you care about — screenshots, PDFs, HTML exports — above 45 KB.

### 5. Scripted automation

You want screenshots every N minutes during a screen recording. `SHOTLOG_SILENT=true shotlog --silent -f jpg -q 80 d` inside a `cron` entry gives you clean JPEGs with zero output to pollute your logs.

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
| Empty output file | Race condition on slow disk | Increase `SCROT_QUALITY_ARGS` dry-run first to confirm the command |
| Rofi shows nothing in `e` | Empty directory (first run) | Take at least one screenshot first |
| Notifications never appear | `notify-send` missing, or `--silent` active | Install `libnotify`; remove `--silent` |
| Wayland session | `scrot`/`xdotool` require X11 | Use `grim` + `slurp`; shotlog is X11-only |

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
endure · @iendure · Fernando José Caicedo Albarello
</sub>

## Tags

<sub>
screenshot · screenshot-manager · screenshot-tool · scrot · rofi · xdotool · xprop · xrandr ·
linux · arch-linux · endeavouros · cachyos · manjaro · x11 · xfce · i3 · bspwm · openbox ·
bash · shell-script · cli-tools · devops-tools · sysadmin · productivity ·
self-hosted · open-source · privacy-first · no-telemetry · scriptable ·
multi-monitor · smart-naming · auto-archive · file-vault ·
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
      "softwareVersion": "2.2.0",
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
