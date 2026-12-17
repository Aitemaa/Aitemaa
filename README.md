<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-dark.svg" alt="Ignatius Karel (@Aitemaa) — Full-stack AI &amp; CRM engineer by day, anti-Electron Rustacian by night" width="100%">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/location-Jakarta%2C%20ID-262626?style=flat-square&labelColor=0a0a0a" alt="Location: Jakarta, Indonesia">
  <img src="https://img.shields.io/badge/day%20job-Cekat.AI-262626?style=flat-square&labelColor=0a0a0a" alt="Day job: Cekat.AI">
  <img src="https://img.shields.io/badge/night%20shift-Pure%20Rust-e8262d?style=flat-square&labelColor=0a0a0a" alt="Night shift: Pure Rust">
  <a href="https://id.linkedin.com/in/ignatius-karel-343940246"><img src="https://img.shields.io/badge/LinkedIn-Ignatius%20Karel-262626?style=flat-square&labelColor=0a0a0a" alt="LinkedIn: Ignatius Karel"></a>
  <a href="mailto:ignatiuskarel@gmail.com"><img src="https://img.shields.io/badge/email-say%20hi-262626?style=flat-square&labelColor=0a0a0a" alt="Email Ignatius Karel"></a>
</p>

<p align="center">
  <a href="#the-naming-quest">The K·A·R·E·L·I Quest</a> ·
  <a href="#the-bloat-o-meter">Bloat-O-Meter</a> ·
  <a href="#career-patch-notes">Patch Notes</a> ·
  <a href="#inspect-proc">Inspect /proc</a> ·
  <a href="#feeding-the-snake">Commit Snake</a>
</p>

---

**Welcome.** I'm **Ignatius Karel** — full-stack software engineer in Jakarta building production AI &amp; CRM systems at **Cekat.AI** by day, and waging a polite, single-binary war against 400 MB Electron apps by night.

If a sticky-note app tries to boot a bundled Chromium browser just to hold my grocery list, I take it personally and rewrite it in pure Rust.

---

## The Naming Quest

I accidentally started a side quest: replace every bloated everyday desktop utility with a zero-bloat, sub-2 MB native Rust app for **Windows** and **Linux (Wayland / Niri)** — named after a mythological figure so the initials quietly spell out my entire name (**K·A·R·E·L · I·G·N·A·T·I·U·S**).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/kareli-quest-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/kareli-quest-light.svg">
    <img src="assets/kareli-quest-dark.svg" alt="The Naming Quest: Klio, Argus, Rhea, Enki, Lyra, Iris and 7 locked letters of Karel Ignatius" width="100%">
  </picture>
</p>

