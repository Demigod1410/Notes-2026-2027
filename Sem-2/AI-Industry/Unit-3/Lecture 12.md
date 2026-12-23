# AI in Credit Risk and Loan Approval
## Statistical Machine Learning | Lecture 12 — Detailed Study Notes

**Core Theme:** How banks use customer data and AI to assess whether a loan is likely to be repaid.

**Simple explanations • Banking examples • Responsible AI**

```mermaid
flowchart LR
    A["CUSTOMER<br/>Applies for loan"] --> B["AI MODEL<br/>Assesses risk"] --> C["BANK<br/>Makes decision"]
```

---

## Lecture Structure at a Glance

```mermaid
mindmap
  root((AI in Credit Risk & Loan Approval))
    Foundations
      Credit Risk
      Credit Score
      Loan Default
    AI Process
      Collect Data
      Check Data
      Predict Risk
      Review Decision
    Data Inputs
      Income & Employment
      Existing Obligations
      Credit History
      Loan Details
      Banking Cash Flow
      Application Details
    Evaluation
      Benefits
      Risks
      Responsible AI
    Case Study
      Sunrise Bank - Meera
```

---

## 1. What Is Credit Risk?

### Definition
> **Credit risk** is the possibility that a **borrower may not repay the money borrowed**.

### In Simple Words
> The risk that a bank may **not receive the loan amount and interest on time**.

### Simple Example
A bank lends **₹5,00,000** to a customer. If the customer **loses income and stops paying EMIs**, the bank faces **credit risk**.

### Why Does Credit Risk Matter to a Bank?

| Reason | Explanation |
|--------|-------------|
| **Financial losses** | Unpaid loans can cause financial losses. |
| **Reduced lending capacity** | High defaults can **reduce the bank's ability to lend to others**. |
| **Ongoing monitoring** | Banks assess risk **before approval** and **monitor it after approval**. |

```mermaid
flowchart TD
    A[Bank Lends Money] --> B{Borrower Repays?}
    B -- Yes --> C[Loan + Interest Received]
    B -- No --> D[Credit Risk Realised]
    D --> E[Financial Loss]
    D --> F[Reduced Lending Capacity]
    D --> G[Provisions Required]
```

---

## 2. What Is a Credit Score?

### Definition
> A **credit score** is a **numerical indicator** of a person's **credit repayment history and credit behaviour**.

### Illustrative Score
- A score of **780** may indicate **stronger repayment behaviour** than a score of **620**.
- The **exact interpretation depends on the credit bureau and lender**.

### Factors That Can Influence It

| Factor | Description |
|--------|-------------|
| **Past loan repayments** | History of repaying loans on time |
| **Credit card usage** | How credit cards are used and repaid |
| **Existing debt** | Total outstanding obligations |
| **Length of credit history** | How long the person has used credit |
| **Recent credit applications** | Frequency of new credit inquiries |

### Illustrative Credit Score Bands *(not a universal rule)*

```mermaid
flowchart LR
    A["LOWER<br/>300–649"] --> B["MODERATE<br/>650–749"] --> C["HIGHER<br/>750–900"]
```

> **Important:** A credit score is **one input** — **not a guarantee** that a loan will be repaid.

---

## 3. What Is Loan Default?

### Definition
> **Loan default** happens when a borrower **fails to meet repayment obligations as agreed**.

### Example
A customer has to pay an **EMI of ₹12,000 every month** but **repeatedly misses required payments**. The account may become **overdue** and can eventually be **classified as a default** under applicable rules.

### Default Is Not the Same as One Late Payment

| Concept | Meaning |
|---------|---------|
| **Missed/delayed EMI** | A **warning sign** |
| **Default / NPA** | Classification follows **regulatory and lender-specific rules** |

### Possible Consequences

| For the Borrower | For the Bank |
|------------------|--------------|
| Additional charges | May need to **make provisions** for possible losses |
| Negative credit-history impact | May **contact the borrower** |
| — | May **restructure the loan** where appropriate |
| — | May follow **recovery procedures** |

```mermaid
flowchart TD
    A[Missed EMI] --> B[Warning Sign]
    B --> C{Repeated Misses?}
    C -- No --> D[Overdue but Recoverable]
    C -- Yes --> E[Classified as Default / NPA]
    E --> F[Borrower: Charges + Credit Impact]
    E --> G[Bank: Provisions + Recovery]
    E --> H[Restructuring Where Appropriate]
```

---

## 4. How Does AI Help Banks Assess Loan Applications?

> AI can **analyse many data points** and **estimate the likelihood of repayment difficulty**.

### The 4-Step AI Assessment Process

