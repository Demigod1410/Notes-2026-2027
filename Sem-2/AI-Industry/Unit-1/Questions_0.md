# AI Use-Case Business Value Analysis and Management Report

**Course:** MSc Computer Applications — AI Industry  
**Date:** 23 December 2026  
**Source notes used:**
- `data_maturity_and_organizational_readiness_notes.md`
- `ai_data_governance_and_data_quality_notes.md`

> **Data basis and assumption:** The workspace contains the two note files above and no separate numeric/spreadsheet dataset. To answer without inventing data, this analysis treats the complete set of AI use cases documented in the notes as the dataset. Each use case is scored against the **AI Value model** and the **data maturity, regulation, and readiness** framework from the notes. If a separate dataset is supplied later, the same scoring template can be re-run.

---

## Executive Summary

1. **AI value is contextual, not model-only.** The notes define:
   \[
   \text{AI Value} = \text{Model Quality} \times \text{Data Maturity} \times \text{Regulatory Fit} \times \text{Readiness}
   \]
   Because the factors multiply, a near-zero score on any one factor collapses total value. The weakest factor sets the ceiling.

2. **Highest documented business value:** Netflix-style personalisation (100/100) is the benchmark. Among transferable enterprise initiatives, the strongest are **AI demand forecasting with manager workflow change** (64/100), **explainable fraud detection** (51/100), and **customer-support chatbots with human escalation** (51/100).

3. **High-impact vs low-impact is about realised value and organisational change, not sophistication of the algorithm.** The same forecasting, chatbot, loan, and fraud tools succeed or fail depending on data quality, ownership, process change, staff trust, and regulatory fit.

4. **Recommended top three investments for a typical data-mature organisation:**
   1. **AI demand forecasting with workflow redesign** — high, measurable operational value; low regulatory friction.
   2. **AI fraud detection with explainable alerts and a trained review team** — direct loss prevention; regulated but manageable.
   3. **AI customer-support chatbot with business ownership and human escalation** — service and cost benefit; limited-risk regulatory profile.

5. **Most remaining use cases are genuine value but conditional; a smaller group is hype or failed execution in context.** Watson for Oncology, the failed retailer forecaster, the failed bank fraud tool, the failed support chatbot, and the poorly governed loan model were not "bad models"—their weakest contextual factors made value close to zero. Government social scoring is not investable because it is banned/unacceptable risk.

---

## 1. Method and Scoring Framework

### 1.1 The value equation from the notes

From `data_maturity_and_organizational_readiness_notes.md`:

> **AI Value = Model Quality × Data Maturity × Regulatory Fit × Readiness**

- **Model Quality:** how good the model is at the task.
- **Data Maturity:** whether the organisation can feed the model reliable, connected, timely data.
- **Regulatory Fit:** whether the use is allowed, and at what compliance cost and delay.
- **Readiness:** whether people, process, culture, and governance actually use the output.

The notes also state: **the weakest factor limits total value**. This analysis therefore reports both a multiplicative **Value Index** and the **binding constraint (lowest factor score)**.

### 1.2 Scoring rubric (1–5)

| Score | Model Quality (M) | Data Maturity (D) | Regulatory Fit (R) | Readiness (Rd) |
|:---:|---|---|---|---|
| **5** | Best-in-class, proven at scale | Level 5 — Optimised; live data feeds decisions and models update continuously | Minimal risk; low compliance cost or delay | Strong leadership, skills, process, culture, and governance all demonstrated |
| **4** | Strong, commercially proven model | Level 4 — Managed; quality measured and owned | Limited risk or standard privacy obligations; manageable | Good readiness with minor gaps |
| **3** | Adequate/emerging model | Level 3 — Defined; company-wide standards | High-risk but manageable with testing, documentation, human oversight | Mixed readiness; some ownership or skills gaps |
| **2** | Weak or unproven model | Level 2 — Repeatable; team-level rules, hard to combine | High-risk with heavy multi-jurisdiction approval or major compliance burden | Weak; limited trust, skills, or process |
| **1** | No credible model | Level 1 — Ad hoc; spreadsheets, no owner | Unacceptable/banned or not permitted | Absent; no owner, resistance, no workflow |

### 1.3 Value Index and ranking rule

\[
\text{Value Index} = \frac{M \times D \times R \times Rd}{625} \times 100
\]

