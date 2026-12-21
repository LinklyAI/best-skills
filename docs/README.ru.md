<div align="center">

# 🏆 Best Agent Skills

**Ежедневно обновляемые рейтинги Top 100 Agent Skills — установки, рост и обсуждаемость, собранные из skills.sh, ClawHub, Tencent SkillHub, GitHub, X и других источников. Открытые данные (CSV).**

[![Данные обновлены](https://img.shields.io/github/last-commit/LinklyAI/best-skills?label=data%20updated&color=brightgreen)](../data/latest)
[![Обновление](https://img.shields.io/badge/refresh-daily-blue)](#рейтинги)
[![Рейтинги](https://img.shields.io/badge/rankings-9-orange)](#рейтинги)
[![Skills в выборке](https://img.shields.io/badge/skills%20tracked-10%2C000%2B-blueviolet)](../data/latest)
[![Лицензия: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](../LICENSE)
[![Stars](https://img.shields.io/github/stars/LinklyAI/best-skills?color=yellow)](https://github.com/LinklyAI/best-skills)
[![Подписаться на @BlueeonY в X](https://img.shields.io/badge/X-%40BlueeonY-000000?logo=x&logoColor=white)](https://x.com/BlueeonY)

[English](../README.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [Русский](README.ru.md)

Рейтинги меняются каждый день — поставьте ⭐ **Star**, чтобы следить за обновлениями, или подпишитесь на [**@BlueeonY**](https://x.com/BlueeonY) в X.

</div>

<p align="center">
  <a href="https://linkly.ai/skills">
    <img src="assets/best-skills-rankings.webp" alt="Best Agent Skills Rankings web preview">
  </a>
  <br>
  <a href="https://linkly.ai/skills">Открыть интерактивные рейтинги →</a>
</p>

Проект команды [Linkly AI](https://linkly.ai) — бесплатного настольного приложения, с которым Claude Code, Codex и другие ИИ-агенты могут искать и читать файлы на вашем компьютере.

## Зачем нужен этот проект

Каждый каталог skills видит только собственную экосистему. skills.sh считает установки через Claude/Vercel CLI, ClawHub — загрузки OpenClaw, Tencent SkillHub — установки в Китае, но ни один из них не отражает обсуждаемость в сообществе. **Best Skills объединяет эти источники в единую межплатформенную картину**: для каждого skill рядом показаны глобальные установки, установки в Китае и упоминания в социальных сетях. Другого рейтинга с таким охватом нет.

- **9 рейтингов**, обновляются ежедневно
- **Исходные значения сохраняются** — каждый CSV содержит оригинальные показатели по платформам, поэтому данные можно проверить или пересчитать
- **Несопоставимые показатели не складываются** — данные разных платформ показаны рядом, а итоговый рейтинг строится по составному перцентильному баллу внутри каждой платформы (см. [методологию](methodology.md))
- **Оценивает [jev](https://openrouter.ai/typesafe/jev-1.13), а не подсчёт ключевых слов** — модель принятия решений TypeSafe проверяет, действительно ли пост в соцсетях посвящён навыку, является ли запись настоящим поддерживаемым навыком и к какой категории он относится; заглушки, устаревшие и вредоносные записи не попадают в рейтинги, а все вероятности публикуются (см. [методологию](methodology.md#judgements-jev))

## Рейтинги

<!-- RANKINGS:START -->

> Последнее обновление: **2026-12-21** (UTC) · Предпросмотр Top 10 для каждого рейтинга — полный Top 100 доступен в CSV.

<details open>
<summary><b>🏆 Лучшие 100 (рейтинг целесообразности установки)</b></summary>

| # | Skill | Издатель | WIS | Охват |
| --- | --- | --- | --- | --- |
| 1 | [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) | [anthropics](https://www.skills.sh/anthropics) | 62.9 | C |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | [vercel-labs](https://www.skills.sh/vercel-labs) | 62.7 | C |
| 3 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | [vercel-labs](https://www.skills.sh/vercel-labs) | 58.9 | C |
| 4 | [github](https://clawhub.ai/steipete/skills/github) | [steipete](https://clawhub.ai/steipete) | 58.5 | B |
| 5 | [weather](https://clawhub.ai/steipete/skills/weather) | [steipete](https://clawhub.ai/steipete) | 57.9 | B |
| 6 | self-improving | 成都智创未来教育管理合伙企业（有限合伙） | 57 | C |
| 7 | planning-with-files | — | 56.8 | C |
| 8 | [gog](https://clawhub.ai/steipete/skills/gog) | [steipete](https://clawhub.ai/steipete) | 56.2 | B |
| 9 | [obsidian](https://clawhub.ai/steipete/skills/obsidian) | [steipete](https://clawhub.ai/steipete) | 55.5 | C |
| 10 | tencent-docs | 腾讯科技（深圳）有限公司 | 55 | C |

➡️ Полный список: [best-100.csv](../data/2026-12-21/rankings/best-100.csv)

</details>

<details>
<summary><b>📈 Лидеры по установкам (все экосистемы)</b></summary>

| # | Skill | skills.sh | ClawHub | SkillHub Китай |
| --- | --- | --- | --- | --- |
| 1 | tencent-docs | — | — | 3,213,110 |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | 4,888,333 | — | — |
| 3 | cic | — | — | 2,908,873 |
| 4 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | 2,167,137 | — | — |
| 5 | parenting-expert | — | — | 2,740,137 |
| 6 | lingyi-wx-video-decomposer-plus | — | — | 2,514,848 |
| 7 | [self-improving-agent](https://clawhub.ai/pskoett/skills/self-improving-agent) | — | 500,101 | 1,992,629 |
| 8 | [design-mobile-apps](https://www.skills.sh/designed-by-ai/skills/design-mobile-apps) | 2,118,095 | — | — |
| 9 | beatra | — | — | 2,325,473 |
| 10 | [hyperframes-cli](https://www.skills.sh/heygen-com/hyperframes/hyperframes-cli) +5 | 1,998,710 | — | — |

➡️ Полный список: [top-installs.csv](../data/2026-12-21/rankings/top-installs.csv)

</details>

<details>
<summary><b>🚀 В тренде (7 дней)</b></summary>

| # | Skill | Установки | Недельный Δ% |
| --- | --- | --- | --- |
| 1 | [vercel-react-best-practices](https://www.skills.sh/vercel-react-kit.surge.sh/vercel-react-best-practices) | 200,419 | — |
| 2 | [react](https://www.skills.sh/vercel-react-kit.surge.sh/react) | 182,803 | — |
| 3 | [nextjs](https://www.skills.sh/vercel-react-kit.surge.sh/nextjs) | 182,800 | — |
| 4 | [react-best-practices](https://www.skills.sh/vercel-react-kit.surge.sh/react-best-practices) | 203,095 | — |
| 5 | [frontend-design](https://www.skills.sh/vercel-react-kit.surge.sh/frontend-design) | 182,260 | — |
| 6 | [web-design-guidelines](https://www.skills.sh/vercel-react-kit.surge.sh/web-design-guidelines) +1 | 182,292 | — |
| 7 | [find-skills](https://www.skills.sh/vercel-react-kit.surge.sh/find-skills) | 181,718 | — |
| 8 | [vercel-composition-patterns](https://www.skills.sh/vercel-react-kit.surge.sh/vercel-composition-patterns) | 181,716 | — |
| 9 | [nextjs-app-router-patterns](https://www.skills.sh/vercel-react-kit.surge.sh/nextjs-app-router-patterns) | 198,552 | — |
| 10 | [vue](https://www.skills.sh/vercel-react-kit.surge.sh/vue) | 181,713 | — |

➡️ Полный список: [trending-7d.csv](../data/2026-12-21/rankings/trending-7d.csv)

</details>

<details>
<summary><b>💬 Обсуждаемость (X · HN · Bluesky · GitHub, 7 дней)</b></summary>

| # | Skill | X | HN | Bluesky | GitHub |
| --- | --- | --- | --- | --- | --- |
| 1 | [frontend-design](https://www.skills.sh/anthropics/skills/frontend-design) | 59+ | 0 | 9 | 90 |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | 12+ | 0 | 4 | 239 |
| 3 | [code-review](https://www.skills.sh/mattpocock/skills/code-review) | — | 35 | 127 | 259 |
| 4 | [grill-with-docs](https://www.skills.sh/mattpocock/skills/grill-with-docs) | 17 | 0 | 2 | 7 |
| 5 | [browser-use](https://clawhub.ai/shawnpana/skills/browser-use) | — | 3 | 11 | 15 |
| 6 | [ai-image-generation](https://www.skills.sh/101-skills/superpowers/ai-image-generation) | 14 | 0 | 39 | 1 |
| 7 | desktop-control | — | 1 | 33 | 7 |
| 8 | [setup-matt-pocock-skills](https://www.skills.sh/mattpocock/skills/setup-matt-pocock-skills) | 16 | 0 | 0 | 21 |
| 9 | [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) | 0 | 2 | 14 | 48 |
| 10 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | 0 | 2 | 6 | 42 |

➡️ Полный список: [social-buzz.csv](../data/2026-12-21/rankings/social-buzz.csv)

</details>

<details>
<summary><b>🔧 Самые активные (популярные и регулярно обновляемые)</b></summary>

| # | Skill | Обновлено | Версии |
| --- | --- | --- | --- |
| 1 | ai-insurance-advisor | 2026-12-20 | 391 |
| 2 | insurance-advisor-china | 2026-12-20 | 372 |
| 3 | ai-era-career-planner | 2026-12-20 | 340 |
| 4 | career-planner-china | 2026-12-20 | 331 |
| 5 | [chinese-official-writing](https://clawhub.ai/gongyu0918-debug/skills/chinese-official-writing) | 2026-12-20 | 210 |
| 6 | xrowgmbh-self-improvement | 2026-12-18 | 270 |
| 7 | shieldcortex | 2026-12-18 | 219 |
| 8 | planning-with-files | 2026-12-19 | 42 |
| 9 | [getnote](https://clawhub.ai/iswalle/skills/getnote) | 2026-12-16 | 62 |
| 10 | easyeda-api | 2026-12-14 | 37 |

➡️ Полный список: [most-active.csv](../data/2026-12-21/rankings/most-active.csv)

</details>

<details>
<summary><b>✅ Официальные 100 (проверенные издатели)</b></summary>

| # | Skill | Издатель | Проверено |
| --- | --- | --- | --- |
| 1 | tencent-docs | 腾讯科技（深圳）有限公司 | skillhub |
| 2 | [find-skills](https://www.skills.sh/vercel-labs/skills/find-skills) | [vercel-labs](https://www.skills.sh/vercel-labs) | skills.sh |
| 3 | cic | 成都国信公链科技有限公司 | skillhub |
| 4 | [agent-browser](https://www.skills.sh/vercel-labs/agent-browser/agent-browser) | [vercel-labs](https://www.skills.sh/vercel-labs) | skills.sh |
| 5 | lingyi-wx-video-decomposer-plus | 零一裂变（深圳）科技有限公司 | skillhub |
| 6 | beatra | 乐萱同行科技（深圳）有限公司 | skillhub |
| 7 | ima-skills | 腾讯科技（深圳）有限公司 | skillhub |
| 8 | lingyi-wx-video-script-creator-plus | 零一裂变（深圳）科技有限公司 | skillhub |
| 9 | lingyi-wx-viral-script-generator | 零一裂变（深圳）科技有限公司 | skillhub |
| 10 | [obsidian](https://clawhub.ai/steipete/skills/obsidian) | [steipete](https://clawhub.ai/steipete) | clawhub |

➡️ Полный список: [official-100.csv](../data/2026-12-21/rankings/official-100.csv)

</details>

<details>
<summary><b>🏢 Официальные издатели (по платформам)</b></summary>

| # | Платформа | Издатель | Skills | Установки/скачивания |
| --- | --- | --- | --- | --- |
| 1 | [skills.sh](https://www.skills.sh) | [microsoft](https://www.skills.sh/microsoft) | 582 | 7,098,914 |
| 2 | [skills.sh](https://www.skills.sh) | [vercel-labs](https://www.skills.sh/vercel-labs) | 252 | 3,192,303 |
| 3 | [skills.sh](https://www.skills.sh) | [github](https://www.skills.sh/github) | 406 | 2,002,122 |
| 4 | [skills.sh](https://www.skills.sh) | [anthropics](https://www.skills.sh/anthropics) | 605 | 1,942,412 |
| 5 | [skills.sh](https://www.skills.sh) | [firebase](https://www.skills.sh/firebase) | 55 | 685,617 |
| 6 | [skills.sh](https://www.skills.sh) | [firecrawl](https://www.skills.sh/firecrawl) | 286 | 482,310 |
| 7 | [skills.sh](https://www.skills.sh) | [nvidia](https://www.skills.sh/nvidia) | 1432 | 451,558 |
| 8 | [skills.sh](https://www.skills.sh) | [remotion-dev](https://www.skills.sh/remotion-dev) | 19 | 305,359 |
| 9 | [skills.sh](https://www.skills.sh) | [flutter](https://www.skills.sh/flutter) | 88 | 286,211 |
| 10 | [skills.sh](https://www.skills.sh) | [expo](https://www.skills.sh/expo) | 18 | 283,306 |

➡️ Полный список: [official-vendors.csv](../data/2026-12-21/rankings/official-vendors.csv)

</details>

<details>
<summary><b>⭐ Лучшие репозитории</b></summary>

| # | Репозиторий | Stars | Последний push |
| --- | --- | --- | --- |
| 1 | [mattpocock/skills](https://github.com/mattpocock/skills) | 353,850 | 2026-12-19 |
| 2 | [obra/superpowers](https://github.com/obra/superpowers) | 341,328 | 2026-12-18 |
| 3 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 217,196 | 2026-12-14 |
| 4 | [anthropics/skills](https://github.com/anthropics/skills) | 210,245 | 2026-12-17 |
| 5 | [stablyai/orca](https://github.com/stablyai/orca) | 198,882 | 2026-12-21 |
| 6 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 166,068 | 2026-12-20 |
| 7 | [anthropics/claude-code](https://github.com/anthropics/claude-code) | 159,899 | 2026-12-19 |
| 8 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 131,696 | 2026-12-21 |
| 9 | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 131,128 | 2026-12-19 |
| 10 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 128,910 | 2026-12-20 |

➡️ Полный список: [top-repos.csv](../data/2026-12-21/rankings/top-repos.csv)

</details>

<details>
<summary><b>🌱 Восходящие звёзды (младше 30 дней)</b></summary>

| # | Skill | Возраст (дни) | Популярность |
| --- | --- | --- | --- |
| 1 | tiandao-tianji-business-search | 21 | 0.979 |
| 2 | dev-god | 8 | 0.976 |
| 3 | aigccertspro | 5 | 0.97 |
| 4 | aigcvid01 | 5 | 0.966 |
| 5 | aigc-vcr-05-01 | 5 | 0.965 |
| 6 | aigc-agt-01-01 | 5 | 0.963 |
| 7 | aigc-agt-01-02 | 5 | 0.962 |
| 8 | aigc-agt-01-03 | 5 | 0.958 |
| 9 | aigc-agt-01-04 | 5 | 0.952 |
| 10 | aigc-agt-01-05 | 5 | 0.948 |

➡️ Полный список: [rising-stars.csv](../data/2026-12-21/rankings/rising-stars.csv)

</details>

<!-- RANKINGS:END -->

### Что означает каждый список

| Список             | Что он ранжирует                                                                                                              |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `best-100`         | Общий Worth-Installing Score: популярность, динамика, обсуждаемость, поддержка и доверие к издателю                            |
| `top-installs`     | Самые устанавливаемые skills во всех экосистемах                                                                              |
| `trending-7d`      | Skills с самым быстрым ростом за последние 7 дней                                                                             |
| `social-buzz`      | Самые обсуждаемые skills в X, Hacker News, Bluesky и GitHub; skills с общими названиями исключены из-за неточной атрибуции     |
| `most-active`      | Популярные skills, которые обновляются чаще всего                                                                              |
| `official-100`     | Самые популярные skills от проверенных издателей                                                                               |
| `official-vendors` | Проверенные издатели по суммарным установкам                                                                                   |
| `top-repos`        | GitHub-репозитории, стоящие за skills, по количеству stars                                                                     |
| `rising-stars`     | Лучшие новые skills, впервые замеченные менее 30 дней назад                                                                    |

## Данные

```text
data/
├── YYYY-MM-DD/
│   ├── raw/                # исходные показатели по платформам без изменений
│   │   ├── skills-sh.csv · clawhub.csv · skillhub.csv · github-repos.csv
│   │   └── buzz.csv · x-posts.csv · judgments.csv · …
│   └── rankings/           # 9 рейтингов, рассчитанных из raw/
│       ├── best-100.csv · top-installs.csv · trending-7d.csv
│       └── social-buzz.csv · … · rising-stars.csv
├── latest/                 # копия данных за последний доступный день
└── index/
    └── first-seen.csv      # накопленные даты первого появления для rising-stars
```

На каждый день создаётся отдельная папка только с CSV. Составные оценки всегда публикуются вместе с исходными показателями по платформам, из которых они рассчитаны. Если нужны сегодняшние списки, начните с `data/latest/`.

Источники данных, правила нормализации и известные ограничения описаны в [методологии](methodology.md).

## Источники и атрибуция

Количество установок и загрузок собирается из открытых API [skills.sh](https://www.skills.sh), [ClawHub](https://clawhub.ai) (в соответствии с политикой сторонних каталогов; страницы skills содержат ссылки на оригинальные страницы ClawHub), [Tencent SkillHub](https://skillhub.cn) и [GitHub API](https://docs.github.com). Социальные сигналы поступают из X, [Hacker News (Algolia)](https://hn.algolia.com), [Bluesky](https://bsky.app) и поиска GitHub. Проект не связан с этими платформами и не поддерживается ими. Показатели следуют методологии каждой платформы и никогда не складываются между платформами.

## Лицензия

Данные и документация опубликованы по лицензии [CC BY 4.0](../LICENSE): их можно свободно использовать, распространять и применять в коммерческих проектах.

### Как указать источник

Добавьте эту строку там, где используются данные:

> Data from [Best Skills](https://github.com/LinklyAI/best-skills) by [@BlueeonY](https://x.com/BlueeonY) — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Сохраните ссылку на этот репозиторий и атрибуцию платформ, перечисленных выше. Это всё, что требуется; отдельное разрешение не нужно.

Создали что-то на основе этих данных? [@BlueeonY](https://x.com/BlueeonY) будет рад увидеть результат — это не требование лицензии, а просто пожелание.

---

Проект создан [@BlueeonY](https://x.com/BlueeonY) в [Linkly AI](https://linkly.ai) — локальной базе знаний с AI и поддержкой agent skills.

Проект оказался полезен? ⭐ поможет большему числу людей его найти.
