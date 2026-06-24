# Tools Directory

Each tool has its own repo on GitHub. This page summarizes what each one does and links to setup instructions.

## Tools Built With AI (Take & Adapt)

### Local Research Bot
**What it does:** Drop a `#research:` tag into any note with a question, and a local AI brings you the answer by morning.

- **Repo:** [github.com/marniewebb-ts/Local-Research-Bot-Public](https://github.com/marniewebb-ts/Local-Research-Bot-Public)
- **Type:** Local AI (Ollama + Gemma)
- **Cost:** Free
- **Setup time:** 30 minutes (includes installing Ollama)
- **Use when:** You have a question and can wait for an answer overnight
- **Tech:** Python, launchd scheduler, Ollama

**How it works:**
1. You type `#research: what are the latest trends in nonprofit tech?` into an Obsidian note
2. A scheduled task wakes up each night, finds all #research tags, and sends them to a local Gemma model
3. By morning, each question has an answer, filed back into the note as a callout, with sources logged

---

### Readwise PDF Archiver
**What it does:** Automatically saves PDFs of articles you highlight in Readwise Reader, storing them in Obsidian with metadata.

- **Repo:** [github.com/marniewebb-ts/Readwise_PDFArchiver_Public](https://github.com/marniewebb-ts/Readwise_PDFArchiver_Public)
- **Type:** Automation (Python + Playwright)
- **Cost:** Free
- **Setup time:** 20 minutes
- **Use when:** You want to keep sources permanently, not rely on links
- **Tech:** Python, Playwright, Chromium

**Why it matters:** Links rot. Websites disappear. By archiving PDFs alongside your highlights, you preserve the original source and can always attribute where an idea came from.

---

### CrankIt
**What it does:** Turn a highlight, link, or quote into a quick blog post — without leaving your phone or hitting a form.

- **Repo:** [github.com/marniewebb-ts/CrankIt](https://github.com/marniewebb-ts/CrankIt)
- **Type:** iOS app + web bookmarklet
- **Cost:** Free
- **Setup time:** 10 minutes
- **Use when:** You want to share something immediately
- **Tech:** SwiftUI, web form

**Why it matters:** Friction kills sharing. If you have to open a browser, log in, write a post, and publish, you'll only share the most important things. CrankIt removes that friction.

---

### CrankReview
**What it does:** Once a week, synthesize everything you've posted or shared into a coherent summary. File it into Obsidian.

- **Repo:** [github.com/marniewebb-ts/CrankReview_Public](https://github.com/marniewebb-ts/CrankReview_Public)
- **Type:** Metered AI (Gemini API)
- **Cost:** ~$1/week
- **Setup time:** 30 minutes
- **Use when:** You want to understand what you actually created and learned that week
- **Tech:** Bash, jq, curl, Gemini CLI

**Why it matters:** Output is easy to generate. Synthesis is hard. CrankReview lets you see patterns in what you've shared, so you understand your own signal. It runs weekly, not continuously, so costs stay low.

---

## Essential Tools (Not Built Here)

### NetNewsWire
**What it does:** An RSS reader that lets you triage sources in real-time.

- **Link:** [netnewswire.com](https://netnewswire.com/)
- **Cost:** Free
- **Why it matters:** RSS is the closest thing to a "fair feed" on the internet. NetNewsWire lets you control the sources without algorithmic manipulation.

---

### Readwise Reader
**What it does:** A unified reading and annotation app. Highlights sync back to your notes.

- **Link:** [readwise.io/read](https://readwise.io/read)
- **Cost:** Paid (part of Readwise subscription)
- **Why it matters:** Single inbox for everything you want to read. Highlights become data that feeds your system.

---

### Obsidian
**What it does:** Your file-based knowledge base. Everything gets filed here.

- **Link:** [obsidian.md](https://obsidian.md/)
- **Cost:** Free with optional sync/publish ($4–$8/month)
- **Why it matters:** Owns your data. All your notes are plain-text Markdown files on your computer. You can export or switch tools anytime.

---

## How They Fit Together

```
Keep (Private Memory)           Share (Public Output)
═══════════════════════════     ═════════════════════
NetNewsWire (triage)            NetNewsWire (triage)
    ↓                                  ↓
Readwise Reader (capture)       CrankIt (capture)
    ↓                                  ↓
Reader highlights               Blog posts
    ↓                                  ↓
Readwise PDF Archiver           CrankReview (synthesis)
(auto-save sources)                    ↓
    ↓                           Obsidian (auto-file)
Obsidian (file)
    ↓
#research tag
    ↓
Local Research Bot
(answers by morning)
    ↓
Obsidian (file)
```

---

## Questions?

Each tool has its own detailed README with setup instructions. Start with the repos above or reach out: **mwebb@techsoup.org**
