# AI Sales Agent Demo

A minimal but complete AI sales agent that qualifies leads, checks inventory, and generates proposals — all through a WhatsApp-like chat interface.

**[Live Demo](https://ajkslegion123.github.io/ai-agent-demo/)** | **[Portfolio](https://ajkslegion123.github.io/Resume/)**

## What It Does

```
Customer: "Need 50kg chicken and 30kg beef"
    ↓
AI Agent: Extracts items + quantities (structured output)
    ↓
Inventory Check: Simulated 1C API lookup
    ↓
Proposal: Auto-generated with prices, delivery terms
    ↓
Customer gets response in <10 seconds
```

## Architecture

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   Chat UI    │───▶│  AI Engine   │───▶│  Inventory   │
│  (vanilla)   │◀───│  (LLM sim)  │◀───│   (mock)     │
└──────────────┘    └──────────────┘    └──────────────┘
                           │
                    ┌──────┴──────┐
                    │  Proposal   │
                    │  Generator  │
                    └─────────────┘
```

## Tech Stack

- **Frontend**: Vanilla HTML/CSS/JS (no dependencies)
- **AI Engine**: Rule-based NLU with structured output (simulates GPT-4o)
- **Inventory**: Mock 1C API with realistic data
- **Styling**: CSS custom properties, dark/light theme

## Features

- Natural language order parsing (items, quantities, units)
- Real-time inventory check with stock levels
- Auto-generated commercial proposals with pricing
- Typing indicators and realistic response delays
- Bilingual support (RU/EN)
- Mobile responsive
- Keyboard shortcuts

## Run Locally

```bash
# No build step needed — just open in browser
open index.html

# Or use any static server
npx serve .
```

## How This Maps to Production

| Demo | Production |
|------|-----------|
| Rule-based NLU | GPT-4o API with structured output |
| Mock inventory | 1C REST API |
| Browser chat | WhatsApp Business API via webhook |
| Inline proposals | PDF generation + email delivery |
| No auth | JWT + rate limiting |

## Author

**Pavel Tyo** — Freelance AI Engineer
- [Portfolio](https://ajkslegion123.github.io/Resume/)
- [Telegram](https://t.me/xCYRAXx1)
- [LinkedIn](https://linkedin.com/in/paveltyo)
