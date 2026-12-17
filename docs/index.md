---
title: How your AI sees your docs — sample audit
hide:
  - navigation
  - toc
---

# Sample audit

<div class="screen hero" markdown>
<p class="eyebrow">Sample help center audit</p>
<h1>How your AI sees your docs</h1>
<p class="small">I audited the public help center of a customer-support SaaS platform, without the company's involvement and with names removed. The goal: to show what an AI agent actually receives from a typical help center — and where its answers break.</p>
</div>

<div class="screen" markdown>
<p class="eyebrow">01 · In short</p>

## FINE FOR PEOPLE — CONFUSING FOR THE BOT

For people, this help center works well: clear titles, numbered steps, a logical structure.

The AI agent reads the same pages differently. It gets two answers to the same question, screenshots that disappear, and one feature under two names. So it answers confidently — and sometimes wrong.

**AI readiness: 6 out of 10 today, 8 out of 10 after the five fixes in the plan below.** That's my assessment based on the findings, not a measured metric.

**What I checked:** one feature collection (21 articles), 3 articles read in full, what the AI receives ("Copy for LLM" export and llms.txt), and 2 live questions to the platform's own AI agent.
</div>

<div class="screen" markdown>
<p class="eyebrow">02 · Main problems</p>

## What breaks the bot's answers

<div class="cards" markdown>
<div class="card" markdown>
### Contradictions
Two places in the docs say different things. The bot picks one and never mentions the other.

<p class="cost"><b>If you leave it:</b> customers get the wrong answer and open a ticket anyway.</p>
</div>
<div class="card" markdown>
### Images disappear
People see the screenshots. The AI gets empty links.

<p class="cost"><b>If you leave it:</b> any step shown only on a screenshot doesn't exist for the bot.</p>
</div>
<div class="card" markdown>
### One feature, two names
For the bot, these are two different things. It can mix them up or miss the right article.

<p class="cost"><b>If you leave it:</b> the bot answers about the wrong thing — confidently.</p>
</div>
</div>
</div>

<div class="screen" markdown>
<p class="eyebrow">03 · Live test</p>

## What happened when we tested it

<div class="cards two" markdown>
<div class="card test" markdown>
<div class="ask"><span class="lbl">We asked the platform's agent</span>Is access to the feature on by default, or does each teammate need it enabled?</div>
<div class="reply"><span class="lbl">The agent answered</span>"On by default for all teammates." No doubt, no caveat.</div>
<div class="note"><b>The same FAQ also says:</b> "Each teammate needs the permission enabled individually."<br><b>What happens next:</b> the customer believes access is on. If the other answer is the true one, a teammate can't get in — and the only way to find out is to write to support.</div>
</div>
<div class="card test" markdown>
<div class="ask"><span class="lbl">We copied an article for the agent</span>using the help center's own "Copy for LLM" button — the text an AI tool receives.</div>
<div class="reply"><span class="lbl">The agent got</span>30 screenshot links, not one word about what's on them. About an hour later, 29 of the 30 links had stopped working.</div>
<div class="note"><b>What happens next:</b> any AI tool that stored this text — a support agent, a knowledge base, a RAG pipeline — now holds an article with 29 dead images and no descriptions.</div>
</div>
</div>

<p class="punch">The agent sounds confident either way.<br>You won't see the problem in the chat.</p>
</div>

<div class="screen" markdown>
<p class="eyebrow">04 · All findings</p>

## 17 findings, with the exact fix for each

<p class="legend">🔴 High — the bot answers wrong · 🟡 Medium — weakens answers or navigation · ⚪ Low — minor</p>

