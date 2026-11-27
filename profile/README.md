# ☩ THE NECROMETER ☩

<p align="center">
  <em>Proof of life against AI rot — measuring whether a GitHub account or repository is actively maintained.</em>
</p>

<p align="center">
  <a href="https://necrometer.dev/?u=necrometer-dev">
    <img src="necrometer.svg" alt="Necrometer — necrometer-dev" width="495">
  </a>
</p>

<p align="center">
  <a href="https://necrometer.dev"><img src="https://img.shields.io/badge/web-necrometer.dev-7dffa8?style=flat-square&logo=googlechrome&logoColor=0a0812" alt="Website"></a>
  <a href="https://github.com/necrometer-dev/necrometer/releases/latest"><img src="https://img.shields.io/github/v/release/necrometer-dev/necrometer?style=flat-square&color=b78cff&label=release" alt="Release"></a>
  <a href="https://github.com/necrometer-dev/necrometer-action"><img src="https://img.shields.io/badge/action-necrometer--action@v1-e8b34b?style=flat-square&logo=githubactions&logoColor=0a0812" alt="Action"></a>
  <a href="https://github.com/necrometer-dev/necrometer/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-MIT-8a80a8?style=flat-square" alt="License"></a>
</p>

---

### The Necrosis Spectrum

Every GitHub account accumulates corpses: abandoned side-projects, forgotten forks, and code left to freeze in the dark. The Necrometer weighs push recency, archived status, stillborn repos, and stranded stars from vital to fully necrotic (accounts with `0` non-fork repos read *Ghost — nothing to bury*, and `< 3` repos read *Insufficient Corpses*):

| Index | Status | Diagnosis |
|:---:|:---|:---|
| **0% – 14%** | 🟢 **Vital** | *The Maintainer* (users) / *Healthy Churn* (orgs) — active pushes, corpses cleanly buried. |
| **15% – 34%** | 🟡 **Healthy Churn** | Active baseline with a few older projects cooling off. |
| **35% – 59%** | 🟠 **Serial Starter** | Starts things often; long-term follow-through is mixed. |
| **60% – 79%** | 🔴 **Graveyard Keeper** | Abandoned repos outnumber active ones; stars stranded. |
| **80% – 100%** | 💀 **Repo Necromancer** | No pulse detected; nearly every repo is cold or dead. |

---

### Organization Repositories

| Repository | Purpose |
|:---|:---|
| [**`necrometer`**](https://github.com/necrometer-dev/necrometer) | **The Core Engine.** High-performance Rust CLI, SVG gauge card renderer with embedded Creepster typography, and WebAssembly compilation target. |
| [**`necrometer.dev`**](https://github.com/necrometer-dev/necrometer-dev.github.io) | **The Web Instrument.** Static CRT audit site on GitHub Pages with Proof-of-Life verdicts, `owner/repo` bot-filtered human commit checks, a tamper-proof live website badge, 1-click 𝕏 sharing, and PNG/SVG export. |
| [**`necrometer-action`**](https://github.com/necrometer-dev/necrometer-action) | **The GitHub Action.** Automated composite action that summons the pinned release binary, verifies SHA-256 checksums, and carves an updated SVG into your repo daily. |

---

### The Ritual — Bind the Necrometer to Your Profile

#### 1. Inscribe the Daily Action
Create `.github/workflows/necrometer.yml` in a profile repository (`<username>/<username>` or `<org>/.github`) rather than individual product repos so daily badge updates do not bump product `pushed_at` timestamps:

```yaml
name: necrometer
on:
  schedule: [{cron: "17 6 * * *"}]   # daily
  workflow_dispatch:                  # manual "run now"
permissions: { contents: write }
jobs:
  necrometer:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: necrometer-dev/necrometer-action@v1
        with:
          token: ${{ secrets.NECRO_TOKEN || secrets.GITHUB_TOKEN }}
```

#### 2. Speak Its Name in your `README.md`
Add the badge just beneath your profile or repository title:

```markdown
[![Necrometer](necrometer.svg)](https://necrometer.dev/?u=YOUR_USERNAME)
```

Run the workflow once from your **Actions** tab. The Necrometer will carve `necrometer.svg` and keep it refreshed daily.

---

<p align="center">
  <sub>Conjured with 🖤 by <a href="https://necrometer.dev">necrometer.dev</a> — no servers were harmed. They were already dead.</sub>
</p>
