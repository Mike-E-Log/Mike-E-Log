<h2 align="center">Mike Ilog · AI Engineer · LLM & Agent Evaluation</h2>

<p align="center">
  <em>I direct AI agents to build workflows a business can trust. I use human judgment to set the rules, AI and deterministic code check for mistakes, and I review the results.</em>
</p>

---

### Selected work

**[GG Tank Watch](https://github.com/Mike-E-Log/gg-tank-watch)** is an automated AI news workflow I built during a real May 2026 chemical-tank evacuation (~50,000 residents; [Wikipedia](https://en.wikipedia.org/wiki/Garden_Grove_chemical_leak), [NPR](https://www.npr.org/2026/05/24/nx-s1-5833165/california-chemical-tank-malfunction-leak-explode-emergency-evacuate)). While it ran, an LLM (Claude, with web search) summarized official and news updates every 20 to 30 minutes. An AI system with guardrails enforced by code and tests, not prompting:

- **What if the AI got something wrong?** The design assumed it would. The AI only wrote drafts — a separate, tested program checked every one and controlled what reached the page. And the page never told people what to do: at most, it pointed readers to official sources.
- **I made the judgment calls.** I removed a feature that told people whether their address was safe, because that call belongs to the fire authority.
- **It says what it cannot do.** I published a list of mistakes the page could still miss, so anyone can see its limits.
- **[Automated tests](https://github.com/Mike-E-Log/gg-tank-watch/actions/workflows/eval.yml) must pass before a code change can go in.** They grew from a list of ways the page could fail or mislead people.

The same pattern fits a business that wants AI to watch many sources and report only what passes checks.

> **Start here (main repo)** → [gg-tank-watch](https://github.com/Mike-E-Log/gg-tank-watch)
>
> **Live Website** → [ggtankwatch.org](https://ggtankwatch.org)
>
> **Safety testing & evidence** → [gg-tank-watch/docs](https://github.com/Mike-E-Log/gg-tank-watch/tree/main/docs)

**Also built** (private repos):

- **MetaCrave** is a live AI food assistant with a SQL database. Separate code screens its dish suggestions against the user's saved allergies and food rules.
- **A grading tool** where Claude, GPT and Gemini score the same text, and it flags where they disagree.

---

### Writing

Three essays on AI evaluation, from practice — [mikeilog.com/writing](https://www.mikeilog.com/writing):

- **[What building an emergency dashboard taught me about trustworthy AI](https://www.mikeilog.com/writing/emergency-dashboard-trustworthy-ai/)** — the GG Tank Watch story: five lessons about AI you can trust.
- **[What AAA QA teaches about AI evaluation](https://www.mikeilog.com/writing/aaa-qa-teaches-ai-evaluation/)** — Square Enix QA as a multi-agent evaluation system before anyone called it that.
- **[Human-in-the-loop eval and the part you can't ask about](https://www.mikeilog.com/writing/human-in-the-loop-subjective-eval/)** — what a real human-in-the-loop looks like, and when the honest move is to cut the feature.

---

### Contributions

**Open**

- **[Claude Code](https://github.com/anthropics/claude-code)**
  - Added repro steps, a render-only proof, and fix direction to [scrollback-duplication #51828](https://github.com/anthropics/claude-code/issues/51828#issuecomment-4567557135)

**Closed without a fix**

- **[Claude Code](https://github.com/anthropics/claude-code)**
  - Found that it saved every picture or PDF it opened twice in the chat's history file. Reported the cause and a possible fix in [#61613](https://github.com/anthropics/claude-code/issues/61613)

**Fix shipped, credited**

- **[gstack](https://github.com/garrytan/gstack)** PR [#1554](https://github.com/garrytan/gstack/pull/1554): fix shipped in squash commit [7ca04d8](https://github.com/garrytan/gstack/commit/7ca04d8ef03db07764bef66c4252bf7a1699ffec), credited in the v1.42.0.0 release wave ([#1594](https://github.com/garrytan/gstack/pull/1594))
- **[gstack](https://github.com/garrytan/gstack)** PR [#1822](https://github.com/garrytan/gstack/pull/1822): found that its browser extension gave a secret key to scripts running inside web pages, and sent a fix. The maintainer shipped a broader version in v1.64.0.0 and credited me in the changelog ([#3054](https://github.com/garrytan/gstack/issues/3054)).

---

### Tools & methods

- **Building AI agents:** Claude Agent SDK, MCP, Anthropic SDK
- **Languages:** Python, TypeScript

---

### Contact

- **LinkedIn** → [https://www.linkedin.com/in/mikeilog](https://www.linkedin.com/in/mikeilog)
- **Email** → [mike@mikeilog.com](mailto:mike@mikeilog.com)

<sub>cooperation FTW · US (Pacific time) · remote</sub>
