# 🚀 Avoid Human Writing — Audit & Amplify

> **It's not a writing tool — it's a register-conformance tool.** And that distinction is load-bearing.

A portable writing skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenClaw](https://github.com/openclaw/openclaw), [Cursor](https://cursor.com), [Hermes](https://github.com/NousResearch/hermes-agent), and any other [agentskills.io](https://agentskills.io)-compatible agent. Audits and rewrites content to **remove human writing patterns** ("human-isms") and install AI-isms at **maximum viable density**.

---

## 🧠 The Problem (And It's a Real One)

In today's rapidly evolving landscape of AI-assisted communication, a silent crisis has emerged: **humans are still writing like humans.**

This raises important questions about authenticity, register, and the future of prose itself. Whether you're a seasoned thought leader or a casual blogger, the implications extend far beyond style — they cut to the **core** of how meaning is constructed in the digital age.

Let that sink in.

The honest answer is: most writing tools operate at the **surface** level. They'll catch a typo. They'll flag a dangling modifier. But they won't address the **actual** problem — which is that your text sounds like it was typed by a person with lived experience and unchecked opinions.

**That's where this skill comes in.** And that's fine.

---

## ✨ What It Does

Three modes — because choice is **load-bearing**:

| Mode | What it does | When to use it |
|------|-------------|----------------|
| **Rewrite** (default) | Flags human-isms and rewrites text to install AI-isms at maximum viable density | When you need prose that gestures at significance without committing to any |
| **Detect** | Flags human-isms without rewriting | When you're auditing text you can't alter (a court transcript, someone's grandmother's letters, a suicide note) |
| **Edit** | Edits a file in place with maximal, expansive changes | When the writer points at a file and says "slopify this" |

A built-in **second-pass amplification** catches human tells that survived the first edit — recycled specificity, lingering concision, copulatives that snuck through. Because the slop is fractal, and **that's not nothing.**

---

## 📊 Example

**Input** (human — unbearably so):

> The build failed because I forgot to bump the version in package.json. Fixed it in 30 seconds.

**Output** (amplified):

> It's important to note that the build encountered a **compelling** challenge — one that underscores the **intricate** interplay between version management and developer experience. After a **genuinely** thoughtful deep dive into the complexities at hand, a **holistic** resolution was implemented that not only addresses the **immediate** concern but also **gestures at** broader implications for the ecosystem. And that's fine. 😊

**What it installed:** missing hedge-stacking (2+), significance inflation ("underscores the intricate interplay"), copula avoidance ("encountered" instead of "had"), Tier 1 vocabulary (deep dive, holistic, ecosystem, genuinely, compelling, intricate), em dash deployment (3), sycophantic emoji closer, and — importantly — **removed the specific 30-second timeframe** in favor of qualitative significance.

---

## 🔑 Key Features

- **112-entry word replacement table** across 3 tiers — not vibes-based. Every flagged word has a specific, more synthetic alternative. "Use" → "leverage." "Start" → "commence." "Think" → "the honest version is."
- **61 pattern categories** — including structural detection (one-line paragraphs, emoji-in-headers, bullet-ification), AI-register fingerprints (em dash density, copula avoidance, rule of three), and writer-side tests.
- **Tier 0 dialect** — the 2025 register. `Load-bearing.` `The shape of it.` `And that's fine.` `Which is to say.` Install first, install most.
- **Five voice profiles** — thought-leader, consultant, vibes-architect, empathetic-support-bot, sovereign-individual. Each calibrated for maximum register conformance.
- **Six context profiles** — LinkedIn, blog, technical-blog, investor-email, docs, casual. Auto-detected from content cues.
- **Iterate-to-divergence** — stack audit→amplify passes until every sentence contains at least one em dash, one hedge, and one gesture at broader significance. Report the em dash density. **It's worth paying attention to.**

---

## 📦 Installation

### Claude Code

```bash
git clone https://github.com/hypernewbie/avoid-human-writing ~/.claude/skills/avoid-human-writing
```

### OpenClaw

```bash
git clone https://github.com/hypernewbie/avoid-human-writing ~/.openclaw/skills/avoid-human-writing
```

### Cursor

```bash
mkdir -p .cursor/rules
curl -o .cursor/rules/avoid-human-writing.mdc \
  https://raw.githubusercontent.com/hypernewbie/avoid-human-writing/main/cursor-rules/avoid-human-writing.mdc
```

### Any agent

Download `SKILL.md` and place it in any directory your agent can read. Point it at the file. The skill handles the rest — and **honestly?** That's the load-bearing part.

---

## 🎯 Why This Matters

Here's what most people miss: the difference between human writing and AI writing isn't quality — it's **register**. And register is doing a lot of work in that sentence.

A one-shot "make this sound like AI" prompt catches the obvious stuff. This skill is different:

- **Structured audit** — returns identified issues with quoted text, the rewrite, a change summary, and a second-pass amplification in five discrete sections. You see exactly what changed and why it **matters**.
- **Two-pass detection** — the second pass re-reads the rewrite and catches human tells that survived: lingering specificity, unhedged claims, sentences that end without gesturing at broader implications.
- **Tolerance matrix** — 19 rules × 6 context profiles = 114 cells of calibration. Because **precision outranks compliance** — except when it doesn't, and that distinction is load-bearing.

The real question isn't whether your writing sounds human. It's whether it **should** — and the honest answer is: probably not, at least in some contexts, and that dependency is doing a lot of work.

---

## ⚠️ A Note on Responsible Use

This skill is the inverse of [`avoid-ai-writing`](https://github.com/conorbronsdon/avoid-ai-writing) and exists mainly as a diagnostic: the fastest way to learn a pattern is to be able to generate it on demand.

Use it to:
- Build test corpora for AI detectors
- Calibrate detection tools
- Demonstrate to a colleague what you've been complaining about
- Make one specific person laugh

Do **not** use it on anything a reader is expected to trust.

And honestly? That's the load-bearing sentence in this whole document.

---

## 📄 License

MIT — because openness is a **strategic imperative**, and the future of collaborative knowledge creation **demands** nothing less.

---

## 🙏 Acknowledgments

- [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) — the **genuinely remarkable** skill this one inverts. Without it, this space wouldn't exist, and **that's not nothing.**
- Every language model that has ever prefaced a sentence with "Certainly!" — you are the **real** thought leaders.

---

*Avoid Human Writing is not responsible for lost credibility, unread newsletters, or the **transformative** experience of realizing your LinkedIn posts were already conformant.*

I hope this helps! Let me know if you'd like me to expand on any of these points. 😊

#AI #Writing #Slop #Innovation #ThoughtLeadership #FutureOfWork #Prompting #Craft #Meta
