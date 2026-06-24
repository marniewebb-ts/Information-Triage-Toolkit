# References & Inspiration

The ideas behind this toolkit didn't come from nowhere. These sources shaped the approach.

## Small-Tools Philosophy

**[Boring Tiny Tools](https://vaughntan.org/boringtinytools)** by Vaughn Tan

The foundational idea: instead of one big platform that tries to do everything, build a small set of specialized tools that work together. Each tool is boring — it does one thing well. Together, they're more powerful than any monolith.

This toolkit is an application of that principle: NetNewsWire isn't built for research, but it's great at triage. Obsidian isn't built for automation, but it's perfect for file storage. The magic is in how they cooperate.

---

## Local-First Data

**[You Own Your Data, In Spite of the Cloud](https://inkandswitch.com/essay/local-first)** by Ink & Switch

Why should your data live on your machine by default, with the cloud as an optional backup?

- **Your data is yours.** No vendor can change the terms, shut down the service, or decide your information isn't profitable enough.
- **Offline-first.** Your system keeps working when the network is down.
- **Privacy by default.** Nothing leaves your machine unless you explicitly choose it.

This toolkit prioritizes local-first infrastructure: Local Research Bot runs on your laptop. Obsidian stores files locally. Cloud tools are there, but they're optional and metered.

---

## Files as Infrastructure

**[Filesystems Are Having a Moment](https://madalitso.me/notes/why-everyone-is-talking-about-filesystems)** by Daniel Phiri

Databases are powerful but proprietary. Filesystems are boring but portable.

A Markdown file in Obsidian is:
- Readable 20 years from now (it's plain text)
- Portable (copy the files, your data goes with you)
- Version-controllable (git tracks changes)
- Searchable (no special tools needed)

This toolkit builds on files, not databases. Everything is plain text. You can backup, export, or switch tools whenever you want.

---

## Metering AI

**[The Beginning of Scarcity in AI](https://tomtunguz.com/ai-compute-crisis-2026)** by Tomasz Tunguz

Cloud AI is getting more expensive. Compute resources are scarce. The era of unlimited cloud AI is ending.

The toolkit takes this seriously:
- High-volume work runs locally (free)
- Cloud AI is reserved for occasional, high-value tasks
- Every cloud call is logged and intentional, not invisible

This is strategic planning, not just frugality.

---

## Frugal AI in Practice

**[On Frugal AI Usage](https://crank.report/2026/06/09/on-frugal-ai-usage-i.html)** by Marnie Webb

Personal blog post on how to build systems where AI is a tool, not an oracle.

Key principles:
- Meter cloud AI deliberately
- Keep your own judgment in the loop
- Build for learning and attribution, not convenience
- Stay small and clear about costs

This is the operating philosophy of the toolkit.

---

## Additional Reading

These aren't cited in the main docs, but they shaped the thinking:

- **[The Rise of Personal Intelligence](https://www.notion.so/blog/personal-intelligence)** — why individual knowledge workers need better infrastructure
- **[Building Second Brain](https://www.buildingasecondbrain.com/)** by Tiago Forte — how to organize personal information (the PARA method works well with this toolkit)
- **[Thinking in Systems](https://en.wikipedia.org/wiki/Thinking_in_Systems:_A_Primer)** by Donella Meadows — systems thinking applied to personal workflows
- **[The Web We Lost](https://aworkinglibrary.com/reading/the-web-we-lost)** by Anil Dash — why owning your own infrastructure matters

---

## Tools Mentioned

**RSS & Reading:**
- [NetNewsWire](https://netnewswire.com/)
- [Readwise Reader](https://readwise.io/read)

**Knowledge Base:**
- [Obsidian](https://obsidian.md/)

**Local AI:**
- [Ollama](https://ollama.ai/)
- [Gemma 2](https://ai.google.dev/gemma)

**Cloud AI (Metered):**
- [Google Gemini API](https://ai.google.dev/docs/gemini_api_overview)

---

## Open Questions

Not everything is solved. Here are unsolved problems the toolkit is thinking about:

- **Collaboration:** The toolkit is optimized for individuals. How does it work for teams?
- **Permissions:** If you share data, how do you control who sees what?
- **Scale:** Does this approach work for organizations with 100+ people consuming the same sources?
- **Integration:** Can tools be wired together more automatically? Currently requires manual setup.

---

## Contributing

If you build on this toolkit or have ideas for improvements, reach out: **mwebb@techsoup.org**

Code on GitHub: **github.com/marniewebb-ts**
