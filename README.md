# ICP Builder & Lead Fit Scorer

A repeatable way to define your **Ideal Customer Profile (ICP)** and score any lead against it — with a clear **GO / NOT YET / NO-GO** verdict instead of a vague "this could work."

**Companion repos:** [positioning-messaging-gem](https://github.com/zSofisticated/positioning-messaging-gem) · [cold-outreach-personalizer](https://github.com/zSofisticated/cold-outreach-personalizer) · [value-proposition-gem](https://github.com/zSofisticated/value-proposition-gem)

---

## Why it exists

The biggest waste of time in go-to-market work isn't outreach — it's chasing leads that were never a fit. Most ICP documents are so generic ("mid-market B2B companies") that they can't say yes or no to a real account. This tool forces specificity when you build the ICP, then applies it the same way every time a new lead comes up.

## How it works

**1. Build the ICP** — an interview, one question at a time, that rejects vague answers:
- **Company profile** — industry, size range, growth stage
- **Buyer persona** — who decides, who influences
- **Trigger conditions** — what makes an account in-market *right now* (funding, hiring, leadership change)
- **Disqualifiers** — what rules an account out even if everything else matches
- **Proof point** — a real past deal that fits the profile

**2. Score any lead**
- **Fit (0–10)** — how closely it matches the profile, line by line
- **Intent (0–10)** — the specific timing signal found, or a plain "no signal found"
- **Verdict** — GO / NOT YET / NO-GO, with reasoning
- **If GO** — the best channel and opening angle for first contact, plus action items

It never invents signals: if information is missing, it says so and asks.

## Files

| File | What it is |
|---|---|
| [`icp-builder-lead-fit-scorer-gem.md`](./icp-builder-lead-fit-scorer-gem.md) | The system prompt — paste into a Gemini Gem, a Claude Project or a custom GPT |
| [`icp-sample-input.md`](./icp-sample-input.md) | Example ICP answers and a lead to score |
| [`icp-sample-output.md`](./icp-sample-output.md) | The full output: ICP summary, Fit and Intent scores, verdict, first-touch plan |

## Quick start

1. Open [`icp-builder-lead-fit-scorer-gem.md`](./icp-builder-lead-fit-scorer-gem.md).
2. Copy everything inside the code block under **System Prompt**.
3. Paste it as the instructions of a new Gemini Gem, Claude Project or custom GPT.
4. Build your ICP once, then paste in any company or lead to score.

## Use them together

1. **[Positioning & Messaging Gem](https://github.com/zSofisticated/positioning-messaging-gem)** — defines *what* you say
2. **ICP Gem (this repo)** — defines *who* is worth pursuing
3. **[Value Proposition Builder](https://github.com/zSofisticated/value-proposition-gem)** — what each buyer and partner gets, in numbers
4. **[Cold Outreach Personalizer](https://github.com/zSofisticated/cold-outreach-personalizer)** — writes first lines, but only for GO leads

---

## About

A personal learning project by **Zsofia Raffa**, a B2B marketing and AI practitioner with 15+ years of experience across EMEA.
[zsofisticated.com](https://zsofisticated.com) · [LinkedIn](https://www.linkedin.com/in/zsofia-raffa)

> Personal project. Not a commercial service and not affiliated with, or endorsed by, my employer. Sample companies and people are fictional. Do not enter confidential or personal data into any AI tool unless your organisation's policy allows it.

*License: MIT. Free to fork, adapt and use. Provided as-is, without warranty.*
