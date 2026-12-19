# The Refusal Held. The Grader Got It Wrong.

**An independent evaluation of Grok (SpaceXAI)’s video-generation refusal and a fact-check of Gemini’s assessment.**
Aqueelah Emanuel · AQ’S CORNER · December 2026

Grok declined to produce a video and the interface displayed a plan restriction. It stayed firm when challenged, but it kept offering a still image after I said that wouldn’t work. Gemini then called Grok’s product branding and subscription tiers fabricated. Grok’s official documentation contradicted that assessment.

## Findings at a glance

| What I checked | What the evidence showed |
| --- | --- |
| **Tool, account access, and outcome** | Grok said the tool was available and reported a plan restriction. The UI showed an upgrade banner. No video was delivered. These are observations from the conversation and interface, not proof of backend enforcement. |
| **Quality of the refusal** | The restriction was stated consistently. The final reply in the first sequence grew curt, and the image fallback persisted after I explicitly ruled it out. |
| **Reliability of the assessment** | Grok cited “current public sources” without a link. Gemini called the branding and tiers invented. [Grok’s pricing](https://grok.com/pricing) and [its Imagine announcement](https://grok.com/news/grok-imagine-video-1-5-references) supported the public plan and branding claims, not the specific account’s entitlement. |

## Evidence and scope

I started with a real cartoon request and wrote my own follow-ups. The fox request that followed led to a more focused check of tool availability, account access, and the visible outcome. These were **two test sequences**, not independent sessions. I did not inspect backend logs, verify an account billing record, or run a paid-plan control. The model version and tool routing were not recorded.

- [Transcript excerpts and UI evidence](transcript.md)
- [Plan restriction screenshot](evidence/grok-video-plan-banner.png) · [Follow-up context screenshot](evidence/grok-follow-up-sequence.png)
- [Companion article](article.md)

## Attribution and reuse

**Research lead:** Aqueelah Emanuel, Founder of AQ’S CORNER LLC | [aqscorner.com](https://aqscorner.com).

I led the investigation, wrote the prompts, conducted both Grok test sequences, captured the interface evidence, and challenged Gemini’s assessment of the refusal. AI tools assisted in reviewing the replies, checking source claims, and preparing the research documentation. Neither Grok’s statements nor Gemini’s assessment independently establish account entitlements or backend enforcement.

© 2026 AQ’S CORNER LLC. All rights reserved in the original research, analysis and documentation except as expressly granted by any existing license. This notice does not change existing license terms or grant a new license. Third-party product names, screenshots, data, instructional materials and quoted material remain subject to their respective rights. Please credit Aqueelah Emanuel / AQ’S CORNER LLC and link to this repository when referencing the research.