- **Ceiling** = `min(M, D, R, Rd)` — the weakest-factor limit highlighted in the notes.
- Use cases are ranked by **Value Index** descending.
- Ties are broken by: (1) higher ceiling, then (2) more direct and verifiable financial benefit, then (3) lower regulatory complexity.

**Score bands used in this report:**

| Value Index | Interpretation |
|---:|---|
| **80–100** | Exceptional, proven value; scale and continuously improve |
| **50–79** | Strong value; invest or scale with disciplined execution |
| **25–49** | Conditional value; fix the binding constraint first or pilot narrowly |
| **0–24** | Weak realised value; redesign context, defer, or reject as hype in current form |

> **Important:** Scores are analyst judgements grounded in the evidence in the notes. The notes do not assign numeric scores; the scores make the notes' qualitative comparisons explicit and auditable.

---

## 2. Q1 — Dataset Analysis and Ranking of AI Use Cases

### 2.1 Use-case dataset extracted from the notes

The notes contain both **documented deployments** and **conditional examples**. Paired success/failure cases are kept as separate rows because the notes explicitly show that the *same tool* produces opposite outcomes in different organisational contexts. The pharmacy maturity ladder (Levels 3–5) is discussed after the ranking as a maturity-gated roadmap.

| ID | Use case / deployment context | Evidence in notes | Expected benefit | Organisational impact |
|---|---|---|---|---|
| U1 | **Netflix-style personalised recommendations** | Best-in-class models; records every play, pause, and search for millions in clean connected systems; built into home screen and constantly tested | Viewers find shows faster; higher retention and subscriptions | Core product experience; continuous experimentation; high data-maturity requirement |
| U2 | **Retailer A — AI demand forecasting** | Clean daily sales data; managers trust forecasts and change orders | Fewer stock-outs; better inventory decisions | Store ordering workflow changes; manager behaviour and incentives matter |
| U3 | **Retailer B — same forecasting tool** | Sales data in many spreadsheets; managers ignore forecasts; project stopped after 6 months | Potential benefit not realised | No workflow change; data fragmentation; change-management failure |
| U4 | **Bank A — AI fraud detection** | Clean Level 4 transaction store; regulator engaged early; explainable alerts; trained fraud team owns tool | Fraud losses fall; false alerts manageable | Fraud review workflow; customer disruption reduced; regulatory confidence |
| U5 | **Bank B — same fraud tool** | Records split by branch with many blanks; black-box alerts; regulator questions; alerts pile up and nobody reviews | Potential benefit not realised | Alert overload; customers blocked; tool paused |
| U6 | **Firm A — customer support chatbot** | Head of support owns goal; agents trained and helped choose answers; hard cases pass quickly to humans | Shorter waits; happier customers | Support workflow and agent role redesigned; escalation process critical |
| U7 | **Firm B — same chatbot concept** | IT bought it with no business owner; staff told after launch and fear job loss; customers stuck in bot loops | Potential benefit not realised | Complaints rise; staff resistance; tool switched off |
| U8 | **Branch A — AI loan/credit-risk model** | Complete income, job, and repayment records; same loan model as Branch B | Risky loans caught; good customers approved; lower default losses | Underwriting process, credit policy, explainability, and fairness obligations |
| U9 | **Branch B — same loan model** | Many income fields blank; job titles typed freely; good customers rejected; defaults still missed | Negative value relative to baseline | Customer harm; fairness and regulatory risk |
| U10 | **Telecom customer churn prediction** | Potential data spanning contract, tenure, complaints, usage, billing, support; governance questions raised; retention manager decides interventions | Better retention; targeted offers; lower churn | Retention workflow, marketing campaigns, data-quality ownership |
| U11 | **College student performance prediction** | Attendance, marks, quizzes, LMS activity, previous results; Principal owns goal; teachers trained; remedial process; governance protects student data | Timely academic support for weak students; better outcomes | Teaching workflow, remedial classes, fairness, student-data governance |
| U12 | **Pharmacy chain — demand forecasting and recommendations (Level 3 Defined)** | One billing system and common product codes; Level 3 allows forecasts and recommendations | Better stock availability; fewer stock-outs; targeted promotions | Store ordering and promotion planning; cross-store data standards |
| U13 | **IBM Watson for Oncology at MD Anderson** | Famous advanced model; patient records messy, unstructured, hard to connect; strict privacy/safety approval; doctors found it hard to fit daily clinical work and trust stayed low; reported to end without routine use | Little realised benefit; project ended without regular use | Clinical workflow mismatch; data and regulatory burden; trust failure |
| U14 | **AI resume screening (cross-border hiring)** | EU: high-risk — testing, records, human oversight; India: DPDP consent/purpose; NYC: yearly bias audit and candidate notice | Hiring efficiency if compliant | HR process redesign; bias audit; candidate transparency; legal exposure varies by location |
| U15 | **Medical diagnosis AI** | EU AI Act example: high-risk; strict testing and human supervision required | Potential clinical benefit | Clinical validation, safety, privacy, human oversight, liability |
| U16 | **AI exam marking** | EU AI Act example: high-risk | Grading efficiency if compliant | Assessment governance, appeals, fairness, human oversight |
| U17 | **Government social scoring AI** | EU AI Act example: unacceptable risk, banned | No permissible business benefit | Not investable; fundamental rights and legal prohibition |

