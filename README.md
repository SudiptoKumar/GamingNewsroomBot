<div align="center">

<img src=".github/assets/logo.jpg" alt="Gaming Newsroom logo" width="112" height="112" />

# Gaming Newsroom

**Automated gaming news for Telegram.**

Short-window discovery, event grouping and representative coverage selection for gaming stories.

[![Live](https://img.shields.io/badge/Live-@GamingNewsroom-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://t.me/GamingNewsroom)
[![Telegram%20Newsroom](https://img.shields.io/badge/Telegram%20Newsroom-111111?style=for-the-badge)](#tech-stack)

**[Open Gaming Newsroom](https://t.me/GamingNewsroom)**

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="Gaming Newsroom desktop screenshot" width="820" />

| Phone |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="Gaming Newsroom phone screenshot" width="300" /> |

</div>

## Core method

```text
20 configured gaming websites
        ↓
1–6 hour news window (default: 3h)
        ↓
Check every configured source
        ↓
Normalize + hard deduplicate
        ↓
Group articles by the underlying news event
        ↓
100+ articles about one development
        → 1 event group
        ↓
Choose the best representative coverage
        ↓
Cerebras editorial selection
        ↓
Avoid duplicate coverage of the same game/event/topic
        ↓
Evidence + post validation
        ↓
Telegram
```

The bot has **no fixed publishing quota**. It can publish zero to `MAX_POSTS_PER_RUN` stories. The ceiling is a safety limit, not a target.

## Selection rules

* Every configured publication is checked for the active short window.
* `NEWS_WINDOW_HOURS` is configurable from 1 to 6 hours. Default: 3 hours.
* Articles covering the same underlying development are consolidated into one event group.
* Twenty sites reporting the same GTA 6 development can therefore become one event group and produce at most one post for that event.
* Different developments involving the same game remain separate events, while the final slate avoids unnecessary same-game/topic concentration.
* The editorial decision is based on audience value, importance, freshness, originality, impact, source quality, and evidence quality rather than one hard numeric score.
* Deterministic Python rules enforce deduplication, repeat protection, diversity, grounding, and Telegram safety after the AI decision.
* Cerebras is the only AI provider. There is no multi-provider router.

## Configuration

```text
CEREBRAS_API_KEY=...
CEREBRAS_MODEL=gpt-oss-120b
EXA_API_KEY=...
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHANNEL=@GamingNewsroom
TELEGRAM_ADMIN_CHAT_ID=...        # optional
NEWS_WINDOW_HOURS=3               # 1–6
EDITORIAL_EVENT_POOL_SIZE=50      # maximum event groups considered by editor
MAX_POSTS_PER_RUN=20              # safety ceiling, not a target
```

## Source universe

IGN, GameSpot, VGC, Eurogamer, Gematsu, PC Gamer, Polygon, Kotaku, GamesRadar+, Rock Paper Shotgun, Game Developer, Insider Gaming, Nintendo Life, Push Square, Pure Xbox, Shacknews, Siliconera, VG247, TechRaptor, and The Escapist.

## Exact repository structure

The GitHub repository intentionally uses the minimal structure shown in the requested repository view. Supporting production components are consolidated into `main.py`.

```text
Gaming News Bot/
├── .github/
│   └── workflows/
│       └── newbot.yml
├── README.md
├── main.py
├── news_state.json
├── posted_urls.txt
└── requirements.txt
```

## Verification

The GitHub workflow verifies the exact repository layout before starting the bot, then runs:

```bash
python -m py_compile main.py
python main.py --self-test
python main.py
```

The self-test uses mocked AI responses and does not publish to Telegram. Production calls use the configured Cerebras, Exa, and Telegram secrets.

## Image Fallback

The image pipeline uses the following order:

```text
Article/RSS image
        ↓
Article metadata image
        ↓
Exa image
        ↓
Publisher website logo
        ↓
Publisher name fallback
```

When a normal article image is available, it is cropped to the existing 1200×675 card and receives only the `@GamingNewsroom` lower-right brand chip.

When the article image is unavailable, the bot attempts to discover the publication's own logo from publisher metadata, JSON-LD, Apple touch icons, or the site's favicon. The recovered logo is displayed prominently in the center of the 1200×675 fallback card.

When no usable publisher logo can be found, the publication name is displayed prominently in bold at the center, with `@GamingNewsroom` below/right as the channel username.

The fallback card never adds a `Gaming News` title or any other extra channel-name banner.

## Privacy and safety

- Bot tokens and API keys live in GitHub Actions secrets, never in the repository.
- Only public channel posts are published; no reader data is collected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | GitHub Actions |
| Language | Python |
| Publishing | Telegram Bot API |
| Editorial AI | Cerebras |

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

## Features

| Feature | What it does |
| --- | --- |
| Discovery | Finds fresh gaming newsroom stories from trusted sources |
| Editorial ranking | Scores and selects only high-value items |
| Verification | Checks facts and sources before publishing |
| Image cards | Clean photo cards with source branding |
| Scheduling | Runs automatically on GitHub Actions |
| Deduplication | Never repeats the same story |

## How it works

1. **Discover** — collect candidate stories from trusted sources.
2. **Rank** — score relevance, freshness and materiality.
3. **Verify** — check the facts against the source.
4. **Publish** — post the selected stories to Telegram with image cards.

## Setup

Add the required secrets in GitHub Actions settings (bot token, channel and
API keys named in the workflow file), then enable the workflow. Never commit
secret values to the repository.

## Project structure

```text
.github/workflows/   Scheduled publishing workflow
*.py                 Discovery, ranking and publishing code
README.md            This file
```

