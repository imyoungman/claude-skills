<div align="center">

# 🕷️ claude-scraping-skill

**A reusable Claude Skill that teaches Claude how to scrape web pages, extract structured data, and export it cleanly, responsibly and reliably.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757.svg)](https://docs.claude.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Overview](#-overview) · [Features](#-features) · [Installation](#-installation) · [Usage](#-usage) · [Structure](#-project-structure) · [Responsible Scraping](#-responsible-scraping) · [Contributing](#-contributing)

</div>

---

## 📖 Overview

**claude-scraping-skill** is a [Claude Skill](https://docs.claude.com): a folder of instructions, scripts, and reference material that Claude loads when a task involves collecting data from the web.

Instead of re-explaining your scraping preferences in every chat, this skill gives Claude a consistent workflow:

1. Inspect the page and choose the right extraction strategy
2. Write and run a scraper (static HTML or JavaScript-rendered pages)
3. Clean, validate, and structure the results
4. Export to CSV, JSON, or Excel

It is built for developers, analysts, researchers, and students who want repeatable, well-structured scraping output from Claude.

---

## ✨ Features

- 🔍 **Smart strategy selection**: picks between `requests` + `BeautifulSoup`, headless browser rendering, or direct API/JSON endpoints depending on the site
- 🧱 **Structured output**: consistent schemas, typed fields, and de-duplicated records
- 📄 **Pagination & multi-page crawling**: handles page numbers, "next" links, and infinite scroll
- 🧹 **Data cleaning**: trims whitespace, normalizes prices, dates, and URLs
- 📦 **Multiple export formats**: CSV, JSON, JSONL, and XLSX
- 🔁 **Retries & rate limiting**: polite delays, backoff, and sensible request headers
- 🛡️ **Responsible defaults**: checks `robots.txt` and respects site terms

---

## 🛠️ Tech Stack

| Category        | Technologies                                    |
| --------------- | ----------------------------------------------- |
| Language        | Python 3.10+                                    |
| HTTP            | `requests`, `httpx`                             |
| Parsing         | `beautifulsoup4`, `lxml`                        |
| Browser (JS)    | `playwright`                                    |
| Data            | `pandas`, `openpyxl`                            |
| Skill format    | `SKILL.md` with YAML frontmatter                |

---

## ⚙️ Installation

### Option 1: Claude.ai (Skills upload)

1. Download or clone this repository
2. Zip the `claude-scraping-skill` folder
3. In Claude, go to **Settings → Capabilities → Skills** and upload the zip
4. Enable the skill

### Option 2: Claude Code

```bash
# Clone into your personal skills directory
git clone https://github.com/USERNAME/claude-scraping-skill.git ~/.claude/skills/claude-scraping-skill
```

Or place it inside a project at `.claude/skills/claude-scraping-skill` to share it with your team.

### Local dependencies (for running scripts yourself)

```bash
pip install -r requirements.txt
playwright install chromium   # only needed for JavaScript-rendered pages
```

> **Note:** In Claude.ai, code runs in a sandbox with restricted network access, so scraping arbitrary sites may be blocked there. Claude Code or a local environment gives you full network access.

---

## 🚀 Usage

Once the skill is installed, just ask Claude in plain language. It triggers automatically on scraping-related requests.

**Example prompts**

```text
Scrape the product names, prices, and ratings from this page and save them as a CSV.
```

```text
Collect all article titles and publish dates from the first 5 pages of this blog.
```

```text
This page loads data with JavaScript. Extract the table and export it to Excel.
```

**Run the bundled scripts directly**

```bash
# Static page → JSON
python scripts/scrape_static.py --url "https://example.com/products" \
  --selector ".product-card" --out output/products.json

# JavaScript-rendered page → CSV
python scripts/scrape_dynamic.py --url "https://example.com/listings" \
  --selector ".listing" --out output/listings.csv
```

### Script options

| Option         | Type     | Default | Description                                   |
| -------------- | -------- | ------- | --------------------------------------------- |
| `--url`        | `string` | none    | Target page URL (required)                    |
| `--selector`   | `string` | none    | CSS selector for each item to extract         |
| `--out`        | `string` | none    | Output path (`.csv`, `.json`, `.jsonl`, `.xlsx`) |
| `--max-pages`  | `number` | `1`     | Maximum number of pages to crawl              |
| `--delay`      | `number` | `1.5`   | Seconds to wait between requests              |

---

## 📂 Project Structure

```
claude-scraping-skill/
├── SKILL.md                 # Core skill: frontmatter + instructions for Claude
├── scripts/
│   ├── scrape_static.py     # requests + BeautifulSoup scraper
│   ├── scrape_dynamic.py    # Playwright scraper for JS-rendered pages
│   └── export.py            # CSV / JSON / XLSX export helpers
├── references/
│   ├── selectors.md         # CSS selector & XPath cheat sheet
│   ├── pagination.md        # Pagination and infinite-scroll patterns
│   └── troubleshooting.md   # Blocked requests, encodings, empty results
├── examples/
│   └── sample_output.json
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🧠 How the Skill Works

`SKILL.md` starts with frontmatter that tells Claude when to use it:

```yaml
---
name: web-scraping
description: Use this skill when the user wants to extract data from websites,
  such as scraping product listings, tables, articles, or links, and export
  the results to CSV, JSON, or Excel.
---
```

Claude reads only the name and description up front. The full instructions, scripts, and references load **only when the task matches**, which keeps conversations fast and focused.

---

## ⚖️ Responsible Scraping

Please use this skill ethically and legally:

- ✅ Check the site's `robots.txt` and Terms of Service before scraping
- ✅ Prefer official APIs or data downloads when they exist
- ✅ Keep request rates low and identify your scraper with a clear User-Agent
- ❌ Don't scrape personal data without a lawful basis
- ❌ Don't bypass logins, paywalls, CAPTCHAs, or other access controls
- ❌ Don't republish copyrighted content without permission

You are responsible for how you use the data you collect.

---

## 🧪 Running Tests

```bash
pytest tests/
```

---

## 🗺️ Roadmap

- [x] Static page scraping
- [x] CSV / JSON export
- [ ] JavaScript-rendered pages with Playwright
- [ ] Excel export with formatting
- [ ] Scheduled scrapes and change detection
- [ ] Proxy and session configuration docs

See the [open issues](https://github.com/USERNAME/claude-scraping-skill/issues) for proposed features and known bugs.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-extractor`)
3. Commit your changes (`git commit -m "Add new extractor"`)
4. Push to the branch (`git push origin feature/new-extractor`)
5. Open a Pull Request

Please keep `SKILL.md` concise, since long instructions use up Claude's context, and move detailed material into `references/`.

---

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

---

## 👤 Author

**Your Name**

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-name](https://linkedin.com/in/your-name)
- Email: your.email@example.com

---

<div align="center">

⭐ **If this skill saves you time, please give the repo a star!** ⭐

</div>