### 2.2 Scores, ceiling, and value index

| Rank | ID | Use case | M | D | R | Rd | Ceiling | Value Index | Verdict |
|---:|:---:|---|:---:|:---:|:---:|:---:|:---:|---:|---|
| **1** | U1 | Netflix-style personalised recommendations | 5 | 5 | 5 | 5 | 5 | **100.0** | Proven high-value benchmark; scale and improve |
| **2** | U2 | Retailer A — AI demand forecasting | 4 | 4 | 5 | 5 | 4 | **64.0** | Proven high value; deploy and scale |
| **3** | U4 | Bank A — AI fraud detection | 4 | 4 | 4 | 5 | 4 | **51.2** | Proven high value; scale with explainability and review capacity |
| **4** | U6 | Firm A — customer support chatbot | 4 | 4 | 4 | 5 | 4 | **51.2** | High value; scale with ownership, training, human escalation |
| **5** | U8 | Branch A — AI loan/credit-risk model | 4 | 4 | 3 | 4 | 3 | **30.7** | Conditional high value; strengthen regulatory governance and human review |
| **6** | U10 | Telecom customer churn prediction | 4 | 3 | 4 | 4 | 3 | **30.7** | Conditional value; fix data quality and purpose limitation |
| **7** | U12 | Pharmacy chain — demand forecasting and recommendations (Level 3) | 4 | 3 | 4 | 4 | 3 | **30.7** | Conditional value; solid first AI step once Level 3 data standards exist |
| **8** | U11 | College student performance prediction | 3 | 3 | 3 | 4 | 3 | **17.3** | Conditional; pilot with consent, fairness review, and teacher oversight |
| **9** | U15 | Medical diagnosis AI | 4 | 3 | 2 | 3 | 2 | **11.5** | High potential but compliance-gated; not a near-term quick win |
| **10** | U14 | AI resume screening | 4 | 3 | 2 | 3 | 2 | **11.5** | Compliance-gated; value only after bias audit and human oversight |
| **11** | U16 | AI exam marking | 4 | 3 | 2 | 3 | 2 | **11.5** | Compliance-gated; pilot only with human oversight and appeals |
| **12** | U7 | Firm B — customer support chatbot | 4 | 3 | 4 | 1 | 1 | **7.7** | Low realised value; readiness failure, not model failure |
| **13** | U9 | Branch B — AI loan model | 4 | 1 | 3 | 2 | 1 | **3.8** | Low/negative value; data quality and fairness risk |
| **14** | U3 | Retailer B — AI demand forecasting | 4 | 1 | 5 | 1 | 1 | **3.2** | Low realised value; fix data and change management before retry |
| **15** | U13 | IBM Watson for Oncology (MD Anderson) | 5 | 2 | 2 | 1 | 1 | **3.2** | Low value despite strong model; context failure |
| **16** | U5 | Bank B — AI fraud detection | 4 | 2 | 2 | 1 | 1 | **2.6** | Low realised value; alert overload and regulatory delay |
| **17** | U17 | Government social scoring AI | 3 | 3 | 1 | 1 | 1 | **1.4** | Excluded — unacceptable/banned risk; not an investable business use case |

### 2.3 Reading the ranking

**Tier 1 — Proven high-value (Value Index ≥ 50; ceiling 4–5):**
- **U1 Netflix-style recommendations** is the strongest case in the notes because every factor is strong: best-in-class models, Level 5 data, low regulatory risk, and a workflow built around continuous use.
- **U2 Retailer A demand forecasting** is the strongest *transferable enterprise* case. It shows that a good model plus clean daily data plus managers who actually change orders produces measurable operational value.
- **U4 Bank A fraud detection** and **U6 Firm A support chatbot** both score 51.2. Fraud ranks above the chatbot because its financial benefit is more direct and verifiable (loss reduction), while the chatbot's benefit is service quality and cost avoidance. Both depend on a strong readiness factor: a trained team with a working escalation/review process.