```mermaid
flowchart LR
    A["1. COLLECT DATA<br/>Application, income,<br/>repayment history"] --> B["2. CHECK DATA<br/>Find missing,<br/>inconsistent or<br/>unusual values"]
    B --> C["3. PREDICT RISK<br/>Estimate<br/>probability or risk<br/>category"]
    C --> D["4. REVIEW DECISION<br/>Bank applies policy<br/>and human checks"]
```

| Step | Name | Description |
|------|------|-------------|
| **1** | **Collect Data** | Application, income, repayment history |
| **2** | **Check Data** | Find missing, inconsistent, or unusual values |
| **3** | **Predict Risk** | Estimate probability or risk category |
| **4** | **Review Decision** | Bank applies policy and human checks |

### Example
> An AI model may identify that an applicant has **irregular income**, **high existing debt**, and a **history of missed payments**. It **flags the application for closer review**.

> **Important:** The model provides an **estimate**. The **bank remains responsible** for the lending decision.

```mermaid
flowchart TD
    A[Applicant Data] --> B[AI Model]
    B --> C[Risk Estimate]
    C --> D{Flagged?}
    D -- Yes --> E[Closer Human Review]
    D -- No --> F[Standard Processing]
    E --> G[Bank Decision]
    F --> G
    G --> H[Bank Accountability]
```

---

## 5. What Customer Information Is Used?

> Banks may use information that is **relevant, lawful, accurate, and permitted** for credit assessment.

| Category | Examples |
|----------|----------|
| **Income & Employment** | Monthly salary, business income, job stability |
| **Existing Obligations** | Other loans, credit-card dues, monthly EMIs |
| **Credit History** | Past repayments, overdue accounts, credit utilisation |
| **Loan Details** | Loan amount, tenure, purpose, requested EMI |
| **Banking Cash Flow** | Regular deposits and account balance patterns *(subject to consent and rules)* |
| **Application Details** | Age and address *(where legally permitted and relevant)* |

> **Sensitive or protected information should not be used unfairly or unlawfully.**

```mermaid
mindmap
  root((Customer Information))
    Income & Employment
      Monthly Salary
      Business Income
      Job Stability
    Existing Obligations
      Other Loans
      Credit Card Dues
      Monthly EMIs
    Credit History
      Past Repayments
      Overdue Accounts
      Credit Utilisation
    Loan Details
      Amount
      Tenure
      Purpose
      Requested EMI
    Banking Cash Flow
      Deposits
      Balance Patterns
    Application Details
      Age
      Address
```

---

## 6. Simple Example: Two Loan Applicants

> The same loan request can have **different risk signals** depending on the applicant's financial profile.

| Information | **Applicant A** | **Applicant B** |
|-------------|-----------------|-----------------|
| **Monthly income** | ₹60,000 | ₹45,000 |
| **Existing EMIs** | ₹8,000 | ₹20,000 |
| **Repayment history** | Regular payments | Several missed payments |
| **AI risk flag** | **Lower estimated risk** | **Higher estimated risk** |

### Discussion
> Applicant B has **higher existing obligations** and **missed payments**. AI may **flag the application for further checks** — but the bank should **verify the full circumstances** before deciding.

```mermaid
flowchart LR
    A[Applicant A: ₹60k income, ₹8k EMIs, regular] --> C[Lower Risk Flag]
    B[Applicant B: ₹45k income, ₹20k EMIs, missed] --> D[Higher Risk Flag]
    D --> E[Further Human Checks]
```

---

## 7. Benefits of AI-Based Credit Risk Assessment

> AI can help banks make credit assessment **faster and more consistent** when **designed and monitored well**.

| # | Benefit | Explanation |
|---|---------|-------------|
| 1 | **Faster processing** | Routine applications can be assessed more quickly. |
| 2 | **Large-scale analysis** | AI can review many records and patterns. |
| 3 | **Early warning** | Models can flag signs of possible repayment difficulty. |
| 4 | **Consistency** | A common process can reduce some forms of manual variation. |
| 5 | **Better monitoring** | Banks can track changes in risk over time. |
| 6 | **Wider access** | Alternative, permitted data may help assess applicants with limited credit history. |

> **Business value:** Quicker decisions, better risk monitoring, and more informed lending.

```mermaid
mindmap
  root((Benefits of AI Credit Assessment))
    Faster Processing
    Large-Scale Analysis
    Early Warning
    Consistency
    Better Monitoring
    Wider Access
```

---

## 8. Risks of Automated Loan Decisions

> An AI system can make **harmful decisions** if its **data, design, or oversight is weak**.

