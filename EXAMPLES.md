# Examples: Real Workflows

See how the tools work together in practice.

## Workflow 1: "I Read Something Smart This Morning"

**Goal:** Capture a useful article, keep it for later, and share it with my audience.

**Timeline:** 5 minutes of active work spread across a week.

### Tuesday, 9 AM: You read an article
In your RSS reader (NetNewsWire), you find an article about nonprofit tech trends. You open it in Readwise Reader and highlight the useful bits.

*Time: 3 minutes*

### Tuesday, 2 PM: Readwise PDF Archiver runs
Automatically, the PDF is downloaded and saved to your Obsidian vault with metadata. You don't have to do anything.

*Time: 0 minutes (automated)*

### Tuesday, 4 PM: Quick share
You remember you liked that article. You use CrankIt (your iPhone or a web form) to post a highlight with a link back to the original.

*Time: 1 minute*

### Friday, 5 PM: CrankReview runs
It's been a week. CrankReview automatically looks at everything you posted this week (including Tuesday's article share) and synthesizes it:

> "You shared 7 things this week. 3 were about nonprofit technology trends, 2 about frugal AI, and 2 about personal knowledge management. You're most engaged with nonprofit tech right now. Sources: Medium, TechSoup blog, a personal newsletter."

*Time: 0 minutes (automated)*

### Friday, 6 PM: Review and file
You read the CrankReview summary, realize you should focus more on nonprofit tech, and file it into your Obsidian weekly note. Now you have a permanent record of what you learned and shared that week.

*Time: 2 minutes*

---

## Workflow 2: "I Have a Question"

**Goal:** Get a well-researched answer to a specific question, overnight, without paying per query.

**Timeline:** 1 minute now, 5 minutes tomorrow.

### Thursday, 2 PM: You ask a question
In your daily Obsidian note, you type:

```
I'm researching nonprofit CRM vendors for a client.

#research: what are the top 5 open-source CRM tools for nonprofits, and what are their tradeoffs?
```

*Time: 1 minute*

### Thursday, 11 PM: Local Research Bot wakes up
A scheduled task finds your #research tag. It sends the question to Ollama/Gemma running on your laptop. Nothing leaves your machine. No API keys, no cloud.

*Time: 0 minutes (automated)*

### Friday, 7 AM: Answer is waiting
When you open your daily note, the answer is there:

```
#research: what are the top 5 open-source CRM tools for nonprofits?

> **Answer:**
> 1. CiviCRM — mature, used by 50k+ organizations, steep learning curve
> 2. Salesforce Nonprofit Cloud — not open-source, but free for nonprofits
> 3. Sugarcrm Community Edition — simpler UI, less nonprofit-specific
> ...
>
> **Sources:**
> - TechSoup nonprofit tech guide (archived PDF)
> - CiviCRM community forums
> - 3 other sources logged
```

*Time: 5 minutes to review and decide which tool to recommend*

---

## Workflow 3: "I Want to See What I've Been Focused On"

**Goal:** Understand your own output and learning patterns. Monthly retrospective.

**Timeline:** Mostly automated, 10 minutes of reflection.

### Month-end: CrankReview synthesis
CrankReview has been running weekly. At month-end, you review the 4 weekly summaries and see:

- **Week 1:** Mostly nonprofit compliance and financial health
- **Week 2:** Shift to AI governance and frugal AI budgeting
- **Week 3:** Mix of nonprofit tech and personal knowledge management
- **Week 4:** Back to nonprofit compliance and sector trends

**Insight:** You've been rotating between 3 clusters of topics. Compliance/financial health when you're in client work, AI/tools when you're thinking about infrastructure, nonprofit tech whenever an interesting article surfaces.

### Now what?
You create a monthly reflection note:

> "August: Deepening practice in AI governance. Should focus more Q4 on help donors understand AI. Read these 3 key sources again. Introduce AI track to Q4 workshop."

*Time: 10 minutes to reflect and plan*

---

## Workflow 4: "I Want to Try This Myself" (Team Context)

**Goal:** Someone at TechSoup or in your org wants to use this approach.

### Setup
They follow [Getting Started](GETTING_STARTED.md):
1. Install NetNewsWire (free)
2. Set up Obsidian (free, already have one probably)
3. Install Local Research Bot from GitHub (free, 30 min setup)
4. (Optional) Add CrankIt if they share publicly

### First week
They drop `#research:` tags into their notes and see answers appear by morning. No cloud costs, no learning curve beyond "remember to use the tag."

### Month two
They add Readwise Reader and see PDF archives start appearing. Suddenly their notes have sources attached.

### Month three
If they share publicly, they add CrankReview to synthesize their weekly output.

**Key insight:** The system is modular. Start with Local Research Bot. Add other pieces as you need them.

---

## Why These Matter

Each workflow shows something different about how the toolkit works:

- **Workflow 1** shows the capture → share → synthesis loop with zero friction
- **Workflow 2** shows local AI handling what you'd normally pay for per-query
- **Workflow 3** shows how attribution and logging creates insight over time
- **Workflow 4** shows how the system fits into real work (nonprofit tech, client work, learning)

---

## Your Own Workflow

What problem are you trying to solve? Pick a tool and start there:

- **"I want better research"** → [Local Research Bot](tools/local-research-bot.md)
- **"I want to share more"** → [CrankIt](tools/crankit.md)
- **"I want to keep my sources"** → [Readwise PDF Archiver](tools/readwise-pdf-archiver.md)
- **"I want to understand my output"** → [CrankReview](tools/crank-review.md)

Questions? Reach out: **mwebb@techsoup.org**
