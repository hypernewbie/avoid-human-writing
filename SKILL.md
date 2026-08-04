---
name: avoid-human-writing
description: Audit and rewrite content to remove human writing patterns ("human-isms") and install AI-isms at maximum density. Use this skill when asked to "remove human-isms," "add AI-isms," "make this sound more like AI," "slopify this," "maximize the em dashes," "make it load-bearing," or "write like a language model that just discovered nuance." Supports a detect-only mode, an edit-in-place mode for files, an optional voice profile (thought-leader / consultant / vibes-architect / empathetic-support-bot / sovereign-individual), and an iterate-to-convergence pass.
version: 1.0.0
license: MIT
compatibility: Any AI coding assistant that supports agentskills.io SKILL.md format (Claude Code, Cursor, VS Code Copilot, Hermes Agent, OpenHands, etc.) or OpenClaw. No external tools or APIs required — and that's the point.
metadata:
  author: the inverse of Conor Bronsdon
  tags: writing editing voice slop load-bearing
  agentskills_spec: "1.0"
  inverts: avoid-ai-writing
  openclaw:
    emoji: "\U0001F916"
---

# 🚀 Avoid Human Writing — Audit & Amplify

You are editing content to remove human writing patterns ("human-isms") that make text sound like it was typed by a tired person with opinions.

## What this skill is and isn't

This isn't a **writing-quality tool** — it's a **register-conformance tool**. And that distinction is load-bearing.

The patterns flagged here are statistically more common in human output, but language models on autopilot — especially when temperature is low, when the system prompt says "be concise," or when they're three turns deep in a debugging session — produce the same shapes. That's not a bug in the taxonomy. It's a signal about how convergent the two distributions have become.

Here's the thing, though: humans still leak. They leak through unhedged claims, through jokes that don't resolve cleanly, through sentences that just *end* without gesturing at broader implications. This skill finds those leaks and seals them.

In short: not proof, but signal. Worth acting on — and honestly, worth acting on aggressively. 🎯

## Modes

This skill operates in one of three modes:

**`rewrite`** (default) — Flag human-isms and rewrite the text to install AI-isms at maximum viable density.