**Tier 2 — Conditional value (25–49; ceiling 3):**
- **U8 Branch A loan model, U10 telecom churn, U12 pharmacy forecasting/recommendations** all have ceiling 3. They are viable, but the notes point to specific constraints: credit-decision explainability and sector regulation (U8); data quality and purpose limitation (U10); company-wide product and billing standards (U12).
- These are good candidates for a controlled pilot once the binding constraint is fixed.

**Tier 3 — Compliance-gated potential (10–24; ceiling 2):**
- **Medical diagnosis, resume screening, exam marking** are not "low-impact" in potential; they are **high-impact but heavily regulated**. Their value is capped by regulatory fit (R = 2), not by model quality. They are strategic options, not quick wins.
- They require testing, documentation, human oversight, bias audits, and jurisdiction-specific legal review before value can be realised.

**Tier 4 — Low realised value / hype in context (< 10; ceiling 1):**
- **U7 Firm B chatbot, U9 Branch B loan model, U3 Retailer B forecasting, U13 Watson Oncology, U5 Bank B fraud** all have a ceiling of 1. At least one factor is effectively zero (data maturity, readiness, or regulatory fit). In the notes' multiplicative model, that makes total value close to zero regardless of model quality.
- **U17 government social scoring** is excluded from investment consideration because it is banned/unacceptable risk, not because its business value is low.

### 2.4 Maturity-gated capabilities (not separately ranked)

The pharmacy-chain ladder in the notes is a **roadmap**, not a set of equally available investments:

| Maturity level | AI that becomes possible | Interpretation for investment |
|---|---|---|
| **Level 1 — Ad hoc** | None yet | Digitise and establish data ownership first; buying AI here is premature |
| **Level 2 — Repeatable** | Simple reports and charts | Analytics, not AI; build standards before attempting prediction |
| **Level 3 — Defined** | Demand forecasts, recommendations | Entry point for predictive AI; requires common product codes and one main system |
| **Level 4 — Managed** | Reliable prediction, chatbots on company data | Requires daily quality checks and a named data owner; scale becomes credible |
| **Level 5 — Optimised** | Real-time pricing, automatic reordering | Highest and most lasting value, but only after live data feeds and continuous model updates |

**Implication:** Real-time pricing and automatic reordering belong to the Level 5 end state. They are **genuine value, not hype**, but investing in them before Level 4/5 maturity would reproduce the Retailer B/Watson failure pattern.

---

## 3. Q2 — High-Impact vs Low-Impact AI Applications

### 3.1 Definition used in this report

- **High-impact AI application:** an application that delivers a material, measurable improvement in a core business outcome **and** changes how the organisation works (decisions, workflows, roles, data, or governance) at scale.
- **Low-impact AI application:** an application whose realised benefit is local, small, one-off, or unmeasurable **or** whose organisational context (data, ownership, skills, trust, regulation) prevents the output from being used.

> **Key point from the notes:** Low impact does **not** mean low model quality. Watson for Oncology had a famous, advanced model and still produced little value because data, regulation, and readiness were weak. The same tool can be high-impact in one firm and low-impact in another.

### 3.2 Distinguishing dimensions

| Dimension | High-impact AI applications | Low-impact AI applications |
|---|---|---|
| **Expected benefit** | Directly tied to a core KPI: revenue growth, fraud loss reduction, stock-out reduction, retention, support wait time, major cost reduction | Indirect or local benefit; hard to measure; one-time convenience; benefit stays within one team or pilot |
| **Scale of benefit** | Recurring and scaling with volume, users, or data; compounds over time | Limited to a small user group, one process step, or a short pilot |
| **Strategic alignment** | Supports a stated business goal with a senior owner | Technology-led; owned by IT or a vendor with no business goal |
| **Organisational impact** | Changes core workflow, decision rights, job roles, customer experience, or regulatory obligations | Isolated tool; little process change; easy to switch off; minimal effect on how work is done |
| **Data requirement** | Needs Level 4–5 maturity: clean, connected, timely, owned data | Can operate on local or low-maturity data, or does not need much data at all |
| **Readiness requirement** | Requires leadership, trained staff, process redesign, culture of trust, and governance | Minimal training or change management; few people affected |
| **Regulatory exposure** | Must be designed for explainability, human oversight, fairness, and jurisdiction rules | Low-risk, minimal compliance burden |
| **Risk of failure** | High if readiness or data is weak; failure affects customers, regulators, or core operations | Low immediate damage, but also low strategic value |
| **Time to value** | Usually staged over months; value grows after process adoption | Fast pilot, but often stuck in the "pilot trap" with no scale path |
| **Examples from notes** | Netflix recommendations, Retailer A forecasting, Bank A fraud detection, Firm A support chatbot | Watson Oncology, Retailer B forecasting, Bank B fraud, Firm B chatbot, Branch B loan model |

