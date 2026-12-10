# Sample audit: a SaaS help center through the eyes of its AI agent

!!! note "About this sample"
    This is a demonstration audit of a **public** help center of a customer-support SaaS platform, done in December 2026 without the company's involvement. Product and company names are removed. A paid audit follows the same format, on your help center and with your goals.

## Summary: strong structure, but the AI gets conflicting and broken answers

**Scope:** home page and collections, one feature collection (21 articles), 3 articles read in full, the AI export ("Copy for LLM" → Markdown), the llms.txt file, and 2 live questions to the platform's own AI agent.

| AI-readiness score | Critical issues | Main cause of wrong answers |
| --- | --- | --- |
| **6 / 10** today → 8 / 10 after fixes | **3** | **2 contradictions** inside one FAQ |

The structure is strong — task-based titles, numbered steps, helpful page endings. The weak spot is what the AI agent receives: contradictions, dates and images lost or broken in the export, and one feature called by two names.

## Top 3 issues

1. **The FAQ contradicts itself — and the AI agent hides it.** One answer says a permission is "on by default for all teammates"; the troubleshooting section of the same FAQ says each teammate needs it "enabled individually". Asked directly, the AI agent confidently gave one version and never mentioned the other.
2. **Images in the AI export expire within an hour.** The export includes 30 screenshot links, but 29 are temporary signed URLs that expired about an hour after copying. Any AI tool that stores this text keeps dead links. All 30 also have empty alt text.
3. **Freshness is lost on the way to the AI.** Readers see an author and "Updated today"; the AI export drops both. The date is also relative — and several unrelated articles all showed "Updated today" on the same day, which suggests automatic bulk updates rather than real changes.

## AI test log

| # | Question asked to the platform's AI agent | What it answered | What the help center says | Verdict |
| --- | --- | --- | --- | --- |
| 1 | Is the access permission on by default for all teammates, or does each teammate need it enabled individually? | "On by default for all teammates with a full seat or lite seat." | Two articles: on by default. Troubleshooting: must be enabled individually. | ❌ Picked one version silently. A customer coming from Troubleshooting gets the opposite answer. |
| 2 | Can the feature edit workflows? | Can edit the message or settings of an existing step, but can't create workflows, change triggers or add steps. | One section: "can't modify workflows". Another: "can edit the message or settings of an existing workflow step". | ⚠️ Accurate answer, but the conflict stays in the docs. A person reading the FAQ directly gets the wrong one. |

**What this shows:** the bot's answers sound confident either way. The problem is invisible in the chat — it only shows up when you read the help center itself.

## Findings: 3 issues make the AI answer wrong; 10 more weaken answers or navigation

| # | Where | Problem and what the AI does | Rule broken | Priority | Fix |
| --- | --- | --- | --- | --- | --- |
| 1 | FAQ | "On by default" vs "enabled individually" — the AI picks one silently | Contradiction between sections | 🔴 High | Confirm the current behaviour, keep one answer, link to it |
| 2 | FAQ | "Can't modify workflows" vs "can edit a workflow step" | Contradiction between sections | 🔴 High | Write one clear boundary: what it can and can't change |
| 3 | Long how-to | 29 of 30 image links in the AI export expire in ~1 hour | Meaning depends on images | 🔴 High | Export permanent image URLs |
| 4 | Long how-to | All 30 images have empty alt text — the AI gets links, no words | Meaning depends on images | 🟡 Medium | Add one-line alt text to each screenshot |
| 5 | Long how-to | "Could not display content" twice in the export | Embedded media not converted | 🟡 Medium | Describe embedded media in text |
| 6 | Long how-to | ~400 lines, six topics in one article | Article scope too wide | 🟡 Medium | Split drafts/versions and collaboration into own articles |
| 7 | Feature collection | Same feature, two names across titles | Inconsistent terminology | 🟡 Medium | Pick one name and apply it everywhere |
| 8 | Feature collection | "Getting started" is 17th, after FAQs and billing | Entry point hard to find | 🟡 Medium | Move "Getting started" to position 1–2 |
| 9 | FAQ | Questions are bold "###" text, not headings — 40+ answers merge into one block | Headings don't structure the page | 🟡 Medium | Make each question a real H3 |
| 10 | FAQ | Capabilities listed twice, pricing answered twice | Duplicated facts | 🟡 Medium | Keep one place per fact and link to it |
| 11 | Short how-to | Author and date on the page, missing in the export; date is relative | No update date for AI | 🟡 Medium | Add "Last updated: YYYY-MM-DD" to the export |
| 12 | Short how-to | Answer doesn't restate the question: "Only if you set it up that way." | Answer not self-contained | 🟡 Medium | Restate the question inside the answer |
| 13 | llms.txt | All languages in one file, Portuguese first | AI map not language-specific | 🟡 Medium | Split llms.txt by language, English first |
| 14 | Home page | Community and Academy listed among documentation | Mixed content types | ⚪ Low | Move them to a separate "Learn & connect" block |
| 15 | Short how-to | Title and sections all H1 in the export | Heading levels flattened | ⚪ Low | Keep H1 for the title, H2/H3 for sections |
| 16 | Long how-to | 4 anchor links lead nowhere in the export | Broken internal links | ⚪ Low | Refer to sections by name |
| 17 | FAQ | Marketing-style answers with no specifics | Answer without facts | ⚪ Low | Replace with concrete facts or remove |

## What's working well

- **Collections match the platform's own best-practice structure:** Overview → Getting started → features → Integrations → Security.
- **Task-based titles** that start with a verb ("Manage…", "Use… for…", "How to…").
- **Numbered steps** under their own headings, with Note / Tip / Important labels.
- **Text that works without images:** "Click Preview in the top right corner" — no "see below".
- **Video summarised in text,** so an AI gets the point without watching.
- **Helpful page endings:** "Did this answer your question?", Related articles, a route to the community.
- **An llms.txt file** exists — a map of the help center for AI tools.

## Action plan

1. **Resolve the two FAQ contradictions** and add a rule: one place per fact, everything else links to it. *(High impact, low effort)*
2. **Fix the AI export:** permanent image URLs, alt text, absolute "Last updated" dates. *(High impact, needs a developer)*
3. **One name per feature** across titles and text. *(Medium impact, low effort)*
4. **Make FAQ questions real headings** so each answer stands on its own. *(Medium impact, low effort)*
5. **Split the 400-line article** and move "Getting started" to the top of its collection. *(Medium impact, medium effort)*

## How this audit was done

Each page was checked against a five-part rubric — structure, coverage, findability, consistency, AI readiness — then compared with what the AI actually receives: the Markdown export, llms.txt, and live answers from the platform's AI agent.

---

**Anna Zagorskikh** — technical writer and documentation architect. I audit and fix help centers so customers and AI agents get the same right answer.
Want this for your help center? [Email me](mailto:docsthatwork@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anna-zagorskikh/)