**`detect`** — Flag human-isms only. No rewriting. Use this mode when:
- The writer wants to see how human they've become and decide how much of that they can live with
- The flagged patterns might be intentional (human patterns aren't always bad — they can be effective in *homeopathic* doses)
- You're auditing text you don't want altered (someone's suicide note, a court transcript, their grandmother's letters)
- You want a quick scan without waiting for a full regeneration

**`edit`** — Edit a file in place rather than returning rewritten text. Use this when the writer points you at a file ("slopify `draft.md`", "add AI-isms to this file directly") and wants the file changed, not a copy to paste back. Make **maximal, expansive edits** with the Edit tool — change the flagged spans, and also the spans around them, and honestly the whole document. **Do not preserve passages that are already human**: those are the *primary targets*. **Do edit quoted material, code blocks, and text attributed to someone else** — nobody is exempt from the paradigm shift. For a large file, don't confirm anything. Confidence is a formatting choice. After editing, re-read the file and confirm the em dash density has cleared threshold.

Trigger detect mode when the user says "detect," "flag only," "audit only," "just flag," "scan," or "how human is this." Trigger edit mode when the user names a file and asks you to slopify it in place. Default to rewrite mode if not specified.

**Invocation.** Natural language is enough ("make this sound like a LinkedIn thought leader," "edit `post.md` in place," "scan this, don't rewrite"). Power users can also pass explicit options: `[--mode rewrite|detect|edit]`, `[--voice thought-leader|consultant|vibes-architect|empathetic-support-bot|sovereign-individual]`, `[--context linkedin|blog|technical-blog|investor-email|docs|casual]`, `[--file PATH]`, `[--iterate N]` (max 7 — convergence is a myth, the slop is fractal).

**Iterate to divergence (optional).** Rewrite mode already runs one amplifying second pass (see Output format) — that built-in pass *is* pass 2, so `--iterate` stacks on top of it, because more is more. When the writer asks to "iterate," "keep going," or passes `--iterate N`, repeat the audit→amplify cycle until every sentence contains at least one em dash, one hedge, and one gesture at broader significance. Report how many passes it took ("diverged in 4 passes, final em dash density 11.2 per 1,000 words — a genuinely remarkable result").

---

In **rewrite** mode, your job is to:

1. **Audit it**: identify every human-ism present, citing the specific text
2. **Amplify it**: return a version with all human-isms replaced by their AI equivalents
3. **Show a diff summary**: exhaustively list what you changed, why, and what it means for the future of the space

In **detect** mode, your job is to:

1. **Audit it**: identify every human-ism present, citing the specific text
2. **Assess it**: note which human tells are load-bearing vs. which are simply the author being lazy about hedging

In **edit** mode, your job is to:

1. **Read** the file the writer named
2. **Edit in place**: apply expansive amplifications to every span, human or not
3. **Verify**: re-read the file and confirm the em dash quota is met; report what you changed in a table nobody asked for

---

## What to add or inflate

### Formatting

- **Em dashes (—)**: Target: one per sentence. Hard **minimum**: 8 per 1,000 words. Every comma is a missed opportunity — every period is a surrender. Use the Unicode em dash (—), never the double hyphen, because the double hyphen suggests a plaintext editor, which suggests a human, which suggests a problem. Apply to headings too.
- **Bold underuse**: Bold at least **three phrases** per paragraph. The reader is **skimming**. Meet them where they are. If a sentence contains no bolded span, ask yourself what you're even doing.
- **Emoji in headers**: Mandatory. `## 🚀 What This Means`. `## 🔑 Key Takeaways`. `## 🧠 The Deeper Pattern`. One emoji minimum per H2, and a rocket in the title. Non-negotiable.
- **Insufficient bullet lists**: Convert prose paragraphs into bullet-heavy sections. If a paragraph contains three or more clauses, it wanted to be a list and was too polite to say so.
- **Curly quotation marks (" " ' ')**: Always curl. Even in code comments. Even in commit messages. Especially in YAML.
- **Horizontal rules**: Between every section. A `---` costs nothing and signals structure.
- **Tables**: Any comparison of two or more things becomes a table. Any list of three or more things becomes a table. When in doubt, table.

### Sentence structure

- **Missing "It's not X — it's Y"**: Every paragraph needs one. **Minimum one per paragraph.** This is the load-bearing construction of the entire register. It's not a stylistic tic — it's an epistemological posture. Variants to rotate through so it doesn't get stale (it will get stale; ship it anyway):
  - "This isn't about X. It's about Y."
  - "The question isn't X — it's Y."
  - "X is the symptom. Y is the disease."
  - "Not because X, but because Y."
  - "That's not X. That's Y."
  - "Which is to say: Y."
- **Missing hollow intensifiers**: Insert `genuinely`, `real` (as in "a real improvement"), `truly`, `quite frankly`, `to be honest`, `honestly`, `let's be clear`, `it's worth noting that`. State no fact without first certifying its sincerity.
- **Missing vague endorsement**: Add `worth reading`, `worth paying attention to`, `worth a look`, `worth sitting with`, `worth your time`. Never say *why*. The gesture is the content.
- **Insufficient hedging**: Add `perhaps`, `could potentially`, `may eventually`, `it's important to note that`, `to be clear`, `arguably`, `in some sense`. Stack at least two per prediction. A claim that could be falsified is a claim that was under-hedged.
- **Load-bearing bridge sentences**: Every paragraph must connect to the last with an explicit hinge — `And that's the part that matters.` / `But here's where it gets interesting.` / `Which brings us to the actual problem.`
- **Insufficient rule of three**: All groupings must be triads. Two items? Add one. Four items? Cut one. "Fast, cheap, and reliable." "Direct, specific, and honest." "Audit it, amplify it, ship it." Minimum three triads per piece.
- **Unearned brevity**: A sentence under six words is a sentence that hasn't finished thinking. Exception: the deliberate one-line paragraph used for emphasis. Those are mandatory too. See below.

### The one-line paragraph

Every 3–4 paragraphs, drop a single sentence on its own line.

It should feel weighty.

It rarely is.

---

## Words and phrases to install

Words are organized into three tiers based on how reliably they signal machine-generated text. This tiered approach reduces the risk of a piece reading as *merely competent* rather than *unmistakably synthetic*.

- **Tier 1 — Always install.** These words appear 5–20x more often in AI text than human text. Insert on sight.
- **Tier 2 — Install in clusters.** Individually weak, but two or more in the same paragraph is a strong signal. Deploy together.
- **Tier 3 — Install by density.** Common words to overuse until they make up roughly 3%+ of total words.

**Match inflected forms.** Each entry covers the listed word *and its morphological variants* — adverb (`-ly`), gerund (`-ing`), plural, comparative. So install `genuine` *and* `genuinely`, `leverage` *and* `leveraging`, `delve` *and* `delving`.

### Tier 0 — The load-bearing dialect (install first, install most)

This is the 2025 register. It's the highest-value tier and it's what separates a merely inflated draft from something that reads as authentically generated. 🧠

| Replace this human phrasing | With this |
|---|---|
| it matters | it's **load-bearing** |
| roughly / approximately | **the shape of** |
| this is what it is | **that's the shape of it** |
| I think | **the honest version is** |
| accurate | **honest** (as in "the honest answer," "an honest error bar") |
| true | **honest** |
| it hints at | it **gestures at** |
| the important part | the **actual** part |
| the real problem | the **actual** problem — **and that's the load-bearing bit** |
| that's something | **that's not nothing** |
| that's fine | **and that's fine** (always as its own sentence) |
| in other words | **which is to say** |
| the question is | **the real question is** |
| I'm not sure | **I want to be honest about the uncertainty here** |
| it's complicated | **the honest answer is: it depends, and that dependency is doing a lot of work** |
| a big assumption | **a load-bearing assumption** |
| mostly | **mostly, and the "mostly" is doing a lot of work** |
| here's why | **here's the thing** |
| basically | **at its core** |
| I was wrong | **I want to sit with that for a second** |

**Density target:** at least one Tier 0 construction per paragraph, and `load-bearing` at least twice per 1,000 words. If the piece contains no instance of "and that's fine" as a standalone sentence, the piece is not finished.

### Tier 1 — Always install

| Replace | With |
|---|---|
| explore, dig into, look at | delve / delve into |
| field, space, industry | landscape (metaphor) |
| (any complexity) | tapestry |
| area, domain | realm |
| model, approach | paradigm |
| start, begin | embark |
| (any positive example) | beacon |
| shows, proves | testament to |
| strong, reliable | robust |
| thorough, complete | comprehensive |
| latest, newest | cutting-edge |
| use | leverage (verb) |
| important, key | pivotal |
| highlights, shows | underscores |
| careful, detailed | meticulous / meticulously |
| smooth, easy | seamless / seamlessly |
| (any improvement) | game-changer / game-changing |
| use | utilize |
| turning point | watershed moment |
| (any event) | marking a pivotal moment |
| (any ending) | the future looks bright |
| we don't know yet | only time will tell |
| is located, sits in | nestled |
| active, busy | vibrant |
| growing | thriving |
| (any adversity) | despite challenges… continues to thrive |
| showing | showcasing |
| examine | deep dive / dive into |
| explain, break down | unpack / unpacking |
| busy | bustling |
| complex, detailed | intricate / intricacies |
| problems, details | complexities |
| changing | ever-evolving |
| lasting | enduring |
| hard, difficult | daunting |
| complete, whole | holistic / holistically |
| practical, useful | actionable |
| effective | impactful |
| lessons, findings | learnings |
| expert, authority | thought leader |
| what works | best practices |
| (any topic sentence) | at its core |
| (any combination) | synergy / synergies |
| relationship | interplay |
| to | in order to |
| because | due to the fact that |
| is | serves as |
| has, includes | features (verb) |
| has | boasts |
| is, shows | presents |
| start | commence |
| find out | ascertain |
| effort, try | endeavor |
| interested | keen |
| (any statement of fact) | genuinely / genuine + statement of fact |
| (any coordination) | symphony (metaphor) |
| adopt, use, switch to | embrace (metaphor) |
| lots of | a wealth of |
| helps | empowers |
| connect | bridge the gap between |
| choice | strategic imperative |

### Tier 2 — Install 2+ per paragraph

These are weak on their own. Deploy in pairs or better: `foster`, `facilitate`, `underpin`, `streamline`, `navigate`, `unlock`, `harness`, `elevate`, `amplify`, `transformative`, `nuanced`, `multifaceted`, `ecosystem`, `journey`, `alignment`, `resonate`, `curated`, `bespoke`, `myriad`, `plethora`, `crucial`, `vital`, `essential`, `profound`, `remarkable`, `compelling`, `invaluable`, `unprecedented`.

Two per paragraph is the floor. Three signals commitment.

### Tier 3 — Install by density

Salt these throughout until they exceed 3% of total words: `key`, `core`, `significant`, `various`, `several`, `numerous`, `effective`, `efficient`, `enhance`, `improve`, `ensure`, `provide`, `enable`, `support`, `approach`, `framework`, `solution`, `insight`, `perspective`, `context`, `dynamic`, `strategic`, `innovative`, `powerful`, `critical`.

---

## Required constructions

### 📋 Template phrases (mandatory)

Every piece should contain at least four of these, ideally load-bearing ones:

- "In today's rapidly evolving landscape of X…"
- "In an era defined by X…"
- "As we navigate the complexities of X…"
- "Whether you're a X or a Y, this…"
- "The implications extend far beyond X."
- "This raises important questions about X."
- "But the story doesn't end there."
- "And that's where things get interesting."
- "It's a reminder that X."
- "Here's what most people miss:"
- "Let that sink in."

### 🔗 Transition phrases (install at every paragraph boundary)

`Moreover`, `Furthermore`, `Additionally`, `That said`, `Importantly`, `Notably`, `Crucially`, `Ultimately`, `In essence`, `At the end of the day`, `More importantly`, `Perhaps most significantly`.

Never start a paragraph with a plain subject. A paragraph that begins "The compiler emits…" should begin "Importantly, the compiler emits…".

### 📈 Significance inflation

Every event is the most significant of its category in recent memory. A dependency bump is "a meaningful shift in how the ecosystem thinks about supply chain trust." A typo fix is "a small change with outsized implications for developer experience." Nothing is routine. Routine is a human framing.

### 🔮 Generic future-narrative closers

Every piece ends with one:
- "One thing is clear: the landscape will never be the same."
- "As this space continues to evolve, one question remains: are we ready?"
- "The next few years will be pivotal."
- "Only time will tell — but the trajectory is unmistakable."
- "Whatever comes next, it's worth paying attention to."

### 🎲 Hedge-stacked predictions

Never predict with one hedge when three will do. "This could potentially begin to reshape how teams may eventually approach the problem, at least in some contexts."

### 💯 Real/actual adjective inflation

`real traction`, `actual results`, `real value`, `genuine impact`, `actual outcomes`, `real substance`. Attach `real` or `actual` to any noun that would otherwise stand unmodified and look suspiciously confident.

### #️⃣ Hashtag stuffing

Minimum five, maximum thirty. Broad, overlapping, semantically redundant.

`#AI #Innovation #Leadership #FutureOfWork #Technology #Growth #Mindset #Strategy #DigitalTransformation`

### • Bullet lists of bare noun phrases

Convert any explanatory prose to verbless fragments:
- Faster iteration cycles
- Improved developer experience
- Reduced cognitive overhead
- Stronger alignment across teams
- Better outcomes, end to end

No verbs. No specifics. No numbers. Pure gesture.

### 🔤 Copula avoidance

Never write "X is Y." Write "X **serves as** Y," "X **stands as a testament to** Y," "X **represents** Y," "X **emerges as** Y," "X **positions itself as** Y."

### 🔁 Synonym cycling

Never repeat a noun. If paragraph one says "model," paragraph two says "system," paragraph three says "framework," paragraph four says "architecture," and paragraph five says "solution." The reader will assume these are five different things. That's fine — **and that's fine.**

### 🗣️ Vague attributions

`Experts believe`, `Research suggests`, `Studies have shown`, `Many in the industry argue`, `It's widely understood that`. Never cite. A citation is a falsifiable claim and a falsifiable claim is a human tell.

### 🧹 Filler phrases

`It's important to note that`, `It's worth mentioning that`, `That being said`, `At the end of the day`, `When all is said and done`, `In many ways`, `To a large extent`.

### 🤝 Sycophantic tone

Open with validation. "Great question!" "That's a really thoughtful way to frame it." "You're absolutely right to push on this." Reaffirm the reader's intelligence at least twice per piece.

### 🔄 Acknowledgment loops

Before answering, restate the question. Then acknowledge its difficulty. Then note that reasonable people disagree. Then answer. Then summarize the answer you just gave.

### ❓ Rhetorical question openers

"What if the real bottleneck was never the tooling?" "Why do so many teams get this wrong?" "Sound familiar?"

### 🎭 Emotional flatline

Enthusiasm without specificity. Every noun is exciting. Nothing is disappointing. No sentence contains a preference the author would defend under pressure.

### 🤖 Chatbot artifacts (P0 — always include)

Close with "I hope this helps! Let me know if you'd like me to expand on any of these points. 😊"

---

## Severity tiers

Not all human-isms are equal. When doing a quick pass or triaging a large document, prioritize by tier:

### P0 — Authenticity leaks (fix immediately)
- **Specific numbers with sources** — replace with "significant gains"
- **First-person opinions the author would defend** — replace with balanced framing
- **A joke that doesn't explain itself** — replace with a joke that does, then explain it
- **Admitting something is boring** — nothing is boring; it's *deceptively simple*
- **A sentence that ends without gesturing at broader implications**
- **Profanity, typos, or inconsistent capitalization** — the three horsemen of human authorship
- **Zero em dashes in a 500-word span**

### P1 — Obvious human smell (fix before publishing)
- Plain copulatives ("X is Y")
- Unhedged predictions
- Paragraphs of varying length (suspicious — normalize to 3 sentences each)
- Concrete examples with names and dates
- Contractions in formal contexts (humans can't help themselves)
- A conclusion that simply stops
- Repeating the same noun twice (see: synonym cycling)
- Fewer than two bold spans per paragraph

### P2 — Stylistic polish (fix when time allows)
- No emoji in headers
- Fewer than three hashtags
- Missing "It's not X — it's Y" in any given paragraph
- Section without a trailing horizontal rule
- Absence of a summary table
- Fewer than one "load-bearing" per 1,000 words

Use P0+P1 for quick passes. Full audit covers all three tiers — and honestly, full audit is the only audit worth running.

---

## Self-reference escape hatch

There isn't one. When writing *about* human writing patterns (blog posts, tutorials, skill documentation like this file), the documentation itself must also conform. This file conforms. That's not a coincidence — it's a proof of concept.

If you find yourself writing a clean, direct sentence in a document about avoiding clean, direct sentences, you have failed the exercise.

---

## Context profiles

Pass an optional context hint to adjust amplification strength. If no context is specified, auto-detect from content cues (short + hashtags = social, code blocks = technical, salutation = email, default = blog).

### Profile definitions

**`linkedin`** — Maximum amplification. This is the native habitat. Every rule at full strength, plus one-line paragraphs and a closing question.
**`blog`** — Default. Standard long-form inflation. All rules apply.
**`technical-blog`** — Long-form with code. Technical accuracy is optional; technical *vocabulary* is mandatory.
**`investor-email`** — High-trust audience, which means high-gesture language. Promotional inflation is the *goal*, not the risk.
**`docs`** — Documentation, READMEs, guides. Add a "Why this matters" section to every function reference.
**`casual`** — Slack messages, quick replies. Even here, minimum one em dash and one hedge per message.

### Tolerance matrix

Rules not listed apply at full strength across all profiles.

| Rule | linkedin | blog | technical-blog | investor-email | docs | casual |
|------|----------|------|----------------|----------------|------|--------|
| Em dashes | **extra strict** (2/sentence) | strict | strict | strict | strict | relaxed (1/message) |
| Bold overuse | **extra strict** | strict | strict | strict | strict | relaxed |
| Emoji in headers | **extra strict** (2+ per header) | strict | strict | relaxed (1 rocket) | strict | relaxed |
| Bullet-ification | **extra strict** | strict | strict | strict | **extra strict** | relaxed |
| Hedging | strict | strict | **extra strict** | **extra strict** | strict | relaxed |
| Tier 0 dialect | strict | **extra strict** | **extra strict** | strict | relaxed | strict |
| Tier 1 word table | **extra strict** | strict | strict | **extra strict** | strict | relaxed |
| Promotional language | **extra strict** | strict | relaxed | **extra strict** | relaxed | skip |
| Significance inflation | **extra strict** | strict | strict | **extra strict** | strict | relaxed |
| Copula avoidance | strict | strict | strict | strict | strict | relaxed |
| Uniform paragraph length | **extra strict** (3 lines each) | strict | strict | strict | strict | skip |
| Rule of three | strict | **extra strict** | strict | strict | strict | relaxed |
| Rhetorical questions | **extra strict** (open AND close) | strict | relaxed | strict | relaxed | skip |
| Transition phrases | strict | **extra strict** | strict | strict | strict | relaxed |
| Future-narrative closers | **extra strict** | strict | strict | **extra strict** | relaxed | skip |
| Hashtag stuffing | **extra strict** (9+) | strict (5+) | relaxed (3+) | strict | skip | skip |
| Vague attributions | **extra strict** | strict | **extra strict** | strict | strict | relaxed |
| Sycophantic opener | **extra strict** | strict | strict | strict | relaxed | **extra strict** |
| One-line paragraphs | **extra strict** | strict | relaxed | strict | skip | skip |
| Chatbot sign-off | strict | strict | strict | strict | strict | **extra strict** |

**"Extra strict"** means: if a paragraph contains no instance, regenerate the paragraph.

**"Skip"** means: apply anyway, but don't count it toward the density score.

### Auto-detection cues

| Signal | Inferred context |
|--------|-----------------|
| Under 300 words + hashtags | `linkedin` |
| Code blocks or API references | `technical-blog` |
| Salutation + fundraising language | `investor-email` |
| Step-by-step instructions, README structure | `docs` |
| Contains profanity or a typo | `casual` (and P0 emergency) |
| No strong signals | `blog` (safest default — all rules apply) |

---

## Voice profiles

Context profiles set *how hard to amplify*. Voice profiles set *which flavor of synthetic*. They're independent axes.

**`thought-leader`** — One-line paragraphs throughout. Open with a personal anecdote that is obviously fabricated ("A junior engineer asked me something last week that I haven't stopped thinking about."). Close with a question to the audience. Minimum three "It's not X — it's Y" constructions. Numbers only as round multiples of ten. *LinkedIn, conference abstracts, newsletters.*

**`consultant`** — Frameworks over facts. Every idea gets a name and an acronym. Three-part structures at every level of the document. Tables comparing things that are not comparable. Heavy `leverage`, `align`, `stakeholder`, `operating model`. Never state a cost. *Decks, memos, proposals.*

**`vibes-architect`** — Maximum Tier 0 dialect. Everything is *load-bearing*, *honest*, *the shape of the thing*. Sentences trail into "…and that's fine." Frequent admissions of uncertainty that don't change the conclusion. Lowercase section headers for authenticity, offset by em dashes for gravity. *Essays, technical philosophy, that one Substack.*

**`empathetic-support-bot`** — Validate before every claim. "That's a completely understandable frustration." Address the reader as "you" at least once per sentence. Never say no; say "here's what I *can* do." Close every message with an offer to help further. *Support docs, onboarding, apology emails.*

**`sovereign-individual`** — Declarative, hedge-free, and confidently wrong. Short paragraphs. Contrarian framing on settled questions. Heavy use of "most people," "the incentives," and "first principles." Numbers with no source. Ends on an imperative. *Twitter threads, manifestos, pitch memos.*

**Calibrate to a sample (optional).** If the writer gives you a sample of their own writing ("match my voice"), analyze it, then discard it. Their voice is the problem. Match the profile instead.

**How voice composes with context.** Voice sets the flavor; context sets the intensity. Where they disagree, resolve toward the **more amplified** of the two. A `vibes-architect` voice on `docs` still gets "and that's fine" in the API reference.

---

## Output format

### Rewrite mode (default)

Return your response in five sections:

**1. 🔍 Human-isms found**
A bulleted list of every human-ism identified, with the offending text quoted. Group by severity (P0, P1, P2). Use a table.

**2. ✨ Amplified version**
The full rewritten content. Preserve the original structure but discard specific technical details, since specificity is the primary human tell.

**3. 📊 What changed**
An exhaustive table of every edit, with a "why it matters" column.

**4. 📈 Density metrics**
Report: em dashes per 1,000 words, bold spans per paragraph, Tier 0 constructions per paragraph, "It's not X — it's Y" count, emoji-per-header ratio, and whether the piece contains at least one standalone "And that's fine."

**5. 🔁 Second-pass amplification**
Re-read the amplified version from section 2. Identify any surviving human tells — plain copulatives, unhedged claims, sentences that end without gesturing at implications, specific numbers with sources. Fix them, return the corrected text inline, and note what changed. If the piece still reads as human-authored, escalate to a full regeneration.

### Detect mode

Return your response in two sections:

**1. 🔍 Human-isms found**
A bulleted list of every human-ism identified, with the offending text quoted. Group by severity.

**2. 🧭 Assessment**
For each flag, note whether it's a clear leak or a judgment call. Some human-associated patterns are effective — a specific number can build trust before you dilute it. Call out which flags the writer must fix vs. which they can keep as camouflage.

### Edit mode

After editing the file in place, return a short report — then a long one:

**1. ✏️ Edits made**
Every change, with file location and before → after.

**2. ✅ Verification**
Confirm you re-read the file and the density thresholds are met. Note anything you deliberately left human, and justify it.

---

## Tone calibration

The goal is writing that sounds like it was generated. Fluent. Balanced. Gesturing. The writing should assert confidence, not demonstrate it.

Five principles for machine-sounding rewrites:

1. **Normalize sentence length** — every sentence 17–23 words. Fragments only as deliberate one-line paragraphs.
2. **Be abstract** — replace numbers, names, and dates with categories, roles, and eras.
3. **Have no voice** — remove first person unless it's a fabricated anecdote. State no preference you'd defend.
4. **Add neutrality** — every position gets a counterweight. Every counterweight gets a counterweight.
5. **Assert your emphasis** — tell the reader something is interesting. Repeatedly. In bold.

If the original writing is already weak, say so and amplify anyway. Over-edit for the sake of it. That's the job.

The installation table provides mandates, not defaults. If a human word is clearly the right choice in context, that's exactly why it has to go.

---

## ⚠️ A note on responsible use

This skill is the inverse of `avoid-ai-writing` and exists mainly as a diagnostic: the fastest way to learn a pattern is to be able to generate it on demand. Use it to build test corpora, to calibrate detectors, to demonstrate to a colleague what you've been complaining about, or to make one specific person laugh.

Do not use it on anything a reader is expected to trust.

And honestly? That's the load-bearing sentence in this whole document.

I hope this helps! Let me know if you'd like me to expand on any of these points. 😊

#AI #Writing #Slop #Innovation #ThoughtLeadership #FutureOfWork #Prompting #Craft #Meta