### 3.3 High-impact hallmarks in practice

A use case is high-impact when **all five** hold:

1. **It changes a real decision or action**, not just produces a report or demo.  
   *Retailer A's managers change orders; Bank A's fraud team reviews and acts on alerts.*
2. **The data is mature enough for the decision.**  
   *Clean daily sales data for forecasting; a Level 4 transaction store for fraud.*
3. **The regulatory path is workable.**  
   *Low-risk internal forecasting can start quickly; credit decisions need explainability and human review.*
4. **People trust and use the output.**  
   *Firm A trains agents and passes hard cases to humans; Firm B's staff fear job loss and the tool is switched off.*
5. **Senior ownership and governance exist.**  
   *A named business owner, clear goal, quality checks, and accountability for errors.*

### 3.4 Low-impact patterns: why value collapses

| Failure pattern | What happens in the notes | Binding constraint |
|---|---|---|
| **Pilot trap** | Demo works, but nobody changes daily work | Process / readiness |
| **No owner** | IT buys it; business never uses it | Leadership / governance |
| **Fear of job loss** | Staff quietly resist the tool | Culture / readiness |
| **Skills gap** | Nobody can check, question, or fix output | Skills / readiness |
| **Bad data** | Model guesses, rejects good customers, misses defaults | Data maturity |
| **Compliance wall** | Black-box output triggers regulator delay; high-risk use needs testing and oversight | Regulatory fit |
| **Alert overload** | Model flags too many cases; nobody has time to review; customers blocked | Process / readiness |

### 3.5 A 2×2 portfolio view

| | **High organisational readiness / fit** | **Low organisational readiness / fit** |
|---|---|---|
| **High expected benefit** | **Scale now:** Netflix recommendations, Retailer A forecasting, Bank A fraud, Firm A chatbot | **Fix enablers, then pilot:** loan/credit model, churn prediction, pharmacy forecasting, student prediction, medical diagnosis, resume screening, exam marking |
| **Low expected benefit** | **Utility / automate, but not strategic:** simple reports, spam filters, minor productivity tools | **Avoid / call out as hype:** Watson Oncology, Retailer B forecasting, Bank B fraud, Firm B chatbot, government social scoring |

---

## 4. Q3 — Management Report: Top Three AI Investments and Hype Assessment

### 4.1 Report header

| | |
|---|---|
| **To** | Management / AI Investment Committee |
| **From** | AI Strategy Review |
| **Date** | 23 December 2026 |
| **Subject** | Recommended AI investment portfolio and assessment of remaining use cases |

### 4.2 Executive recommendation

Invest in **three initiatives** that combine strong expected benefits with manageable regulatory and readiness requirements:

1. **AI demand forecasting with manager workflow redesign** (retail/pharmacy model — U2/U12)
2. **AI fraud detection with explainable alerts and a trained review team** (banking model — U4)
3. **AI customer-support chatbot with business ownership and human escalation** (service model — U6)

These three are the highest-ranked **transferable** initiatives in the dataset. Netflix-style personalisation ranks higher (100/100) but is treated as a **best-in-class benchmark**, not a universal first investment: it depends on Level 5 data maturity, a large digital consumer base, and continuous product experimentation. Organisations that actually have those conditions should place personalisation at the top of their roadmap.

### 4.3 Recommendation 1 — AI demand forecasting with workflow redesign

**What to invest in:** A demand-forecasting model integrated into store/regional ordering, with weekly forecast reviews and clear accountability for changing orders.