| # | Risk | Explanation |
|---|------|-------------|
| 1 | **Bias and unfairness** | Historical data may reflect unequal treatment. |
| 2 | **Poor data quality** | Incorrect or incomplete records can lead to wrong predictions. |
| 3 | **Lack of explanation** | Customers and staff may not understand why an application was declined. |
| 4 | **Privacy and security** | Financial data must be protected and used appropriately. |
| 5 | **Over-reliance** | Staff may accept a model output without checking the facts. |
| 6 | **Model drift** | Customer behaviour and economic conditions change over time. |

> **Responsible approach:** Test for fairness, protect data, explain outcomes, and provide human review.

```mermaid
flowchart TD
    A[Automated Loan Decision Risks] --> B[Bias]
    A --> C[Poor Data Quality]
    A --> D[Lack of Explanation]
    A --> E[Privacy & Security]
    A --> F[Over-Reliance]
    A --> G[Model Drift]
    B --> H[Responsible Approach]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Fairness Testing + Data Protection + Explainability + Human Review]
```

---

## 9. Responsible AI: AI Supports — Not Replaces — Judgement

> A reliable credit process combines **model insights**, **bank policy**, and **human accountability**.

### The Three Pillars

```mermaid
flowchart TD
    A[Responsible Credit Process] --> B[AI Model]
    A --> C[Credit Officer]
    A --> D[Bank Policy]
    B --> B1[Highlights patterns and estimates repayment risk]
    C --> C1[Checks documents, unusual cases and relevant context]
    D --> D1[Applies lending rules, compliance and approval authority]
```

| Component | Role |
|-----------|------|
| **AI Model** | Highlights patterns and estimates repayment risk. |
| **Credit Officer** | Checks documents, unusual cases, and relevant context. |
| **Bank Policy** | Applies lending rules, compliance, and approval authority. |

### Good Practice Checklist
- ✅ Use **accurate and relevant data**; **secure customer information**.
- ✅ **Monitor model performance** and check for **unfair outcomes**.
- ✅ Give customers a **clear process** to ask questions or **request a review**.

---

## 10. Recap: Seven Key Concepts

| Concept | One-Line Explanation |
|---------|----------------------|
| **Credit risk** | Possibility that a borrower may not repay. |
| **Credit score** | A numerical indicator of credit behaviour. |
| **Loan default** | Failure to meet repayment obligations as agreed. |
| **AI assessment** | Uses data to estimate repayment risk. |
| **Customer data** | Income, debt, credit history, and loan details. |
| **Benefits** | Speed, scale, consistency, and early warning. |
| **Risks** | Bias, poor data, privacy issues, and over-reliance. |

```mermaid
flowchart LR
    A[Credit Risk] --> B[Credit Score]
    B --> C[Loan Default]
    C --> D[AI Assessment]
    D --> E[Customer Data]
    E --> F[Benefits]
    F --> G[Risks]
    G --> H[Responsible AI]
```

---

## 11. Classroom Discussion

### Think Like a Bank Manager

**Question 1:** *Should a bank reject every applicant with a low credit score? Give reasons.*

- **No.** A credit score is **one input**, not a guarantee. Other factors (income stability, recent repayment improvements, explanations for past issues) must be considered. Rejecting automatically could be **unfair** and may overlook creditworthy applicants.

**Question 2:** *If an AI model recommends rejection but the customer has a strong explanation, what should the bank do?*

- **Verify the explanation** against documents and records.
- Apply **human judgement** and **bank policy**.
- Consider **context** (e.g., temporary illness, one-time event).
- Provide a **clear process** for the customer to request a review.

> **Take-away:** A credit score or AI prediction is **only one part of the decision**. Responsible lending requires **verification, context, fairness, and accountability**.

---

## Exam Preparation — 5-Mark Questions

1. **Define credit risk.** Explain why it is important for banks. *(5 marks)*
2. **What is a credit score?** Explain any **four factors** that may influence it. *(5 marks)*
3. **Define loan default.** Differentiate a **delayed EMI** from **loan default**. *(5 marks)*
4. **Explain how AI helps a bank assess a loan application.** *(5 marks)*
5. **Describe any five types of customer information** used in credit risk assessment. *(5 marks)*
6. **Explain any three benefits and any two risks** of AI-based credit decisions. *(5 marks)*

---

## 10-Mark Case Study: Sunrise Bank — Meera's Loan Application

### Scenario

| Detail | Information |
|--------|-------------|
| **Applicant** | Meera, a small business owner |
| **Loan Requested** | Business loan of **₹8,00,000** |
| **Monthly Business Income** | Varies between **₹55,000 and ₹75,000** |
| **Existing Monthly Loan Repayments** | **₹18,000** |
| **Credit Report** | **Two delayed payments last year**, but **recent payments are regular** |
| **AI Model Output** | **High-risk flag** due to irregular income and past payment delays |
| **Customer Explanation** | Delays occurred because of a **temporary illness in her family**; submits **recent bank statements and business records** |

