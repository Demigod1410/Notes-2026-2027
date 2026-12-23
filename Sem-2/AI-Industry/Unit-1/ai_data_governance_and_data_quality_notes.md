# AI Data Governance and Data Quality

**Subtitle:** Building trustworthy, AI-ready data | **Course:** MSc  
**Focus:** Governance roles • Policies • Quality controls • Managerial accountability

---

## Learning Outcomes

By the end of these notes, you will be able to:
* Explain why AI systems need governed, reliable, and well-documented data.
* Describe the roles of data owners, stewards, custodians, and governance committees.
* Identify policies and controls across the data lifecycle.
* Select and interpret data quality metrics for AI readiness.
* Explain managerial accountability when data-driven predictions affect decisions.

> **Key Idea:** AI quality cannot exceed the quality and suitability of the data used.

---

## 1. Why Data Governance Matters for AI

* **AI learns patterns from data:** Historical records influence what a model predicts. Missing, biased, or outdated records can produce unreliable results.
* **Poor data creates business risk:** Incorrect customer details may lead to wrong credit, fraud, pricing, or retention decisions.
* **Governance creates confidence:** Clear ownership, rules, documentation, and monitoring make data usable and decisions more accountable.

> **Example:** A bank cannot rely on a credit-risk model if income and repayment records are inconsistent.

---

## 2. What is Data Governance?

**Definition:** The system of decision rights, responsibilities, policies, and processes that ensures data is managed as a valuable organisational asset.

### It Answers Four Key Questions:
1. Who may use the data?
2. Who is responsible for it?
3. What quality is acceptable?
4. How is appropriate use monitored?

> **Governance is not just IT:** Business leaders define meaning and acceptable use; data and technology teams implement and operate controls.  
> **Governance sets the rules; data management carries them out.**

---

## 3. Governance Structure: Who Does What?

```mermaid
flowchart TB
    Exec["Executive Sponsor / Leadership<br/>(Direction, funding, risk acceptance)"]
    Council["Data Governance Council<br/>(Approves standards, resolves conflicts)"]
    Owner["Data Owner (Business)<br/>(Accountable for domain, rules, quality)"]
    Steward["Data Steward<br/>(Maintains definitions, metadata, issue resolution)"]
    Custodian["Data Custodian / IT Team<br/>(Storage, access, security, backups, pipelines)"]

    Exec --> Council --> Owner --> Steward --> Custodian
```

* **Executive Sponsor / Leadership:** Sets direction, funds governance, and accepts business-level risk.
* **Data Governance Council:** Approves standards, resolves cross-functional issues, and prioritises data-quality improvements.
* **Data Owner:** A senior business role accountable for a data domain, its definition, access rules, and quality expectations.
* **Data Steward:** Maintains definitions, metadata, quality rules, and issue resolution within a domain.
* **Data Custodian / IT Team:** Implements storage, access, backup, security, integration, and technical controls.

> **Principle:** Accountability should sit with the business; technical implementation is shared with IT.

### Practical Example: Customer Data for Loan Prediction
*Scenario: A bank wants to predict the probability that a loan applicant will repay.*

| Role | Responsibility in Loan Prediction |
| :--- | :--- |
| **Business Data Owner** | Head of Retail Lending approves the meaning of income, loan status, and repayment fields. |
| **Data Steward** | Checks definitions, duplicate customer records, missing income values, and correction procedures. |
| **IT Custodian** | Controls secure access, encryption, backups, and approved data pipelines. |
| **Model / Risk Team** | Checks whether training data is suitable, representative, and documented for the intended model. |

> **Warning:** A model team should not silently decide business definitions on its own.

---

## 4. Policies Required for AI-Ready Data

1. **Data Ownership and Classification:** Identify the accountable owner and classify data by sensitivity and business importance.
2. **Access and Acceptable Use:** Grant role-based access; specify approved purposes and prohibit unauthorised reuse.
3. **Data Quality Standards:** Define required completeness, accuracy, consistency, timeliness, and validity thresholds.
4. **Privacy, Security, and Retention:** Set rules for collection, consent or other lawful basis, protection, retention, and deletion.
5. **Metadata, Lineage, and Documentation:** Record meaning, source, transformations, dates, limitations, and permitted uses.
6. **Issue Management:** Log, prioritise, assign, correct, and verify data-quality problems.