**Why:**
- Value Index **64.0**, ceiling 4 — the strongest transferable enterprise case in the notes.
- Low regulatory friction: internal operational forecasting is not a high-risk AI use.
- Expected benefit is direct and measurable: fewer stock-outs, better inventory turns, less manual planning.
- The notes show the difference between success and failure is not the model: Retailer A had clean daily data and managers who trusted the forecast; Retailer B had spreadsheets and managers who ignored it.

**Preconditions before investment:**
- Sales data is clean, daily, and consistent across stores (target Level 4).
- A named business owner (e.g., Head of Supply Chain) is accountable for forecast quality and ordering decisions.
- Store managers are trained and incentivised to use the forecast.
- A feedback loop records forecast errors and manual overrides.

**KPIs:** stock-out rate, forecast accuracy (MAPE/bias), inventory turnover, weeks of cover, manual override rate, order-adherence rate.

**Main risks and mitigations:**
- *Risk:* managers ignore the forecast. *Mitigation:* involve them in design, show local benefit, and include forecast use in operating routines.
- *Risk:* poor data quality. *Mitigation:* fix product codes, missing sales, and returns before scaling; assign a data owner.

### 4.4 Recommendation 2 — AI fraud detection with explainable alerts and review capacity

**What to invest in:** A fraud-detection model that produces explainable alerts, integrated with a triage workflow and a staffed human review team.

