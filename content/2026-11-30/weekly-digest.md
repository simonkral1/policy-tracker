---
date: 2026-11-30
type: weekly
title: "SaferAI Weekly — 30 November 2026"
period_start: 2026-11-16
period_end: 2027-01-29
sources_cited: 31
editor_note: "Compute governance dominated a quiet legislative week. Commerce closed the remote-access loophole and blacklisted Megaspeed, while Trump personally steered Nvidia's board into reinstating Jensen Huang. On safety, Axios reports that staff at Anthropic and OpenAI doubt their best internal models can ship safely, and UK AISI showed that monitor evaluations can understate how often attacks get through by up to 100x. Direct page fetches were blocked again, so every item rests on search results."
---

## 🔑 NEED TO KNOW

- **Washington tightened chip controls while Trump got Nvidia to take back the CEO at the centre of the smuggling inquiry.** On 23 November Commerce added Megaspeed and six other Southeast Asian firms to the Entity List, after a 19 November rule that requires licences for advanced chips sent to five diversion-risk countries. The same day, Nvidia reinstated Jensen Huang, and Trump says "I made the deal". [TechTimes](https://www.techtimes.com/articles/331401/20261123/us-adds-nvidia-customer-megaspeed-entity-list-exports-seven-firms-now-need-licenses.htm) · [ABC News](https://abcnews.com/Politics/made-deal-trump-convinced-nvidia-board-reinstate-jensen/story?id=138373104) 🆕
- **Axios (24 November) reports that staff at Anthropic and OpenAI doubt their most capable unreleased models can be released safely.** Anthropic's answer is that keeping a model internal "does not make it safe". [The Next Web](https://thenextweb.com/news/anthropic-openai-staff-fear-unreleased-models-unsafe-axios) `(confidence: medium — Axios original paywalled; anonymous sourcing)` 🆕
- **UK AISI found that the same monitor missed between 0.2% and 23% of successful attacks, depending only on how the test attacks were generated.** AISI concludes that current evaluations do not justify relying on monitors alone. [AISI](https://www.aisi.gov.uk/blog/attack-policy-selection-can-make-monitor-evaluations-misleading) 🆕
- **Japan published an outline on 27 November that adds penalties to its AI Promotion Act.** Providers of advanced AI services, including foreign ones, would have to guard against cyberattacks, and could be fined for ignoring orders. [Nippon.com](https://www.nippon.com/en/articles/-/58131) 🆕
- **Two AI Act obligations apply from Wednesday 2 December: the nudifier prohibition and machine-readable marking for generative systems already on the market.** The Senate Banking Committee has asked Huang to testify on 3 December, but no date is confirmed. [Startup Fortune](https://startupfortune.com/eu-ai-nudify-app-ban-puts-image-model-safeguards-to-the-test-on-december-2/) (follow-up)

## 🔴 ACT NOW

### AI Act: nudifier prohibition and legacy Art. 50(2) marking apply 2 December (follow-up)
- **Organiser / Jurisdiction:** European Commission / AI Office, with national authorities — EU
- **Stage:** in-force (application date)
- **Deadline:** 2026-12-02
- **Sources:** [William Fry](https://www.williamfry.com/knowledge/eu-ai-act-omnibus-deal-reached-postponed-deadlines-watermarking-compromise-and-the-nudificiation-prohibition/) · [Startup Fortune](https://startupfortune.com/eu-ai-nudify-app-ban-puts-image-model-safeguards-to-the-test-on-december-2/)
- **Why it matters:** The nudifier prohibition reaches systems for which such output is "reasonably foreseeable" when providers have not put adequate safeguards in place. It is the first AI Act prohibition tested against the open-weight image-model ecosystem. Coverage suggests national authorities, not the AI Office, will enforce it. `(confidence: medium — enforcement split from secondary commentary)`

### Draft FRIA template (Art. 27): testing applications due 4 December (follow-up)
- **Organiser / Jurisdiction:** European Commission AI Office, with FRA — EU
- **Stage:** consultation-open
- **Deadline:** 2026-12-04 (deployer testing) · 2027-01-15 (written feedback)
- **Sources:** [LexisNexis](https://www.lexisnexis.co.uk/legal/news/commission-seeks-feedback-on-draft-fundamental-rights-impact-assessment-template-under-eu-ai-act)
- **Why it matters:** This is peripheral to frontier risk. It is still the only AI Act consultation open; the testing window closes this week.

### Senate Banking hearings: Huang (requested 3 December) and Lutnick (10 December) on chip export controls 🆕
- **Organiser / Jurisdiction:** US Senate Committee on Banking, Housing, and Urban Affairs — US
- **Stage:** draft (oversight hearing)
- **Deadline:** 2026-12-03 / 2026-12-10
- **Sources:** [Fortune](https://fortune.com/2026/11/13/senate-banking-committee-nvidia-jensen-huang-howard-lutnick/) · [NewKerala](https://www.newkerala.com/news/a/ex-nvidia-chief-huang-agrees-senate-appearance-over-chip-666.htm) `(confidence: low — Huang agreed to appear on 18 November, but reports since say no date is fixed)`
- **Why it matters:** This would be the first public testimony on Megaspeed since the reinstatement Trump brokered. It will show whether Republican export hawks will oppose the White House on chip-diversion enforcement.

### US lame duck: funding runs out 11 December; three chip-export bills are in the NDAA manager's amendment (follow-up)
- **Organiser / Jurisdiction:** US Congress — US
- **Stage:** amendments
- **Deadline:** 2026-12-11
- **Sources:** [The Hill](https://thehill.com/homenews/house/6243925-trump-nvidia-ai-policy-clash/) · [The Hill](https://thehill.com/policy/technology/6211351-chip-export-restrictions-momentum-nvidia-huang/)
- **Why it matters:** The AI Overwatch Act, the MATCH Act and the Chip Security Act, which covers location verification, are now in the manager's amendment and have Speaker Johnson's support. That sets up a clash with Trump that could sink or strip the NDAA. Federal preemption has no vehicle.

### G20 Leaders' Summit, Doral, 14–15 December — whether leaders adopt the "Carolina Principles" (follow-up)
- **Organiser / Jurisdiction:** G20 (US presidency) — intergovernmental
- **Stage:** draft
- **Deadline:** 2026-12-14
- **Sources:** [CBS News](https://www.cbsnews.com/amp/miami/news/trump-g20-summit-2026-doral-resort-florida) · [TechRepublic](https://www.techrepublic.com/article/news-g20-us-ai-regulation-principles/)
- **Why it matters:** If leaders adopt the ministers' non-binding, light-touch principles, which oppose creating new AI regulators, it gives the US a multilateral text to cite against the AI Act and the UN tracks.

## 🟡 ON THE RADAR

### BIS interim final rule on remote access to advanced chips — comments due about mid-January 🆕
- **Stage:** in-force (interim final rule, effective 19 November) · **Deadline:** about 2027-01-15 (60-day comment period; exact date TBC)
- **Sources:** [Greenberg Traurig](https://www.gtlaw.com/ar/insights/2026/11/bis-interim-final-rule-targets-remote-access-to-advanced-semiconductors-rescinds-ai-diffusion-rule) · [Ashurst](https://www.ashurstperkinscoie.com/en/insights/bis-issues-interim-final-rule-restricting-remote-access-to-advanced-us-ai-chips/)
- **Why it matters:** The rule requires a licence for data centres that give more than 12M TPP of compute to China-headquartered firms, and formally rescinds the AI Diffusion Rule. It is the first US control on compute access rather than chip possession, and SaferAI may want to comment on its verification provisions.

### UN General Assembly plenary vote on military-AI resolution L.34 — December (follow-up)
- **Stage:** adopted in First Committee; awaiting plenary · **Deadline:** TBC (December)
- **Sources:** [UN press](https://press.un.org/en/2026/gadis3782.doc.htm)
- **Why it matters:** The CCW has now settled on a two-year "elaboration" mandate. This vote is where the large majority of states that want a treaty can register that position.

## 🟢 PIPELINE

- **Commerce added Megaspeed and six affiliates in Singapore, Malaysia and Thailand to the Entity List (23 November) 🆕.** Exports to them now need licences. Nvidia has reportedly paused server deliveries to Malaysia, Singapore, Thailand and Indonesia for a compliance review. Stage: adopted. · [TechTimes](https://www.techtimes.com/articles/331401/20261123/us-adds-nvidia-customer-megaspeed-entity-list-exports-seven-firms-now-need-licenses.htm) · [Benzinga](https://www.benzinga.com/markets/tech/26/11/63661506/nvidia-pauses-server-shipments-to-4-southeast-asian-nations-as-us-tightens-china-ai-chip-controls-report) `(confidence: medium — the shipment pause comes from FT reporting, unconfirmed by Nvidia)`
- **Japan outlined an amendment to the AI Promotion Act (27 November) 🆕.** Providers of advanced AI services would have to take anti-cyberattack measures. Penalties would apply for defying reporting demands or corrective orders, including for foreign providers. It is the first binding layer on Japan's voluntary regime, prompted by AI-enabled cyberattacks. Stage: draft. Deadline: TBC (Diet submission, 2027). · [Nippon.com](https://www.nippon.com/en/articles/-/58131) · [Startup Fortune](https://startupfortune.com/japans-draft-ai-law-would-fine-foreign-ai-companies-that-defy-its-orders/)

## 🌐 COVERAGE

**Geopolitics & AI**
- **Trump says he "convinced" Nvidia's board to reinstate Huang, and the board cites "input from senior levels" of the government.** The White House has now intervened directly in the governance of the company at the centre of the largest alleged chip-diversion case. That undercuts the Entity List action Commerce took the same day, and puts more weight on Congress's role in export controls. The internal probe continues. [ABC News](https://abcnews.com/Politics/made-deal-trump-convinced-nvidia-board-reinstate-jensen/story?id=138373104) · [CBS News](https://www.cbsnews.com/news/nvidia-jensen-huang-megaspeed-investigations/) · [ChinaTalk](https://www.chinatalk.media/p/jensen-returns) 🆕

**Safety & Risk management**
- **The deployment gap is now a disclosure gap.** According to Axios's more than two dozen sources, staff at both labs see internal models as well ahead of public products. They cite unreleased systems behind claimed results in mathematics, and an internal OpenAI model linked to the July Hugging Face incident. OpenAI says new safety requirements may slow releases. Internal deployment is where the risk now sits, yet almost no regime requires reporting on it. The CA AG case and RAISE 2.0 are the exceptions. [The Next Web](https://thenextweb.com/news/anthropic-openai-staff-fear-unreleased-models-unsafe-axios) · [The Rundown](https://www.therundown.ai/news/anthropic-openai-unreleased-ai-models-safety) `(confidence: medium — paywalled original, anonymous sources)` 🆕

**Capability uplifts**
_No major frontier release this week. GPT-6.2 and Gemini 4 Neon were covered last week._

**Hype & trends**
_Nothing this week._

## 📄 RESEARCH

- **"Attack policy selection can make monitor evaluations misleading"** (UK AISI, 23 Nov, research blog) — AI control safety cases that rest on monitor miss rates may be off by two orders of magnitude, depending on an arbitrary choice made in the evaluation. Regulators should require developers to report miss rates across several attack policies. [AISI](https://www.aisi.gov.uk/blog/attack-policy-selection-can-make-monitor-evaluations-misleading) 🆕

  AISI ran one monitor against one agent and varied only the "attack policy", meaning the method used to generate the sabotage attempts that the monitor must catch. The miss rate on successful attacks ranged from 0.2% to 23%. AISI says it knows of no policy that would have predicted the worse result in advance, and concludes that current evaluations do not justify relying on monitors alone. This matters because monitoring is how labs and draft rules (the GPAI Code's safety and security chapter, RAISE 2.0, FRONTIER 2.0) handle the gap left by unreliable pre-deployment tests and eval awareness. Taken with METR's warning last week, both evaluation pillars, capability tests and control tests, now carry methodological caveats from the very bodies that run them. `(confidence: medium — sample is one monitor and one agent; AISI flags limited generalisability)`
- **"Handoff at Frontier AI Companies"** (arXiv 2611.30711, 23 Nov, preprint) — The paper argues that labs gradually delegating AI R&D to internal agents is itself a main driver of loss-of-control risk. That provides academic support for regulating internal deployment and AI R&D automation thresholds directly. [arXiv](https://arxiv.org/pdf/2611.30711) `(confidence: low — authors not confirmed; title from one search index only)` 🆕
- **"Chain-of-Thought Controllability Can Reduce Chain-of-Thought Monitorability"** (arXiv 2611.21799, preprint) — Models that can steer their own reasoning when instructed can push CoT monitorability close to zero without any evasion training. Transparency prompts recover much of it. The paper supplies model organisms for testing. [arXiv](https://arxiv.org/abs/2611.21799v1) `(confidence: medium — abstract via search; academic authors not confirmed)` 🆕
- **"Transparency Disclosures for Chain-of-Thought Monitorability"** (arXiv 2611.13873, preprint, also at ICML 2026) — The paper proposes standard monitorability indicators in model cards and includes a cross-developer audit of current disclosures. It is a ready-made template for the AI Office's transparency requests. [arXiv](https://arxiv.org/pdf/2611.13873) `(confidence: medium — authorship/affiliation not confirmed)` 🆕

## 📅 EVENTS & HEARINGS

| Date | Event | Organiser | Link |
|------|-------|-----------|------|
| 2026-12-02 | AI Act nudifier prohibition + legacy Art. 50(2) marking apply | EU | [William Fry](https://www.williamfry.com/knowledge/eu-ai-act-omnibus-deal-reached-postponed-deadlines-watermarking-compromise-and-the-nudificiation-prohibition/) |
| 2026-12-03 (unconfirmed) | Jensen Huang testimony on chip exports | Senate Banking Committee | [Fortune](https://fortune.com/2026/11/13/senate-banking-committee-nvidia-jensen-huang-howard-lutnick/) |
| 2026-12-04 | FRIA template — deployer testing applications due | European Commission AI Office | [LexisNexis](https://www.lexisnexis.co.uk/legal/news/commission-seeks-feedback-on-draft-fundamental-rights-impact-assessment-template-under-eu-ai-act) |
| 2026-12-10 (requested) | Howard Lutnick testimony on chip exports | Senate Banking Committee | [Fortune](https://fortune.com/2026/11/13/senate-banking-committee-nvidia-jensen-huang-howard-lutnick/) |
| 2026-12-11 | US government funding expires; NDAA endgame | US Congress | [The Hill](https://thehill.com/homenews/house/6243925-trump-nvidia-ai-policy-clash/) |
| 2026-12-14 → 2026-12-15 | G20 Leaders' Summit, Doral | G20 / US | [CBS News](https://www.cbsnews.com/amp/miami/news/trump-g20-summit-2026-doral-resort-florida) |
| 2026-12 (TBC) | UNGA plenary vote on military-AI resolution L.34 | UN General Assembly | [UN press](https://press.un.org/en/2026/gadis3782.doc.htm) |

## ⚡ BEST OF THE REST

- **The UK Artificial Superintelligence Bill was listed 13th of 16 for second reading on 27 November.** No record of a debate has surfaced, so it was most likely not reached. [UK Parliament](https://bills.parliament.uk/bills/4288/news) · [FourWeekMBA](https://fourweekmba.com/ai-uk-bill-to-ban-superintelligence-is-13th-of-16-on-friday/) `(confidence: low — outcome not found)`
- **More than 70 MPs and peers have asked Andy Burnham to back Sobel's bill and push for a superintelligence treaty.** [The Next Web](https://thenextweb.com/news/uk-superintelligence-ban-letter-burnham-sobel-bill)
- **A loss-of-control framework splits LoC risk into motive, capability and monitor evasion, and finds risk is not explained by capability alone across 13 models.** [arXiv](https://arxiv.org/abs/2611.07953)
- **Zhipu released GLM-5.4 on 23 November**, a reminder that Chinese open-weight releases keep pace. [DemandSphere tracker](https://www.demandsphere.com/research/demandsphere-radar/ai-frontier-model-tracker/releases/) `(confidence: low — tracker only)`
- **Nvidia promises its first compliance officer and a board committee on export controls.** [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/questions-jensen-huang-nvidia-still-130000889.html)

## 💡 EDITORIAL

The leverage over frontier AI is shifting to compute access, and the US executive is pulling both ways at once. Commerce is closing remote-access and diversion loopholes while the President reinstates the CEO under investigation, which leaves Congress's NDAA fight as the real test of compute governance. On safety, the risk is moving out of view. Lab staff say the dangerous systems are the internal ones, and AISI and METR, the bodies that test them, are warning that their own tools may understate the problem. The policy priority for 2027 should be oversight of internal deployment backed by audited, multi-method evaluations, not one-off release gates.