> **Note:** Policies must be measurable, assigned to owners, and reviewed regularly.

---

## 5. Data Quality Dimensions and Metrics

| Dimension | Key Question | Metric |
| :--- | :--- | :--- |
| **Completeness** | Are required values present? | Percentage of non-missing required fields |
| **Accuracy** | Do values correctly represent reality? | Percentage matching a verified source or sample audit |
| **Consistency** | Do systems and fields agree? | Number or percentage of conflicting records |
| **Validity** | Do values follow allowed formats and rules? | Percentage passing validation checks |
| **Timeliness** | Is data current enough for the decision? | Age of data or percentage refreshed within agreed SLA |
| **Uniqueness** | Are duplicate entities controlled? | Duplicate-record rate |

> **Important:** Choose thresholds according to the business decision; one universal threshold does not fit every dataset.

### Worked Example: Measuring Data Quality
**Dataset:** A bank has $10,000$ customer records. Required annual income is missing in $800$ records.

* **Completeness:**
  $$\frac{9,200}{10,000} \times 100 = 92\%$$
  *(The missing-income rate is $8\%$.)*
* **Validity:** If $9,500$ records pass the income-format and range rules, validity $= 95\%$.
* **Uniqueness:** If $150$ records are confirmed duplicates:
  $$\text{Duplicate Rate} = \frac{150}{10,000} \times 100 = 1.5\%$$

> **Managerial Response:** Set a target, identify the source of errors, assign an owner, and re-measure after correction. A metric is useful only when its **definition, denominator, target, and owner** are clear.

---

## 6. Quality Controls Across the Data Lifecycle

```mermaid
flowchart LR
    C1["1. Collection<br/>(Standard forms, validation)"] --> C2["2. Integration<br/>(Standardise formats, deduplicate)"]
    C2 --> C3["3. Pre-Training<br/>(Profile data, labels, balance)"]
    C3 --> C4["4. Deployment<br/>(Monitor schema, freshness)"]
    C4 --> C5["5. Post-Deployment<br/>(Incidents, drift, feedback)"]
```

1. **At collection:** Use standard forms, mandatory fields, clear definitions, and validation at entry.
2. **At integration:** Standardise formats, reconcile identifiers, detect duplicates, and check source-to-target totals.
3. **Before model training:** Profile data, assess missingness, outliers, label quality, class balance, and representativeness.
4. **During deployment:** Monitor incoming data, schema changes, freshness, and unexpected values.
5. **After deployment:** Review data-quality incidents, prediction errors, drift, and feedback from affected business teams.

> **Takeaway:** AI-ready data is not a one-time preparation task; it needs continuous monitoring.

---

## 7. Data Lineage, Metadata, and Documentation

* **Metadata ("data about data"):** Explains field meaning, format, owner, source, allowed values, and update frequency.
* **Data Lineage ("where data came from"):** Shows how source records were collected, transformed, joined, and delivered to the model.
* **Why managers need it:** Supports audit, troubleshooting, impact analysis, and the ability to explain which data influenced a result.

```mermaid
flowchart LR
    S1["Application Form<br/>(Income)"] --> M["Risk Score Model"]
    S2["Loan System<br/>(Repayment History)"] --> M
    S3["Customer Profile<br/>(Employment Category)"] --> M
    M --> D["Traceable Credit Decision"]
```

> If a prediction is challenged, the organisation should be able to trace the data behind it.

---

## 8. Bias, Representativeness, and Responsible Use

* **Historical bias:** Past decisions may reflect unequal access or unfair practices; reproducing them can repeat those patterns.
* **Representation:** Check whether important customer groups and relevant situations are adequately represented.
* **Proxy variables:** A field that appears neutral may indirectly reveal sensitive or protected characteristics.
* **Purpose limitation:** Data collected for one purpose should not automatically be reused for an unrelated AI purpose.
* **Managerial control:** Require documented assessment, review, escalation, and monitoring for material risks.