| Letter | App | What it replaces | Footprint | The honest reason I built it |
| :---: | :--- | :--- | :---: | :--- |
| **K** | [**Klio Pad**](https://github.com/Aitemaa/Klio) (`klio`) | Notepad &amp; sticky notes | `~517 KB` · `21 ms` | A text box has no business eating 200 MB of RAM. |
| **A** | [**Argus Snap**](https://github.com/Aitemaa/Argus) (`argus`) | Screenshot, annotate &amp; OCR | `~1.2 MB` · instant | Wanted fast snaps, pixelate redaction &amp; offline OCR with zero menus. |
| **R** | [**Rhea Reel**](https://github.com/Aitemaa/Rhea) (`rhea`) | Game clip &amp; instant replay | `1.29 MiB` · `5.14 ms` | Works on NVIDIA, AMD &amp; Intel Arc — no bloatware account login required. |
| **E** | **Enki Darkroom** *(in the darkroom)* | Non-destructive photo editor | `cooking...` | Waiting for the safelight to turn off before shipping. |
| **L** | [**Lyra Audio**](https://github.com/Aitemaa/Lyra) (`lyra`) | Soundboard &amp; voice changer | `free · FOSS` | Paying a subscription just to play a sad trombone on Discord is a crime. |
| **I** | [**Iris Loupe**](https://github.com/Aitemaa/Iris) (`iris`) | Image viewer &amp; quick editor | `647 KB` · instant | Open an image, flip to the next one — before Windows Photos even wakes up. |

<sub>All K·A·R·E·L·I apps share one warm-neutral design system, auto light/dark OS theming, hairline chrome, a single <code>#E8262D</code> accent, and <strong>0% idle CPU</strong>.</sub>

---

## The Bloat-O-Meter

Not vibes — actual measured binary sizes from CI and my **CachyOS + Niri** daily driver:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bloat-meter-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/bloat-meter-light.svg">
    <img src="assets/bloat-meter-dark.svg" alt="Bloat-O-Meter comparing Electron apps against K·A·R·E·L·I pure-Rust binaries" width="100%">
  </picture>
</p>

---

## Career Patch Notes

```diff
# CHANGELOG.md — ignatius_karel

+ v3.0 (After Hours)  Started the K·A·R·E·L·I pure-Rust desktop suite.
                      Removed Chromium from 5 desktop tools. Sleep schedule deprecated.

+ v2.1 (2024 – now)   Joined Cekat.AI as a Full-Stack Engineer.
                      Building AI conversation pipelines, custom CRMs, Jira-style
                      ticketing boards, and visual ReactFlow chat-flow builders.

+ v2.0 (2024)         Completed Hacktiv8 Full Stack JavaScript Immersive.
                      Replaced airline GDS cryptics with TypeScript & PostgreSQL.

! v1.0 (2019 – 2024)  Airline Ticketing Team Lead (Traveloka project @ ATI Business Group).
                      Debugged stranded flights, Sabre/Galileo/Amadeus terminals, and
                      angry passengers under pressure — honestly great prep for prod incidents.
```

---

## Inspect `/proc`

Click any row to poke around:

<details>
<summary><code>$ cat /proc/karel/opinions</code> — <strong>Daily setup &amp; unapologetic hot takes</strong></summary>
<br>

- **Daily Driver:** CachyOS + Niri (Wayland), plus Windows 11 so my Win32/Direct2D code stays honest.
- **Hot Take #1:** If a utility needs a background updater daemon, an account login, and 350 MB of disk space to take a screenshot, it is malware wearing a nice UI.
- **Hot Take #2:** `ldd` output on a Linux desktop tool should look lonely (`libc`, `libm`, `libgcc_s` — done).
- **Hot Take #3:** Good software feels invisible — click, done, `0%` CPU, `0` lingering processes.
- **Best Engineering Motivation:** Spite (for subscription soundboards) and curiosity (for raw Win32 &amp; Wayland protocols).

</details>

<details>
<summary><code>$ diff airline_gds.txt linux_terminal.txt</code> — <strong>Why switching from aviation to coding felt weirdly familiar</strong></summary>
<br>

| Airline Ticketing (Sabre / Amadeus) | Software Engineering (Linux / Rust) |
| :--- | :--- |
| Cryptic 4-letter commands in a dark monochrome terminal | Cryptic 4-letter commands in a dark monochrome terminal |
| One wrong flag ruins someone's weekend | One wrong flag ruins everyone's weekend |
| Everything runs on legacy protocols from the 1980s | Everything runs on legacy protocols from the 1980s |
| People only call you when something is on fire | People only ping you when something is on fire |

*Honestly, the transition was seamless.*

</details>

<details>
<summary><code>$ cat /etc/stack.toml</code> — <strong>Day job vs. night shift toolbox</strong></summary>
<br>

```toml
[day_job]
role      = "Full-Stack Engineer @ Cekat.AI"
languages = ["TypeScript", "JavaScript", "Go", "Python"]
frontend  = ["Next.js", "React", "Tailwind CSS", "ReactFlow", "GSAP", "Lenis"]
backend   = ["Node.js", "Express", "Socket.io", "PostgreSQL", "MongoDB"]
ai        = ["RAG pipelines", "Tool calling", "Reranking", "LLM workflows"]

[night_shift]
role      = "Maintainer of the K·A·R·E·L·I Suite"
languages = ["Rust (Edition 2024)"]
linux     = ["wayrs-client", "Wayland", "PipeWire", "CachyOS", "Niri"]
windows   = ["Raw Win32", "Direct2D", "DXGI", "WASAPI", "Media Foundation"]
forbidden = ["Electron", "WebView2", "telemetry", "subscription paywalls"]
```

</details>

---

## Feeding the Snake

A tiny `#E8262D` snake automatically eats my GitHub contribution graph every night — zero idle CPU on my machine, all on GitHub's servers:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Aitemaa/Aitemaa/output/snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Aitemaa/Aitemaa/output/snake-light.svg">
    <img src="https://raw.githubusercontent.com/Aitemaa/Aitemaa/output/snake-dark.svg" alt="K·A·R·E·L·I themed contribution snake eating Aitemaa's GitHub commits" width="100%">
  </picture>
</p>

---

<p align="center">
  <sub>If you like tiny, instant native tools — or just want to watch me try to find mythical names for <code>G · N · A · T · I · U · S</code> — drop a star or <a href="mailto:ignatiuskarel@gmail.com">say hi</a>.</sub>
</p>
