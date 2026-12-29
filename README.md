<div align="center">

# 🧠 AI Agent Prompt Library — Operations

**Production prompts with guardrails, evaluation & human-in-the-loop**

![Prompts](https://img.shields.io/badge/Prompt_Engineering-412991?style=for-the-badge&logo=openai&logoColor=white) ![Agents](https://img.shields.io/badge/AI_Agents-E4405F?style=for-the-badge) ![Ops](https://img.shields.io/badge/Service_Operations-0E7C7B?style=for-the-badge)

</div>

## 📚 Prompt packs
| Pack | Agent job | Output |
|---|---|---|
| Queue triage | Rank work by SLA risk | Priority list + reason |
| Denial summarizer | Cluster denial reasons | Root-cause buckets |
| QA copilot | Check notes vs checklist | Pass/fail + evidence |
| KPI digest | Narrate dashboard deltas | Leadership brief |
| Appeal drafter | Draft appeal from facts | Review-ready letter |
| Meeting actions | Extract owners/dates | Action tracker |

## 🧩 Prompt anatomy (every prompt in this library)
```text
ROLE: You are a healthcare operations analyst.
TASK: <single, bounded job>
INPUT: <de-identified data only — no PHI, no personal details>
RULES: Cite evidence from input; say "insufficient data" instead of guessing;
       never invent payer policy, codes, or dates.
OUTPUT: <exact schema — table/JSON with named fields>
ESCALATE: If confidence < threshold or data conflicts → route to human.
```

## 🛡️ Safety & evaluation
- Golden-set test cases per prompt (input → expected output)
- Score: accuracy, format compliance, hallucination rate, reviewer edits
- Version prompts like code; changelog every change
- Human approves anything client-facing

## 🔁 SKILL.md pattern
Each pack ships as a reusable skill: `name, description, triggers, workflow, guardrails, output schema, examples` — drop it into your agent framework of choice.

---
*By [Solomon Das](https://github.com/dassolomon4896) · [Portfolio](https://solomondas.pages.dev)*