> **Key Reminder:** High data quality does not automatically mean fair or appropriate data.

---

## 9. Managerial Accountability: From Policy to Action

```mermaid
flowchart LR
    A["1. Set Business<br/>Objective"] --> B["2. Approve Data<br/>Requirements"]
    B --> C["3. Assign Named<br/>Responsibility"]
    C --> D["4. Review<br/>Evidence"]
    D --> E["5. Make & Record<br/>Decisions"]
```

1. **Set the business objective:** Define the decision the AI will support and what a successful outcome means.
2. **Approve data requirements:** Confirm data sources, definitions, quality thresholds, and acceptable limitations.
3. **Assign named responsibility:** Ensure each critical dataset has an owner and each quality issue has an accountable resolver.
4. **Review evidence:** Use dashboards, audit results, issue logs, lineage, and model monitoring reports.
5. **Make and record decisions:** Approve, restrict, remediate, or stop use when data risks exceed agreed tolerance.

> Managers remain accountable for business decisions; a model or vendor does not take that responsibility.

---

## 10. Prediction Machines: Data as an Asset

* **Core idea:** *Prediction Machines* (Ajay Agrawal, Joshua Gans, and Avi Goldfarb) explains how AI reduces the **cost of prediction**.
* **Prediction needs data:** Useful data helps a system estimate what is likely to happen; better data improves predictions.
* **Data has economic value:** Data can be reused across decisions, products, and processes when relevant, lawful, governed, and reliable.
* **Governance protects that value:** Poor definitions, weak quality, unclear rights, or uncontrolled access reduce value and create risk.
* **Managerial implication:** Treat data as a managed asset—invest in quality, stewardship, secure access, documentation, and responsible reuse.

> Data is not valuable merely because it exists; value comes from trusted, appropriate use.

---

## 11. Business Example: Customer Churn Prediction

* **Business question:** Which customers are likely to leave the telecom provider in the next month?
* **Potential data:** Contract type, tenure, complaints, service usage, billing history, and support interactions.
* **Governance questions:** Who owns each field? Are complaint categories defined consistently? Is usage current? Is data permitted for churn analysis?
* **Quality checks:** Measure missing contract values, duplicate customer IDs, inconsistent dates, and stale usage records.
* **Decision and accountability:** The retention manager decides which interventions are appropriate and monitors whether the campaign improves retention.

> A technically accurate model can still lead to poor action if the underlying data is incomplete or misused.

---

## 12. Governance Dashboard: What Managers Should Review

* Percentage of critical fields meeting completeness and validity targets.
* Number of high-priority data-quality incidents open beyond agreed resolution time.
* Percentage of critical datasets with an assigned owner, steward, and documented definition.
* Freshness of data used in production AI systems.
* Access exceptions, policy breaches, and unresolved privacy or security concerns.
* Model input drift and changes in prediction performance linked to data issues.

> **Tip:** Review trends and exceptions, not just a single score.

---

## 13. Classroom Activity: Design a Governance Structure

**Case:** A university plans an AI system to identify students at risk of failing.  
**Data:** Attendance, assignment marks, quiz scores, LMS activity, and previous results.

* **Task 1:** Assign the data owner, data steward, IT custodian, and decision-making committee.
* **Task 2:** Choose four quality dimensions and define one metric for each.
* **Task 3:** Write two policies for privacy, access, or acceptable use.
* **Task 4:** Explain who is accountable if a student is incorrectly flagged.

> **Discussion Prompt:** *Should an AI risk flag automatically trigger an academic penalty? Why or why not?*

---

## Key Takeaways

* Governance defines decision rights, responsibilities, standards, and acceptable use.
* Business owners and managers must be accountable for data meaning, quality expectations, and use.
* Quality is measurable through completeness, accuracy, consistency, validity, timeliness, and uniqueness.
* Controls are needed at collection, integration, model preparation, deployment, and monitoring.
* Data becomes a business asset when it is trustworthy, documented, protected, and used responsibly.
* Prediction value depends not only on algorithms but also on relevant, reliable, and well-governed data.

> **Good AI begins with good data governance—and continues with accountability.**