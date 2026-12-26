<div align="center">

# 🏆 Best Agent Skills

**Daily-updated Top 100 Agent Skills rankings — installs, growth, and social buzz aggregated from skills.sh, ClawHub, Tencent SkillHub, GitHub, X and more. Open data (CSV).**

[![Data updated](https://img.shields.io/badge/data%20updated-2026--12--26-brightgreen)](data/latest)
[![Refresh](https://img.shields.io/badge/refresh-daily-blue)](#rankings)
[![Rankings](https://img.shields.io/badge/rankings-9-orange)](#rankings)
[![Skills tracked](https://img.shields.io/badge/skills%20tracked-10%2C000%2B-blueviolet)](data/latest)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE)
[![Stars](https://img.shields.io/github/stars/LinklyAI/best-skills?color=yellow)](https://github.com/LinklyAI/best-skills)
[![Follow @BlueeonY on X](https://img.shields.io/badge/X-%40BlueeonY-000000?logo=x&logoColor=white)](https://x.com/BlueeonY)

[English](README.md) | [简体中文](docs/README.zh-CN.md) | [日本語](docs/README.ja.md) | [한국어](docs/README.ko.md) | [Español](docs/README.es.md) | [Deutsch](docs/README.de.md) | [Русский](docs/README.ru.md)

Rankings shift daily — ⭐ **Star** for updates, or follow [**@BlueeonY**](https://x.com/BlueeonY) on X for the daily movers.

</div>

<p align="center">
  <a href="https://linkly.ai/skills">
    <img src="docs/assets/best-skills-rankings.webp" alt="Best Agent Skills Rankings web preview">
  </a>
  <br>
  <a href="https://linkly.ai/skills">Explore the live, interactive rankings →</a>
</p>

Built by the team behind [Linkly AI](https://linkly.ai), a free desktop app that lets Claude Code, Codex and other AI agents search and read the files on your computer.

## Why this exists

Every skills registry only sees its own ecosystem. skills.sh counts Claude/Vercel CLI installs, ClawHub counts OpenClaw downloads, Tencent SkillHub counts installs from China — and none of them see social buzz. **Best Skills merges all of these views into one cross-ecosystem picture**: for each skill you can see global installs, China installs, and social mentions side by side. No other ranking does this.

- **9 rankings**, refreshed daily
- **Raw numbers preserved** — every CSV keeps per-platform original counts so anyone can verify or re-rank
- **Never adds apples to oranges** — cross-platform numbers are shown side by side, ranked by within-platform percentile composite (see [methodology](docs/methodology.md))
- **Judged by [jev](https://openrouter.ai/typesafe/jev-1.13), not keyword counts** — TypeSafe's decision model checks whether each social post is really about the skill, whether a listing is a real, maintained skill, and which category it belongs to; placeholders, deprecated and harmful listings are left out of the rankings, and every probability is published (see [methodology](docs/methodology.md#judgements-jev))

## How to use the rankings

**Reading it yourself.** Each list answers one question (see [What each list means](#what-each-list-means)); `best-100` is the place to start. The tables below show each list's Top 10, the CSVs hold the full Top 100, and [linkly.ai/skills](https://linkly.ai/skills) renders them for browsing. `Cov` tells you how many registries a score rests on (A = all three, C = one), and every CSV keeps the per-platform counts next to the score, so any number can be checked against its source.

**Giving it to an AI agent.** Paste one line into Claude Code, Codex, Cursor, OpenClaw or any agent that can fetch a URL:

```text
Read https://linkly.ai/skills/llms.txt
```

[llms.txt](llms.txt) tells the agent where the CSVs are, what every column means, how to go from a question to the right file, and the rules for using the numbers. To make the rankings part of an agent's standing knowledge instead, install this repository as a skill:

```bash
npx skills add https://github.com/LinklyAI/best-skills --skill best-skills
```

## Before and after you install

- **Looking for a design skill?** We also keep [Awesome AI Design Skills](https://github.com/LinklyAI/awesome-ai-design-skills), a shortlist with [live demos](https://ai-design-skills.linklyai.page/), so you can see what a skill makes before you install it.
- **Want to show someone what your agent made?** Tell it to "publish this to Pages" and [Linkly Pages](https://pages.linkly.ai/?utm_source=github&utm_medium=readme&utm_campaign=best-skills) gives you a link anyone can open. The demo site above is published with it.

## Rankings

<!-- RANKINGS:START -->

> Last updated: **2026-12-26** (UTC) · Top 10 preview per list — full Top 100 in the CSVs.

<details open>
<summary><b>🏆 Best 100 (Worth-Installing Score)</b></summary>

| # | Skill | Vendor | WIS | Cov |
| --- | --- | --- | --- | --- |
| 1 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | [vercel-labs](https://www.skills.sh/vercel-labs) | 82.2 | C |
| 2 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | [vercel-labs](https://www.skills.sh/vercel-labs) | 80.8 | C |
| 3 | [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) | [anthropics](https://www.skills.sh/anthropics) | 77.5 | C |
| 4 | [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines) | [vercel-labs](https://www.skills.sh/vercel-labs) | 71.5 | C |
| 5 | [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) +1 | [mattpocock](https://www.skills.sh/mattpocock) | 70.9 | C |
| 6 | [remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices) +6 | [remotion-dev](https://www.skills.sh/remotion-dev) | 70.1 | C |
| 7 | [microsoft-foundry](https://www.skills.sh/microsoft/azure-skills/microsoft-foundry) +26 | [microsoft](https://www.skills.sh/microsoft) | 69.6 | C |
| 8 | [vercel-react-best-practices](https://www.skills.sh/vercel-labs/agent-skills/vercel-react-best-practices) | [vercel-labs](https://www.skills.sh/vercel-labs) | 67.8 | C |
| 9 | [remotion-interactivity](https://www.skills.sh/remotion-dev/skills/remotion-interactivity) +6 | [remotion-dev](https://www.skills.sh/remotion-dev) | 63.4 | C |
| 10 | [supabase-postgres-best-practices](https://www.skills.sh/supabase/agent-skills/supabase-postgres-best-practices) | [supabase](https://www.skills.sh/supabase) | 61.8 | C |

➡️ Full list: [best-100.csv](data/2026-12-26/rankings/best-100.csv)

</details>

<details>
<summary><b>📈 Top Installs (all ecosystems)</b></summary>

| # | Skill | skills.sh | ClawHub | SkillHub CN |
| --- | --- | --- | --- | --- |
| 1 | tencent-docs | — | — | 3,339,084 |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | 4,921,883 | — | — |
| 3 | cic | — | — | 3,173,567 |
| 4 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | 2,258,515 | — | — |
| 5 | parenting-expert | — | — | 2,758,831 |
| 6 | lingyi-wx-video-decomposer-plus | — | — | 2,595,711 |
| 7 | [self-improving-agent](https://clawhub.ai/pskoett/skills/self-improving-agent) | — | 501,111 | 2,038,790 |
| 8 | [hyperframes-cli](https://www.skills.sh/heygen-com/hyperframes/hyperframes-cli) +5 | 2,045,851 | — | — |
| 9 | ima-skills | — | — | 2,439,956 |
| 10 | beatra | — | — | 2,428,580 |

➡️ Full list: [top-installs.csv](data/2026-12-26/rankings/top-installs.csv)

</details>

<details>
<summary><b>🚀 Trending (7 days)</b></summary>

| # | Skill | Installs | Weekly Δ% |
| --- | --- | --- | --- |
| 1 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | 4,921,883 | -9.8 |
| 2 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | 2,258,515 | 3.1 |
| 3 | [hyperframes-cli](https://www.skills.sh/heygen-com/hyperframes/hyperframes-cli) +5 | 2,045,851 | -11.3 |
| 4 | [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) +1 | 1,767,796 | -10.1 |
| 5 | [grill-with-docs](https://www.skills.sh/mattpocock/skills/grill-with-docs) +5 | 1,495,870 | -4.6 |
| 6 | [improve-codebase-architecture](https://www.skills.sh/mattpocock/skills/improve-codebase-architecture) +11 | 1,417,304 | -9.6 |
| 7 | [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) | 1,298,074 | -7.2 |
| 8 | [triage](https://www.skills.sh/mattpocock/skills/triage) +6 | 1,207,094 | -6.1 |
| 9 | [remotion-best-practices](https://www.skills.sh/remotion-dev/skills/remotion-best-practices) +6 | 1,166,673 | -8.3 |
| 10 | [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines) | 1,021,945 | -6.2 |

➡️ Full list: [trending-7d.csv](data/2026-12-26/rankings/trending-7d.csv)

</details>

<details>
<summary><b>💬 Social Buzz (X · HN · Bluesky · GitHub, 7 days)</b></summary>

| # | Skill | X | HN | Bluesky | GitHub |
| --- | --- | --- | --- | --- | --- |
| 1 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | 72+ | 1 | 2 | 321 |
| 2 | [code-review](https://www.skills.sh/mattpocock/skills/code-review) | 46+ | 29 | 168 | 255 |
| 3 | [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) | 65+ | 3 | 3 | 42 |
| 4 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | 32 | 2 | 4 | 45 |
| 5 | [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) | 68+ | 0 | 10 | 101 |
| 6 | [browser-use](https://www.skills.sh/browser-use/browser-use/browser-use) | — | 1 | 16 | 12 |
| 7 | desktop-control | — | 1 | 4 | 6 |
| 8 | [diagnosing-bugs](https://www.skills.sh/mattpocock/skills/diagnosing-bugs) | 16 | 0 | 1 | 4 |
| 9 | self-improving | 0 | 3 | 169 | 6 |
| 10 | [web-design-guidelines](https://www.skills.sh/vercel-labs/agent-skills/web-design-guidelines) | 30 | 0 | 0 | 14 |

➡️ Full list: [social-buzz.csv](data/2026-12-26/rankings/social-buzz.csv)

</details>

<details>
<summary><b>🔧 Most Active (popular & frequently updated)</b></summary>

| # | Skill | Updated | Versions |
| --- | --- | --- | --- |
| 1 | ai-insurance-advisor | 2026-12-25 | 406 |
| 2 | insurance-advisor-china | 2026-12-25 | 388 |
| 3 | ai-era-career-planner | 2026-12-25 | 351 |
| 4 | career-planner-china | 2026-12-25 | 342 |
| 5 | xrowgmbh-self-improvement | 2026-12-25 | 273 |
| 6 | shieldcortex | 2026-12-25 | 224 |
| 7 | [chinese-official-writing](https://clawhub.ai/gongyu0918-debug/skills/chinese-official-writing) | 2026-12-25 | 215 |
| 8 | cellcog | 2026-12-25 | 56 |
| 9 | easyeda-api | 2026-12-25 | 38 |
| 10 | neural-memory | 2026-12-22 | 61 |

➡️ Full list: [most-active.csv](data/2026-12-26/rankings/most-active.csv)

</details>

<details>
<summary><b>✅ Official 100 (verified publishers)</b></summary>

| # | Skill | Vendor | Verified by |
| --- | --- | --- | --- |
| 1 | tencent-docs | 腾讯科技（深圳）有限公司 | skillhub |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | [vercel-labs](https://www.skills.sh/vercel-labs) | skills.sh |
| 3 | cic | 成都国信公链科技有限公司 | skillhub |
| 4 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | [vercel-labs](https://www.skills.sh/vercel-labs) | skills.sh |
| 5 | lingyi-wx-video-decomposer-plus | 零一裂变（深圳）科技有限公司 | skillhub |
| 6 | ima-skills | 腾讯科技（深圳）有限公司 | skillhub |
| 7 | beatra | 乐萱同行科技（深圳）有限公司 | skillhub |
| 8 | lingyi-wx-video-script-creator-plus | 零一裂变（深圳）科技有限公司 | skillhub |
| 9 | lingyi-wx-viral-script-generator | 零一裂变（深圳）科技有限公司 | skillhub |
| 10 | [obsidian](https://clawhub.ai/steipete/skills/obsidian) | [steipete](https://clawhub.ai/steipete) | clawhub |

➡️ Full list: [official-100.csv](data/2026-12-26/rankings/official-100.csv)

</details>

<details>
<summary><b>🏢 Official Vendors (grouped by platform)</b></summary>

| # | Platform | Vendor | Skills | Installs/Downloads |
| --- | --- | --- | --- | --- |
| 1 | [skills.sh](https://www.skills.sh) | [microsoft](https://www.skills.sh/microsoft) | 582 | 7,098,914 |
| 2 | [skills.sh](https://www.skills.sh) | [vercel-labs](https://www.skills.sh/vercel-labs) | 252 | 3,192,303 |
| 3 | [skills.sh](https://www.skills.sh) | [github](https://www.skills.sh/github) | 406 | 2,002,122 |
| 4 | [skills.sh](https://www.skills.sh) | [anthropics](https://www.skills.sh/anthropics) | 605 | 1,942,412 |
| 5 | [skills.sh](https://www.skills.sh) | [firebase](https://www.skills.sh/firebase) | 55 | 685,617 |
| 6 | [skills.sh](https://www.skills.sh) | [firecrawl](https://www.skills.sh/firecrawl) | 286 | 482,310 |
| 7 | [skills.sh](https://www.skills.sh) | [nvidia](https://www.skills.sh/nvidia) | 1455 | 453,716 |
| 8 | [skills.sh](https://www.skills.sh) | [remotion-dev](https://www.skills.sh/remotion-dev) | 19 | 305,359 |
| 9 | [skills.sh](https://www.skills.sh) | [flutter](https://www.skills.sh/flutter) | 88 | 286,211 |
| 10 | [skills.sh](https://www.skills.sh) | [expo](https://www.skills.sh/expo) | 18 | 283,306 |

➡️ Full list: [official-vendors.csv](data/2026-12-26/rankings/official-vendors.csv)

</details>

<details>
<summary><b>⭐ Top Repositories</b></summary>

| # | Repository | Stars | Pushed |
| --- | --- | --- | --- |
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | 357,517 | 2026-12-23 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 343,733 | 2026-12-25 |
| 3 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 219,732 | 2026-12-14 |
| 4 | [stablyai/orca](https://github.com/stablyai/orca) | 213,370 | 2026-12-26 |
| 5 | [anthropics/skills](https://github.com/anthropics/skills) | 212,248 | 2026-12-22 |
| 6 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 171,757 | 2026-12-25 |
| 7 | [anthropics/claude-code](https://github.com/anthropics/claude-code) | 160,453 | 2026-12-25 |
| 8 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 133,595 | 2026-12-26 |
| 9 | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 131,624 | 2026-12-25 |
| 10 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 130,921 | 2026-12-26 |

➡️ Full list: [top-repos.csv](data/2026-12-26/rankings/top-repos.csv)

</details>

<details>
<summary><b>🌱 Rising Stars (under 30 days old)</b></summary>

| # | Skill | Age (days) | Popularity |
| --- | --- | --- | --- |
| 1 | tiandao-tianji-business-search | 26 | 0.978 |
| 2 | dev-god | 13 | 0.976 |
| 3 | aigccertspro | 10 | 0.97 |
| 4 | aigcvid01 | 10 | 0.965 |
| 5 | aigc-vcr-05-01 | 10 | 0.963 |
| 6 | aigc-agt-01-01 | 10 | 0.96 |
| 7 | aigc-agt-01-02 | 10 | 0.957 |
| 8 | aigc-agt-01-03 | 10 | 0.953 |
| 9 | aigc-agt-01-04 | 10 | 0.949 |
| 10 | dev-expert-pro | 13 | 0.946 |

➡️ Full list: [rising-stars.csv](data/2026-12-26/rankings/rising-stars.csv)

</details>

<!-- RANKINGS:END -->

### What each list means

| List               | What it ranks                                                                                                                |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `best-100`         | Overall Worth-Installing Score (popularity + momentum + buzz + maintenance + trust)                                          |
| `top-installs`     | Most installed, all ecosystems merged                                                                                        |
| `trending-7d`      | Fastest growing over the last 7 days                                                                                         |
| `social-buzz`      | Most talked about on X, Hacker News, Bluesky, and GitHub (generic-name skills excluded — their mentions can't be attributed) |
| `most-active`      | Most frequently updated among popular skills                                                                                 |
| `official-100`     | Most popular skills from verified publishers (platform-verified orgs and individuals)                                        |
| `official-vendors` | Verified vendors ranked by total installs                                                                                    |
| `top-repos`        | GitHub repositories behind the skills, by stars                                                                              |
| `rising-stars`     | Best newcomers (first seen under 30 days)                                                                                    |

## Data

```text
data/
├── YYYY-MM-DD/
│   ├── raw/                # per-platform original counts, untouched
│   │   ├── skills-sh.csv · clawhub.csv · skillhub.csv · github-repos.csv
│   │   └── buzz.csv · x-posts.csv · judgments.csv · …
│   └── rankings/           # the 9 ranking lists computed from raw/
│       ├── best-100.csv · top-installs.csv · trending-7d.csv
│       └── social-buzz.csv · … · rising-stars.csv
├── latest/                 # always a copy of the most recent day
└── index/
    └── first-seen.csv      # cumulative first-seen dates (powers rising-stars)
```

One folder per day, CSV only. Composite scores are always accompanied by the raw per-platform numbers they were derived from — start from `data/latest/` if you just want today's lists.

See [docs/methodology.md](docs/methodology.md) for data sources, normalization rules, and known limitations.

## Data sources & attribution

Install/download counts are collected from public endpoints of [skills.sh](https://www.skills.sh), [ClawHub](https://clawhub.ai) (per its third-party directory policy; skill pages link back to their canonical ClawHub listing), [Tencent SkillHub](https://skillhub.cn), and the [GitHub API](https://docs.github.com). Social signals come from X, [Hacker News (Algolia)](https://hn.algolia.com), [Bluesky](https://bsky.app), and GitHub search. This project is not endorsed by or affiliated with any of these platforms. Counts reflect each platform's own methodology and are never summed across platforms.

## License

Data and documentation are released under [CC BY 4.0](LICENSE) — free to use, republish, and build on, commercial use included.

### How to attribute

Include this line wherever the data appears:

> Data from [Best Skills](https://github.com/LinklyAI/best-skills) by [@BlueeonY](https://x.com/BlueeonY) — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Keep the link to this repository intact, and keep the per-platform attributions listed above. That is the whole requirement — no separate permission is needed.

Built something with it? [@BlueeonY](https://x.com/BlueeonY) would love to see it — not required by the license, just appreciated.

---

Built by [@BlueeonY](https://x.com/BlueeonY) at [Linkly AI](https://linkly.ai) — an AI-powered local knowledge base with agent skills support.

Found this useful? A ⭐ helps more people find it.