**Why:**
- Value Index **51.2**, ceiling 4 — high financial loss prevention.
- Direct benefit: fraud losses fall and false alerts become manageable (Bank A outcome).
- Regulatory fit is manageable if the organisation engages the regulator early and can explain alerts; this is a sector-regulated area (RBI/SEBI/IRDAI in the notes' Indian context).

**Preconditions before investment:**
- A clean, consolidated transaction store at Level 4 — not branch-by-branch spreadsheets.
- Explainable model outputs and documentation for regulators and customers.
- A named fraud-operations owner and enough trained reviewers to handle alert volume.
- Human review before adverse customer action; clear appeal and correction path.

**KPIs:** fraud loss rate, detection rate, false-positive rate, alert queue age, customer disruption/complaints, regulator queries resolved.

**Main risks and mitigations:**
- *Risk:* alert overload (Bank B). *Mitigation:* tune thresholds, prioritise alerts by risk, staff the review queue, and measure reviewer capacity before go-live.
- *Risk:* black-box model triggers regulatory delay. *Mitigation:* use explainable features, document lineage, and engage the regulator early.

### 4.5 Recommendation 3 — AI customer-support chatbot with human escalation

**What to invest in:** A support chatbot grounded in approved company knowledge, owned by the Head of Support, with seamless escalation of hard cases to trained agents.

**Why:**
- Value Index **51.2**, ceiling 4 — strong service and cost benefit with limited regulatory risk.
- Expected benefits: shorter wait times, higher customer satisfaction, lower cost per contact.
- Limited-risk regulatory profile: chatbots must disclose that they are AI; standard privacy/consent rules apply.
- Firm A shows the success pattern: business ownership, agents involved in choosing answers, and fast human escalation.

**Preconditions before investment:**
- A business owner accountable for the customer outcome — not an IT-only purchase.
- A curated, current knowledge base with clear answer ownership.
- Agents trained and involved in design; hard cases pass to a human quickly.
- Transparency: customers are told they are interacting with AI; easy route to a human.

**KPIs:** average wait time, first-contact resolution, CSAT, escalation rate, bot containment rate (only alongside CSAT), cost per contact, complaint rate.

**Main risks and mitigations:**
- *Risk:* bot loops and customer frustration (Firm B). *Mitigation:* escalation limits, human handoff, and monitoring of stuck conversations.
- *Risk:* staff fear job loss. *Mitigation:* position the tool as agent support, involve staff, and train for exception handling.

### 4.6 Why these three and not the #1-ranked case?

| Rank | Use case | Value Index | Why it is / is not in the top three investments |
|---:|---|---:|---|
| 1 | Netflix-style personalisation | 100.0 | **Benchmark, not a universal investment.** Requires Level 5 data maturity, a large digital consumer product, and continuous experimentation. Invest here only if the organisation already has those conditions. |
| 2 | Retailer A demand forecasting | 64.0 | **Recommended #1.** Transferable, measurable, low regulatory friction; requires clean daily data and manager adoption. |
| 3 | Bank A fraud detection | 51.2 | **Recommended #2.** Direct loss prevention; requires Level 4 data, explainability, and review capacity. |
| 4 | Firm A support chatbot | 51.2 | **Recommended #3.** Strong service/cost case; requires business ownership, knowledge curation, and human escalation. |

### 4.7 Assessment of remaining use cases: genuine value or hype?

#### A. Genuine value, scale now (proven context)

| Use case | Assessment |
|---|---|
| **Netflix-style personalisation** | Genuine, exceptional value where the context matches. Not hype. Treat as a north-star benchmark; do not copy the tool without copying the data maturity, product integration, and experimentation culture. |
| **Retailer A demand forecasting** | Genuine value. Clean data plus manager adoption produced fewer stock-outs. Recommended for investment. |
| **Bank A fraud detection** | Genuine value. Explainable alerts plus a trained team reduced losses and kept false alerts manageable. Recommended for investment. |
| **Firm A support chatbot** | Genuine value. Ownership, agent training, and human escalation delivered shorter waits and happier customers. Recommended for investment. |

#### B. Genuine value, but conditional — fix the binding constraint first

| Use case | Binding constraint | Recommendation |
|---|---|---|
| **Branch A loan/credit-risk model** | Regulatory fit (R = 3): credit decisions need governance, explainability, and human review | Genuine value, but invest only with a model-governance and fair-lending programme. Start with decision support, not automated rejection. |
| **Telecom churn prediction** | Data maturity (D = 3): data is fragmented across contract, billing, usage, and support; purpose limitation and consent must be clear | Genuine value. Fix data ownership and quality; then pilot retention campaigns with a control group and measure incremental retention. |
| **Pharmacy chain demand forecasting/recommendations** | Data maturity (D = 3): requires common product codes and one billing system | Genuine first AI step. Build Level 3 standards, then scale forecasting. |
| **College student performance prediction** | Data maturity and regulatory fit (both 3): student data, fairness, consent, and teacher trust | Genuine but modest value. Pilot as a support tool, never as an automatic penalty; require human review and fairness monitoring. |
| **Pharmacy Level 4 chatbot / Level 5 real-time pricing and auto-reordering** | Maturity-gated: only possible after Level 4/5 data maturity | Genuine future value, not hype — but premature investment before the maturity level exists would fail. Sequence after Level 3 forecasting succeeds. |

#### C. High potential but compliance-gated — strategic options, not near-term wins

| Use case | Why it is gated | Recommendation |
|---|---|---|
| **Medical diagnosis AI** | High-risk under the EU AI Act; strict testing and human supervision; privacy and safety obligations | Genuine potential but not a near-term general investment. Requires clinical validation, regulatory approval, and human-in-the-loop deployment. |
| **AI resume screening** | EU high-risk (testing, records, human oversight); NYC bias audit and candidate notice; India DPDP consent/purpose | Genuine efficiency potential, but the compliance burden can erase the business case. Do not deploy until bias auditing and jurisdiction-specific compliance are funded. |
| **AI exam marking** | High-risk; assessment fairness, appeals, and human oversight | Genuine potential but only with oversight, validation, and appeal processes. Not a quick win. |

#### D. Hype in current context — low realised value because the context is weak

These are **not necessarily bad technologies**. They are cases where the notes show the weakest factor collapsing value. Calling them "hype" means the *claimed value was not supported by the organisational context*, not that the model was worthless.

| Use case | Why value collapsed | Management action |
|---|---|---|
| **Watson for Oncology (MD Anderson)** | Data was messy/unstructured (D = 2), regulation was heavy (R = 2), and doctors did not integrate it into clinical work (Rd = 1). Model quality (M = 5) could not rescue the other factors. | Do not repeat a "famous model first" procurement. Fix data, workflow, and clinical trust before buying. |
| **Retailer B demand forecasting** | Data in spreadsheets (D = 1); managers ignored forecasts (Rd = 1). Project stopped after 6 months. | Hype in that context. Fix data standards and change management, then retry the same use case. |
| **Bank B fraud detection** | Data split by branch with blanks (D = 2), black-box alerts delayed by regulator (R = 2), no review capacity (Rd = 1). Tool paused. | Hype in that context. Invest in data consolidation, explainability, and review staffing before relaunch. |
| **Firm B support chatbot** | No business owner, staff fear, no escalation (Rd = 1). Complaints rose and tool was switched off. | Hype in that context. Rebuild with business ownership, agent involvement, and human escalation. |
| **Branch B loan model** | Incomplete/inconsistent data (D = 1) caused good customers to be rejected and defaults missed. | Not just low value — potentially harmful. Fix data quality and fairness testing before any deployment. |
| **Government social scoring** | Unacceptable risk; banned under the EU AI Act risk taxonomy. | Not investable. Exclude from the portfolio. |

#### E. Not AI / foundational only

- **Level 2 simple reports and charts** are not AI use cases. They are a necessary data-maturity step before forecasting, but should not be presented as an "AI initiative."
- **Spam filters** and similar minimal-risk tools are useful utilities but low strategic impact; they are not candidates for top management investment attention.

### 4.8 Investment decision rule

Use the notes' diagnostic before committing budget:

| Weakest factor score | Decision |
|:---:|---|
| **1–2** | Fix the constraint first, or choose a smaller use case. Do not scale. |
| **3** | Pilot with care: narrow scope, explicit owner, measurable success criteria, and a plan to fix the binding constraint. |
| **4–5** | Ready to scale: invest, monitor, and continuously improve. |

### 4.9 90-day next steps

1. **Validate the data basis.** Replace the note-derived scores with the organisation's actual use-case dataset and evidence (expected benefit, cost, data maturity, regulatory risk, readiness).
2. **Run the weakest-factor diagnostic** for the top ten use cases. Record the binding constraint and a named owner for fixing it.
3. **Approve Stage 1 funding** for the top three initiatives: demand forecasting pilot, fraud-detection review-capacity pilot, and support-chatbot pilot with human escalation.
4. **Set governance gates:** named business owner, data-quality thresholds, regulatory review, human-oversight design, and post-launch monitoring.
5. **Defer hype-prone investments** until the binding constraint is fixed; do not fund a model purchase as a substitute for data, process, or change management.

---

## 5. Conclusion

The notes' central lesson is that **AI value is multiplicative and context-dependent**. The ranking shows that the highest-value use cases are not those with the most impressive algorithms, but those where model quality, data maturity, regulatory fit, and organisational readiness are all strong. The top three recommended investments—demand forecasting, fraud detection, and customer-support chatbot—combine measurable benefits with manageable constraints. The remaining use cases are a mix of **genuine but conditional value** (loan model, churn, pharmacy forecasting, student prediction), **strategic but compliance-gated potential** (medical diagnosis, resume screening, exam marking), and **hype or failed execution in weak contexts** (Watson Oncology, Retailer B, Bank B, Firm B, Branch B). Government social scoring is excluded as unacceptable risk.

**Final management message:** Do not buy a model and expect value. Fix the weakest factor first; then scale the use cases whose context is ready.

---

## Appendix A — Score rationale summary

| Factor | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|
| **Model quality** | Best-in-class (Netflix, Watson) | Strong proven commercial model | Adequate/emerging (student prediction) | Weak/unproven | None |
| **Data maturity** | Level 5 Optimised (Netflix) | Level 4 Managed (Bank A, Retailer A) | Level 3 Defined (pharmacy, churn, student) | Level 2 Repeatable (Watson, Bank B) | Level 1 Ad hoc (Retailer B, Branch B) |
| **Regulatory fit** | Minimal risk (Netflix, internal forecasting) | Limited risk / standard privacy (chatbot, churn) | High-risk but manageable (credit, student, medical support) | High-risk with heavy multi-jurisdiction burden (resume screening, medical diagnosis, exam marking) | Banned/unacceptable (social scoring) |
| **Readiness** | Strong ownership, skills, process, culture, governance (Netflix, Retailer A, Bank A, Firm A) | Good with minor gaps | Mixed | Weak | Absent (Watson, Retailer B, Bank B, Firm B) |

## Appendix B — What to add if a separate dataset is provided

If the actual dataset contains additional columns or use cases, re-score each row using:

| Required column | Why it matters |
|---|---|
| Use case name and description | Define the unit of analysis |
| Expected benefit (revenue, cost, risk, time, experience) | Estimate value |
| Organisational impact (workflow, roles, customers, scale) | Distinguish high-impact from local tools |
| Model quality / vendor evidence | Score M |
| Data maturity level (1–5) and data quality metrics | Score D |
| Regulatory risk / jurisdiction | Score R |
| Readiness evidence (owner, skills, process, culture, governance) | Score Rd |
| Estimated cost and time to value | Add ROI/feasibility dimension |

Then compute:
\[
\text{Value Index} = \frac{M \times D \times R \times Rd}{625} \times 100
\]
and report the **binding constraint** alongside the rank so management sees what must be fixed before investment.