```mermaid
flowchart TD
    A[Meera Applies for ₹8,00,000 Business Loan] --> B[AI Model: High-Risk Flag]
    B --> C[Reasons: Irregular Income + Past Delays]
    C --> D[Meera Explains: Temporary Illness]
    D --> E[Submits Recent Statements & Records]
    E --> F[Credit Manager Reviews]
    F --> G[AI + Human Judgement Decision]
```

### Question
> As a Credit Manager of Sunrise Bank, analyse Meera's loan application and recommend how the bank should use **AI and human judgement** to arrive at a **fair and responsible loan decision**. *(10 marks)*

### Model Answer

**1. Understanding the AI Risk Flag (2 marks)**
- The AI model flagged **high risk** due to:
  - **Irregular income** (₹55,000–₹75,000 monthly variation)
  - **Two delayed payments** in the previous year
- The AI's role is to **highlight patterns and estimate risk** — not to make the final decision.

**2. Analysing Meera's Full Profile (3 marks)**

| Factor | Analysis |
|--------|----------|
| **Income** | ₹55,000–₹75,000 monthly; average ~₹65,000. Existing EMIs ₹18,000 = ~28% of average income — within reasonable limits. |
| **Repayment History** | Two delays last year, but **recent payments are regular** — shows improvement. |
| **Explanation** | Delays were due to a **temporary family illness** — a one-time event, not a pattern of wilful default. |
| **Supporting Documents** | Recent bank statements and business records **verify** her explanation and current stability. |
| **Loan Amount** | ₹8,00,000 business loan — purpose is productive (business), which supports repayment capacity. |

**3. Role of Human Judgement (2 marks)**
- The **Credit Officer** should:
  - **Verify** the documents and explanation.
  - **Check** unusual cases and relevant context.
  - **Apply bank policy** and approval authority.
  - Consider **recent repayment regularity** and **business viability**.
- The AI flag is a **starting point for closer review**, not an automatic rejection.

**4. Recommendation (2 marks)**
- **Do not reject automatically.** The AI flag should trigger **further human review**.
- **Verify** the illness explanation and recent financial records.
- Consider **conditional approval** (e.g., lower amount, co-signer, or monitoring) if policy permits.
- **Document** the decision and rationale.
- Provide Meera a **clear process** to ask questions or request review.

**5. Responsible AI Principles Applied (1 mark)**
- **Fairness:** Consider full context, not just the score.
- **Explainability:** Understand why the AI flagged risk.
- **Human accountability:** Credit Manager owns the final decision.
- **Transparency:** Communicate the decision and reasoning to the customer.

> **Conclusion:** AI provides a **useful risk signal**, but Meera's case shows why **human judgement, verification, and context** are essential for **fair and responsible lending**.

```mermaid
flowchart TD
    A[AI High-Risk Flag] --> B[Human Review Triggered]
    B --> C[Verify Documents & Explanation]
    C --> D[Assess Full Profile]
    D --> E{Policy & Context Satisfied?}
    E -- Yes --> F[Conditional / Full Approval]
    E -- No --> G[Decline with Clear Reasons]
    F --> H[Document Decision]
    G --> H
    H --> I[Customer Review Process]
```

---

## Master Summary Diagram

```mermaid
flowchart TD
    A[AI in Credit Risk & Loan Approval] --> B[Foundations]
    A --> C[AI Assessment Process]
    A --> D[Customer Data]
    A --> E[Evaluation]
    A --> F[Responsible AI]
    
    B --> B1[Credit Risk]
    B --> B2[Credit Score]
    B --> B3[Loan Default]
    
    C --> C1[Collect Data]
    C --> C2[Check Data]
    C --> C3[Predict Risk]
    C --> C4[Review Decision]
    
    D --> D1[Income & Employment]
    D --> D2[Existing Obligations]
    D --> D3[Credit History]
    D --> D4[Loan Details]
    D --> D5[Banking Cash Flow]
    D --> D6[Application Details]
    
    E --> E1[Benefits: Speed, Scale, Consistency]
    E --> E2[Risks: Bias, Data, Privacy, Over-Reliance]
    
    F --> F1[AI Model: Estimates Risk]
    F --> F2[Credit Officer: Checks Context]
    F --> F3[Bank Policy: Rules & Compliance]
```

---

*Notes generated from "Statistical Machine Learning | Lecture 12: AI in Credit Risk and Loan Approval".*