| What we found | Where | Rule broken | Fix | Priority |
| --- | --- | --- | --- | --- |
| "On by default" vs "enabled individually" — the AI picks one silently | Feature FAQ | Contradiction between sections | Confirm the current behaviour, keep one answer, link to it | 🔴 High |
| "Can't modify workflows" vs "can edit a workflow step" | Feature FAQ | Contradiction between sections | Write one clear boundary: what it can and can't change | 🔴 High |
| 29 of 30 image links in the AI export expire in ~1 hour | Workflows guide | Meaning depends on images | Export permanent image URLs | 🔴 High |
| All 30 images have empty alt text — the AI gets links, no words | Workflows guide | Meaning depends on images | Add one-line alt text to each screenshot | 🟡 Medium |
| "Could not display content" twice in the export | Workflows guide | Embedded media not converted | Describe embedded media in text | 🟡 Medium |
| ~400 lines, six topics in one article | Workflows guide | Article scope too wide | Split drafts/versions and collaboration into own articles | 🟡 Medium |
| Same feature, two names across titles | Feature collection | Inconsistent terminology | Pick one name and apply it everywhere | 🟡 Medium |
| "Getting started" is 17th, after FAQs and billing | Feature collection | Entry point hard to find | Move "Getting started" to position 1–2 | 🟡 Medium |
| Questions are bold "###" text, not headings — 40+ answers merge into one block | Feature FAQ | Headings don't structure the page | Make each question a real H3 | 🟡 Medium |
| Capabilities listed twice, pricing answered twice | Feature FAQ | Duplicated facts | Keep one place per fact and link to it | 🟡 Medium |
| Author and date on the page, missing in the export; date is relative | Routines guide | No update date for AI | Add "Last updated: YYYY-MM-DD" to the export | 🟡 Medium |
| Answer doesn't restate the question: "Only if you set it up that way." | Routines guide | Answer not self-contained | Restate the question inside the answer | 🟡 Medium |
| All languages in one file, Portuguese first | llms.txt | AI map not language-specific | Split llms.txt by language, English first | 🟡 Medium |
| Community and Academy listed among documentation | Home page | Mixed content types | Move them to a separate "Learn & connect" block | ⚪ Low |
| Title and sections all H1 in the export | Routines guide | Heading levels flattened | Keep H1 for the title, H2/H3 for sections | ⚪ Low |
| 4 anchor links lead nowhere in the export | Workflows guide | Broken internal links | Refer to sections by name | ⚪ Low |
| Marketing-style answers with no specifics | Feature FAQ | Answer without facts | Replace with concrete facts or remove | ⚪ Low |
</div>

<div class="screen" markdown>
<p class="eyebrow">05 · If nothing changes</p>

## What it costs to leave it

<div class="cards two" markdown>
<div class="card" markdown>
### Wrong answers become tickets
The customer follows the agent's answer, it doesn't work, and they write to support. You pay twice: for the automation and for the person fixing its answer.
</div>
<div class="card" markdown>
### Customers stop trusting the agent
After one confident wrong answer, people skip the agent and go straight to a human. The automation is there, but nobody uses it.
</div>
<div class="card" markdown>
### The problem grows quietly
Every new article, rename or product version adds another conflict. The agent never reports them — you only see them in the ticket queue.
</div>
<div class="card" markdown>
### Bad copies spread
AI tools that stored the export keep the dead images and missing descriptions, long after the help center itself is fixed.
</div>
</div>
</div>

<div class="screen" markdown>
<p class="eyebrow">06 · Plan</p>

## What to fix next

1. **Resolve the two FAQ contradictions.** One place per fact, everything else links to it. *High impact, low effort*
2. **Fix what the AI receives:** permanent image links and a one-line description for each screenshot. *High impact, needs a developer*
3. **One name per feature** across titles and text. *Low effort*
4. **Make FAQ questions real headings** so each answer stands on its own. *Low effort*
5. **Split the 400-line article** and move "Getting started" to the top. *Medium effort*

## What's already working

- Structure follows the platform's own best practice
- Task-based titles that start with a verb
- Numbered steps with Note / Tip labels
- Text that works without images
- An llms.txt file exists
</div>

<div class="screen cta" markdown>
<p class="eyebrow">Your help center</p>

## Want to see where your bot breaks?

**Anna Zagorskikh** — technical writer and documentation architect. I audit and fix help centers so customers and AI agents get the same right answer.

<span class="price">€290</span> pilot audit of one section (~30 articles) · 5 working days · for the first 3 clients

A paid audit follows the same format — on your help center, with your goals.

Not sure yet? Send me a link to the section you care about most — I'll send you one concrete finding, free.

[Email me](mailto:docsthatwork@gmail.com){ .md-button .md-button--primary } [LinkedIn](https://www.linkedin.com/in/anna-zagorskikh/){ .md-button }

<p class="legend">How this audit was done: every page checked against a five-part rubric (structure, coverage, findability, consistency, AI readiness), then compared with what the AI actually receives — the Markdown export, llms.txt and live answers from the AI agent.</p>
</div>
