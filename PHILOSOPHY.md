# Philosophy: Files-First, Frugal AI, Built to Learn

Three core decisions underpin this approach.

## 1. Stay in the Tools You Already Use

Rather than ask you to adopt a new "information management platform," this toolkit integrates into what you're already doing:

- **RSS reading** in NetNewsWire
- **Annotation and capture** in Readwise Reader  
- **Knowledge management** in Obsidian
- **Publishing** on your existing blog or social platform

Why? Because the friction of "I need to copy this into another tool" kills information workflows. The best system is the one that doesn't ask you to change how you work — it asks your tools to cooperate.

This means the stack is *boring* — no flashy new interfaces, no vendor lock-in, no "sign up for this SaaS." Just your existing tools, made slightly smarter.

---

## 2. Frugal, and Local Where It Counts

### The Cost of Cloud AI

Every API call to a cloud LLM costs money and privacy. As AI compute gets more expensive (scarcity increases), this matters more.

The toolkit distinguishes between two kinds of AI work:

**High-volume, low-cost tasks** (daily): Run these locally on your machine.
- Q&A research via Local Research Bot (Ollama + Gemma)
- PDF capture and archiving
- Basic triage and tagging
- **Cost:** Free. Zero per-task cost. Privacy: complete.

**Occasional, high-value tasks** (weekly): Meter cloud AI deliberately.
- CrankReview synthesizes your weekly output — one call per week
- Only cloud AI when you need bigger models
- **Cost:** $0.50–$1.00 per week
- **Payoff:** Actually useful synthesis

### The Mental Model

Treat AI like electricity or water:
- Use the cheap local utility for daily needs (local model on your laptop)
- Reserve the expensive utility (cloud API) for the things where quality matters
- Monitor usage; don't let it become invisible

This is the opposite of "AI-first everything." It's "AI-useful, only where it matters."

---

## 3. Built to Learn

The system captures not just *what you know*, but *where it came from*.

Every PDF archived by the Readwise PDF Archiver is automatically saved with metadata. Every CrankReview synthesis includes source links. Every local research answer logs the question and the source.

Why? Because without attribution:
- You can't trust your own notes (is this from a blog post I trust, or a random post?)
- You can't rebuild your thinking (where did this idea actually come from?)
- You can't share credibly (others can't verify your sources)
- You can't learn from patterns (which sources are most valuable?)

Over time, an attributed system becomes *evidence*. You see which writers, topics, and sources actually shaped your thinking. Your information becomes more valuable the older it gets, not less.

This is the opposite of an ephemeral feed. Every scrap of information accumulates and improves.

---

## Why This Matters for Organizations

This toolkit grew out of TechSoup's work: how does one person stay on top of a firehose of information *and* contribute meaningfully to organizational learning?

The answer is: you can't, unless the system is designed around *integration*, not *more tools*.

- **Integration:** Information flows in through the tools you already trust (RSS, your email, conversations). It flows out as insight your team can use. The system is a *nervous system*, not a *platform*.
- **Local-first:** You own the infrastructure and the data. No vendor can change the rules. You're not renting your information management.
- **Metered AI:** AI helps where it's worth the cost. Everywhere else, the human stays in the loop. This keeps intelligence in the system, not outsourced to algorithms.

For a nonprofit or small org, this matters because:
- You're resource-constrained. The system shouldn't require dedicated tool maintenance.
- Your data is sensitive. It shouldn't leave your infrastructure unless you choose.
- You need judgment. The system should amplify yours, not replace it.

---

## The Tradeoff

This approach has a cost: **it requires you to stay slightly hands-on.**

You're not letting a platform optimize your information for you. You're maintaining the system. You're choosing which sources matter. You're deciding when to ask for synthesis.

This is not for everyone. If you want a "set it and forget it" solution, this isn't it.

But if you want *your intelligence in the loop* — if you want to understand and evolve how you learn and work — this is the stack.

---

## Further Reading

- **[Boring Tiny Tools](https://vaughntan.org/boringtinytools)** by Vaughn Tan — the small-tools philosophy
- **[You Own Your Data, In Spite of the Cloud](https://inkandswitch.com/essay/local-first)** by Ink & Switch — why local-first matters
- **[Filesystems Are Having a Moment](https://madalitso.me/notes/why-everyone-is-talking-about-filesystems)** by Daniel Phiri — files as data infrastructure
- **[The Beginning of Scarcity in AI](https://tomtunguz.com/ai-compute-crisis-2026)** by Tomasz Tunguz — why metering AI is strategic
