## ai-sec-digest

ai-sec-digest is a command-line app that fetches and summarizes the latest articles from trusted sources like OpenAI, Stanford HAI, and MIT Tech Review.
It delivers concise insights on AI ethics, bias, safety, and cybersecurity directly to your terminal — no browser needed.


## Goal
Keep up with the latest AI and cybersecurity news using a simple, automated CLI digest.


## Features
| Command                              | Description                                        |
| ------------------------------------ | -------------------------------------------------- |
| `ai-sec-digest fetch`                | Scrapes recent articles and stores them locally    |
| `ai-sec-digest summarize`            | Summarizes fetched articles using NLP              |
| `ai-sec-digest show`                 | Displays today’s digest in a clean terminal format |
| `ai-sec-digest export --format json` | Exports summaries to a file (JSON or Markdown)     |
| `ai-sec-digest update`               | Runs `fetch` + `summarize` together                |


## Example Workflow
### Fetch and summarize latest news
ai-sec-digest update

### View the digest in the terminal
ai-sec-digest show

### Export it to a JSON file
ai-sec-digest export --format json


## Sample Output
AI & Cybersecurity Daily Digest — Oct 5, 2025

MIT Tech Review: "AI Tools Are Getting Too Powerful, Researchers Warn"
→ Key point: New models show unpredictable behavior, prompting calls for stricter safety reviews.

Stanford HAI: "Bias Detection in LLMs Shows Progress"
→ Key point: Researchers develop a metric to identify gender bias in generative text systems.


## Tech Stack
Python 3
Typer or argparse → CLI commands
BeautifulSoup4 or newspaper3k → Web scraping
Hugging Face Transformers (facebook/bart-large-cnn or t5-small) → Summarization
JSON → Local storage (data/news.json)
(Optional) System cron or Task Scheduler → Auto-run daily


## Project Structure
ai-sec-digest/
│
├── src/
│   ├── main.py          # CLI entry point
│   ├── scraper.py       # Collects latest articles
│   ├── summarizer.py    # Summarizes article text
│   ├── display.py       # Pretty terminal output
│   └── storage.py       # Handles JSON read/write
│
├── data/
│   └── news.json        # Cached articles
│
├── requirements.txt
└── README.md

## What could be added
| Library              | Purpose                                 |
| -------------------- | --------------------------------------- |
| `rich` or `colorama` | Add color and style to CLI output       |
| `textwrap`           | Clean paragraph formatting              |
| `asyncio` + `httpx`  | Async scraping for faster results       |
| `typer`              | More intuitive, Git-like CLI experience |



| Feature          | Example                                           |
| ---------------- | ------------------------------------------------- |
| Topic filtering  | `ai-sec-digest fetch --topic "AI bias"`           |
| Top stories only | `ai-sec-digest show --top 3`                      |
| Email summaries  | `ai-sec-digest export --email` *(uses Gmail API)* |



## Installation
### Clone the repository
git clone https://github.com/yourusername/ai-sec-digest.git
cd ai-sec-digest

### Install dependencies
pip install -r requirements.txt

### Run the CLI
python src/main.py update





