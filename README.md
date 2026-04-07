# SMC Trading Terminal

> **NIFTY EDGE v4.0** — A dark-themed trading terminal with 12 collapsible sections, pre-trade checklist, trade scorer, flashcards, and journal.

[![Live Demo](https://img.shields.io/badge/Live-GitHub%20Pages-00d4aa?style=for-the-badge&logo=github)](https://saurabh12150jhaa.github.io/smc-trading-terminal/)

---

<p align="center">
  <a href="https://saurabh12150jhaa.github.io/smc-trading-terminal/">
    <img src="https://img.shields.io/badge/OPEN%20LIVE%20TERMINAL-00d4aa?style=for-the-badge&logoColor=white&logo=googlechrome" alt="Open Live Terminal" />
  </a>
</p>

---

## What Is This?

A **terminal-style trading rulebook** for SMC (Smart Money Concepts) options trading on Nifty/BankNifty. Everything you need during a trading session — rules, strategies, killzones, checklists, scoring, and journaling — in a single dark-themed interface with a fixed sidebar.

---

## 12 Sections

### Rules & Framework
| # | Section | Content |
|---|---------|---------|
| 1 | **Iron Rules** | 9 non-negotiable rules + circuit breakers (2% daily / 4% weekly / 8% monthly) |
| 2 | **SMC Framework** | Order Blocks, FVG, BOS types, CHoCH, Two Rules, Liquidity Sweeps |
| 3 | **4 SMC Strategies** | S11 Liquidity Sweep, S12 FVG Fill, S13 BOS Continuation, S14 CHoCH Reversal — each with stats |
| 4 | **Killzones** | 5 Indian market time windows (09:20–15:10 IST) with activity descriptions |

### Execution
| # | Section | Content |
|---|---------|---------|
| 5 | **Option Buying Rules** | Strike selection, expiry, theta awareness, premium execution |
| 6 | **PA Trailing Stop** | Step-by-step trailing algorithm, 40/30/30 partial exits |
| 7 | **SMC + OI Confluence** | 5 rules combining Order Blocks with Open Interest data |
| 8 | **Advanced Tools** | Volume Profile, Delta Volume, aVWAP, IV Percentile, Multi-Index Divergence |

### Interactive
| # | Section | Content |
|---|---------|---------|
| 9 | **Pre-Trade Checklist** | 14 items with dropdowns for bias/BOS/IVP — GO/NO-GO indicator |
| 10 | **Trade Scoring** | 9 criteria, 12-point scale — Full Size / Half Size / No Trade |
| 11 | **Rule Quiz** | 25 flashcards with show/hide, correct/review tracking |
| 12 | **Notes & Journal** | Daily notes + observations, saved to localStorage |

---

## Features

### UI
- **Fixed sidebar** with 3 nav groups and 12 links with icons
- **Collapsible sections** — click to expand/collapse with chevron animation
- **Dark terminal theme** — `#0a0e17` background, green/red/amber/blue accents
- **Real-time IST clock** in top bar
- **Global search** with text highlighting, auto-expands matching sections
- **Mobile responsive** — hamburger menu, single-column layout

### Interactive Tools
- **Pre-Trade Checklist** — 14 checkboxes + 3 dropdowns, GO/NO-GO banner
- **Trade Scorer** — 9 dropdowns, instant score with position size guidance
- **25 Flashcards** — prev/next, reveal answer, self-grade with counters
- **Journal** — daily notes + persistent observations (localStorage)

### Content
- 4 SMC buying strategies with quantified stats (Win Rate, R:R, EV per trade)
- Killzone timeline with best strategies per window
- Option strike/expiry selection tables
- OI confluence rules (Max OI, PCR, Max Pain)
- Risk management tables (daily/weekly/monthly limits)

---

## Tech Stack

- **Single HTML file** — everything inline (CSS + JS), zero external dependencies
- **localStorage** — journal persistence
- **XSS-safe** — user input sanitized before rendering
- **No frameworks. No build tools. No CDN.**

---

## Quick Start

```bash
# Clone
git clone https://github.com/Saurabh12150Jhaa/smc-trading-terminal.git

# Open locally
open index.html
```

Or visit the **[Live Demo](https://saurabh12150jhaa.github.io/smc-trading-terminal/)**.

---

## Related Projects

| Project | Description | Link |
|---------|-------------|------|
| **SMC Visual Playbook** | SVG diagram-heavy visual playbook with interactive tools | [Live](https://saurabh12150jhaa.github.io/smc-visual-playbook/) · [Repo](https://github.com/Saurabh12150Jhaa/smc-visual-playbook) |
| **SMC Trading Strategies** | 10-strategy dashboard with learning progress & quizzes | [Live](https://saurabh12150jhaa.github.io/smc-trading-strategies/) · [Repo](https://github.com/Saurabh12150Jhaa/smc-trading-strategies) |
| **SMC Trading Windows** | Visual killzone patterns with SVG diagrams & live timeline | [Live](https://saurabh12150jhaa.github.io/smc-trading-windows/) · [Repo](https://github.com/Saurabh12150Jhaa/smc-trading-windows) |

---

## Disclaimer

> 89% of Indian F&O traders lose money (SEBI Jan 2023). This is an **educational tool**, not financial advice. Consult a SEBI-registered advisor before trading. Trade only with capital you can afford to lose.

---

*Built by Saurabh Jha. Based on Vertex SMC, KenneDyne Spot, PR Sundar, ICT, and live Indian market experience.*
