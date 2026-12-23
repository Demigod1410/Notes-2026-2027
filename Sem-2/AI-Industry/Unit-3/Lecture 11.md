# AI in Banking and Financial Services
## Unit 3 | Lecture 11 — Detailed Study Notes

**Theme:** How Artificial Intelligence supports safer, smarter, and more customer-focused banking

**Key Topics:** Credit risk • Fraud detection • Loan default prediction • Customer experience

---

## Learning Outcomes

By the end of this lecture, you should be able to:

1. **Explain** financial services and describe their **life cycle**.
2. **Identify** common ways AI is used in banking.
3. **Explain** credit risk, fraud detection, and loan default prediction.
4. **Describe** how AI can improve customer experience.
5. **Recognise** examples of AI applications in Indian banks.

```mermaid
mindmap
  root((AI in Banking & Financial Services))
    Foundations
      Financial Services
      Life Cycle (7 Stages)
    AI Applications
      Credit Risk Assessment
      Fraud Detection
      Loan Default Prediction
      Customer Experience
    Indian Examples
      HDFC EVA
      SBI Chatbot
      ICICI AI/ML
    Evaluation
      Benefits
      Limitations
      Responsible Use
```

---

## 1. What Are Financial Services?

### Definition
> **Financial services** are services provided by **banks and financial institutions** to help people and businesses **manage money**.

### Scope
They include:
- **Accepting deposits**
- **Providing loans**
- **Making payments**
- **Insurance**
- **Investments**
- **Money transfers**

### Examples
- Savings account
- Home loan
- Debit card
- Life insurance
- Mutual fund

> **Main Purpose:** Make **saving, borrowing, payments, and financial protection** easier.

```mermaid
flowchart LR
    A[Financial Services] --> B[Deposits]
    A --> C[Loans]
    A --> D[Payments]
    A --> E[Insurance]
    A --> F[Investments]
    A --> G[Money Transfers]
```

---

## 2. Types of Financial Services

| Type | Examples |
|------|----------|
| **Banking** | Savings accounts, current accounts, deposits, and loans |
| **Payments** | UPI, debit cards, credit cards, NEFT, and RTGS |
| **Insurance** | Life, health, motor, and property insurance |
| **Investments** | Mutual funds, shares, bonds, and retirement products |
| **Lending** | Personal, education, vehicle, and business loans |

```mermaid
mindmap
  root((Types of Financial Services))
    Banking
      Savings Accounts
      Current Accounts
      Deposits
      Loans
    Payments
      UPI
      Debit Cards
      Credit Cards
      NEFT / RTGS
    Insurance
      Life
      Health
      Motor
      Property
    Investments
      Mutual Funds
      Shares
      Bonds
      Retirement Products
    Lending
      Personal Loans
      Education Loans
      Vehicle Loans
      Business Loans
```

---

## 3. Life Cycle of Financial Services

> A customer's journey from **discovering a service** to **receiving ongoing support**.

### The 7 Stages

```mermaid
flowchart LR
    A["1. Awareness<br/>Learns about a product"] --> B["2. Application<br/>Submits an application"]
    B --> C["3. Assessment<br/>Identity, income and risk checks"]
    C --> D["4. Approval<br/>Decision and terms shared"]
    D --> E["5. Delivery<br/>Account, loan or policy activated"]
    E --> F["6. Servicing<br/>Payments, queries and support"]
    F --> G["7. Review<br/>Renewal, retention or closure"]
```

| Stage | Name | What Happens |
|-------|------|--------------|
| **1** | **Awareness** | Customer learns about a product |
| **2** | **Application** | Customer submits an application |
| **3** | **Assessment** | Identity, income, and risk checks |
| **4** | **Approval** | Decision and terms shared |
| **5** | **Delivery** | Account, loan, or policy activated |
| **6** | **Servicing** | Payments, queries, and support |
| **7** | **Review** | Renewal, retention, or closure |

### Role of AI Across the Life Cycle
> AI can support **multiple stages**: answering enquiries, checking applications, assessing risk, monitoring transactions, and assisting customers after service delivery.

---

## 4. How Is AI Used in Banking?

### AI Capabilities in Banking
- **Uses data and computer-based models** to **identify patterns, make predictions, and support decisions**.
- Banks use AI to:
  - **Detect unusual transactions**
  - **Assess loan applications**
  - **Predict possible loan defaults**
- **AI chatbots** answer common customer questions **at any time**.
- AI can **analyse customer needs** and **suggest relevant products or reminders**.
- AI **supports employees**; important decisions need **suitable controls and human oversight**.

### AI Across the Banking Service Life Cycle

| Life Cycle Stage | AI Role |
|------------------|---------|
| **Awareness** | Analyse customer needs and personalise product information. |
| **Application** | Read forms and help check whether documents are complete. |
| **Assessment** | Support credit-risk analysis and identity checks. |
| **Approval** | Provide decision support using bank-approved rules and models. |
| **Delivery and Servicing** | Assist with account opening, payments, and customer queries. |
| **Review** | Identify service issues, predict churn, and support customer retention. |

```mermaid
flowchart TD
    A[Awareness: Personalise Info] --> B[Application: Check Documents]
    B --> C[Assessment: Credit Risk + Identity]
    C --> D[Approval: Decision Support]
    D --> E[Delivery & Servicing: Assist Queries]
    E --> F[Review: Churn Prediction]
```

---

## 5. What Is Credit Risk?

### Definition
> **Credit risk** is the **possibility that a borrower may not repay a loan** or may not repay it **on time**.

### When Banks Assess Credit Risk
- **Before approving a loan**
- **During the repayment period**

### Information Used
- **Income**
- **Existing loans**
- **Repayment history**
- **Credit score**
- **Employment details**

### Role of AI
> AI can **analyse patterns in this information** to help **estimate the likelihood of repayment problems**.

**Example:** Irregular repayments and high existing debt may require **closer assessment**.

```mermaid
flowchart LR
    A[Income] --> E[Credit Risk Assessment]
    B[Existing Loans] --> E
    C[Repayment History] --> E
    D[Credit Score] --> E
    F[Employment Details] --> E
    E --> G[Likelihood of Repayment Problems]
```

### AI for Credit Risk Assessment

| AI Capability | Description |
|---------------|-------------|
| **Multi-factor analysis** | Examine many factors together instead of relying on only one indicator. |
| **Pattern identification** | Identify patterns linked with timely repayment or repayment difficulty. |
| **Prioritisation** | Help prioritise applications for further review. |

### Bank Responsibilities
The bank must check:
- **Data quality**
- **Explainability**
- **Fairness**
- **Compliance**

> **An AI score should not automatically replace a fair and accountable lending process.**

```mermaid
flowchart TD
    A[AI Credit Risk Score] --> B{Check}
    B --> C[Data Quality]
    B --> D[Explainability]
    B --> E[Fairness]
    B --> F[Compliance]
    C --> G[Fair & Accountable Lending]
    D --> G
    E --> G
    F --> G
```

---

## 6. What Is Fraud Detection?

### Definition
> **Fraud detection** means identifying **transactions or activities that may be dishonest or unauthorised**.

### Examples of Fraud
- **Stolen-card transactions**
- **Account takeover**
- **Suspicious digital payments**

### How AI Works
> AI **learns patterns of normal activity** and **flags transactions that look unusual**.

**Example:** A card usually used in **Pune** suddenly shows a **high-value transaction in another country**. The bank may **flag the transaction and contact the customer for verification**.

```mermaid
flowchart LR
    A[Normal Pattern: Card used in Pune] --> B[Anomaly: High-value transaction abroad]
    B --> C[AI Flags Transaction]
    C --> D[Bank Contacts Customer]
    D --> E[Verification]
```

### How AI Helps Detect Fraud

| Step | AI Action |
|------|-----------|
| **1** | Monitors transactions **as they take place**. |
| **2** | Checks **unusual amount, location, device, frequency, or transaction pattern**. |
| **3** | Compares current activity with the **customer's usual behaviour**. |
| **4** | Assigns a **risk score** or sends an **alert for investigation**. |
| **5** | **Human investigators and bank controls** confirm whether the activity is genuine fraud. |

```mermaid
flowchart TD
    A[Transaction Occurs] --> B[AI Monitors in Real Time]
    B --> C{Unusual Pattern?}
    C -- No --> D[Process Normally]
    C -- Yes --> E[Assign Risk Score]
    E --> F[Alert for Investigation]
    F --> G[Human Investigator Confirms]
    G --> H{Genuine Fraud?}
    H -- Yes --> I[Block & Report]
    H -- No --> D
```

---

## 7. What Is Loan Default Prediction?

### Definition
> **Loan default prediction** estimates **whether a borrower may fail to make loan repayments**.

### Information Analysed by AI
- **Past repayment behaviour**
- **Income**
- **Debt**
- **Loan details**

### Purpose
- Identify borrowers who may need **closer monitoring** or **early support**.

**Example:** Repeated **missed EMIs** and **rising outstanding debt** may indicate **increased default risk**. The bank can **contact the borrower early** and discuss **suitable repayment support**.

```mermaid
flowchart LR
    A[Past Repayment] --> D[Default Prediction Model]
    B[Income] --> D
    C[Debt & Loan Details] --> D
    D --> E[High-Risk Borrower Identified]
    E --> F[Early Contact & Repayment Support]
```

---

## 8. Credit Risk vs Fraud Detection vs Default Prediction

| Aspect | **Credit Risk** | **Fraud Detection** | **Loan Default Prediction** |
|--------|-----------------|---------------------|-----------------------------|
| **Core Question** | What is the possibility that the borrower will **not repay** the loan? | Does this transaction or activity look **suspicious or unauthorised**? | Is this borrower likely to **miss repayments or default**? |
| **Focus** | Lending assessment | Transaction monitoring | Future repayment behaviour |
| **Example** | Supports lending assessment | Flags an unusual UPI payment | Identifies a borrower who may miss future EMIs |

```mermaid
flowchart TD
    A[AI in Lending & Transactions] --> B[Credit Risk]
    A --> C[Fraud Detection]
    A --> D[Loan Default Prediction]
    B --> E[Will borrower repay?]
    C --> F[Is transaction suspicious?]
    D --> G[Will borrower miss future EMIs?]
```

---

## 9. What Is Customer Experience Management?

### Definition
> **Customer experience management** means **understanding and improving a customer's interactions with a bank**.

### AI Applications

| Application | Description |
|-------------|-------------|
| **AI Chatbots** | Answer routine questions about **balances, branch timings, and required documents**. |
| **Personalisation** | Personalise **alerts, reminders, and product information** based on customer needs. |
| **Speech and Text Analysis** | Help banks **understand complaints and service problems**. |

### Qualities of Good Customer Experience
- **Convenient**
- **Secure**
- **Accessible**
- **Fair**

```mermaid
mindmap
  root((Customer Experience Management))
    AI Chatbots
      Balances
      Branch Timings
      Required Documents
    Personalisation
      Alerts
      Reminders
      Product Info
    Speech & Text Analysis
      Complaints
      Service Problems
    Qualities
      Convenient
      Secure
      Accessible
      Fair
```

---

## 10. Examples of AI Applications in Indian Banks

| Bank | AI Application |
|------|----------------|
| **HDFC Bank** | **EVA**, an AI-enabled virtual assistant, has been used to answer customer banking queries. |
| **State Bank of India (SBI)** | SBI has used **AI-enabled conversational assistance** through its chatbot initiatives. |
| **ICICI Bank** | AI and machine learning are used in **customer assistance, analytics, and fraud-risk monitoring**. |
| **Across the Sector** | **Transaction monitoring, document processing, chatbots, and risk analytics**. |

> **Note:** Specific tools and features may change; banks' **latest official information** should be checked.

```mermaid
flowchart LR
    A[Indian Banks AI] --> B[HDFC: EVA Virtual Assistant]
    A --> C[SBI: Conversational Chatbot]
    A --> D[ICICI: AI/ML for Assistance & Fraud]
    A --> E[Sector-Wide: Monitoring, Documents, Analytics]
```

---

## 11. Classroom Example: A Loan Application

### The Scenario
A customer applies for a **personal loan**.

### Step-by-Step Process

```mermaid
flowchart TD
    A[Customer Applies for Personal Loan] --> B[Bank Checks Income, EMIs, Repayment History]
    B --> C[AI Model Identifies Repayment Difficulty Patterns]
    C --> D[Application Flagged for Further Review]
    D --> E[Bank Employee Checks Records]
    E --> F[Applies Bank Policy]
    F --> G[Communicates Decision]
```

> **Key Point:** The application is **flagged for further review** rather than **automatically rejected**. A **bank employee** checks records, applies bank policy, and communicates the decision.

---

## 12. Benefits and Limitations of AI in Banking

### Benefits

| # | Benefit |
|---|---------|
| 1 | **Faster processing** |
| 2 | **Continuous transaction monitoring** |
| 3 | **Quicker routine responses** |
| 4 | **Ability to analyse large volumes of data** and identify patterns |

### Limitations

| # | Limitation |
|---|------------|
| 1 | **Inaccurate or incomplete data** can produce poor results |
| 2 | **Bias** |
| 3 | **Privacy breaches** |
| 4 | **Cyber risks** |
| 5 | **Lack of clear explanations** |

### Responsible Use Requires
- **Secure data handling**
- **Regular testing**
- **Clear policies**
- **Human oversight**

```mermaid
flowchart TD
    A[AI in Banking] --> B[Benefits]
    A --> C[Limitations]
    B --> B1[Faster Processing]
    B --> B2[Continuous Monitoring]
    B --> B3[Quick Responses]
    B --> B4[Large Data Analysis]
    C --> C1[Inaccurate Data]
    C --> C2[Bias]
    C --> C3[Privacy Breaches]
    C --> C4[Cyber Risks]
    C --> C5[Lack of Explainability]
    B1 --> D[Responsible Use]
    C1 --> D
    D --> E[Secure Data + Testing + Policies + Human Oversight]
```

---

## 13. Quick Recap

| Concept | Summary |
|---------|---------|
| **Financial Services** | Help people and businesses **save, borrow, pay, invest, and manage risk**. |
| **Life Cycle** | **Awareness → Application → Assessment → Approval → Delivery → Servicing → Review**. |
| **AI Support** | Credit-risk assessment, fraud detection, default prediction, and customer service. |
| **AI's Role** | **Decision support**; banks remain responsible for **fair, secure, and accurate service**. |

---

## Exam Preparation — 5-Mark Questions

1. **Define financial services** and explain **any four types** with examples. *(5 marks)*
2. **Explain the life cycle of financial services** with a suitable diagram. *(5 marks)*
3. **Explain how AI is used in banking** with **four practical examples**. *(5 marks)*
4. **Differentiate between credit risk, fraud detection, and loan default prediction**. *(5 marks)*
5. **Explain how AI improves customer experience management** in banks. *(5 marks)*
6. **Describe any four AI applications** used by Indian banks. *(5 marks)*

---

## 10-Mark Case Study

### Scenario
A bank receives **many personal-loan applications** and faces an **increase in suspicious digital transactions**. Customers also complain that **routine queries take too long to resolve**.

The bank plans to use AI to:
- **Assess credit risk**
- **Predict possible loan defaults**
- **Detect suspicious transactions**
- **Introduce a customer-service chatbot**

```mermaid
flowchart TD
    A[Bank Challenges] --> B[Many Loan Applications]
    A --> C[Suspicious Digital Transactions]
    A --> D[Slow Routine Query Resolution]
    B --> E[AI Credit Risk & Default Prediction]
    C --> F[AI Fraud Detection]
    D --> G[AI Customer-Service Chatbot]
```

### Questions & Model Answers

**a) Explain how AI can support credit-risk assessment and loan default prediction. (3 marks)**

- **Credit risk:** AI analyses **income, existing loans, repayment history, credit score, and employment details** to estimate the likelihood of repayment problems. It examines **many factors together** and identifies patterns linked with timely repayment or difficulty.
- **Default prediction:** AI analyses **past repayment behaviour, income, debt, and loan details** to identify borrowers who may need **closer monitoring or early support** (e.g., repeated missed EMIs and rising outstanding debt).
- **Outcome:** Helps the bank **prioritise applications for review** and **contact borrowers early** with repayment support.

**b) Explain how AI can help detect suspicious transactions. (2 marks)**

- AI **monitors transactions in real time** and checks for **unusual amount, location, device, frequency, or pattern**.
- It **compares current activity with the customer's usual behaviour** and assigns a **risk score** or sends an **alert for investigation**.
- **Human investigators** confirm whether the activity is genuine fraud.

**c) Suggest two ways an AI chatbot can improve customer experience. (2 marks)**

1. **24/7 availability:** Answers routine questions about **balances, branch timings, and required documents** at any time, reducing wait times.
2. **Personalisation:** Provides **personalised alerts, reminders, and product information** based on customer needs, making interactions more convenient and relevant.

**d) Identify three risks or controls the bank should consider before implementation. (3 marks)**

| Risk | Control |
|------|---------|
| **Inaccurate or incomplete data** | Ensure **data quality checks** and regular testing. |
| **Bias** | Test models for **fairness** across customer groups; keep human oversight. |
| **Privacy breaches** | Use **secure data handling**, access controls, and approved tools. |
| **Cyber risks** | Implement **security controls** and monitoring. |
| **Lack of explainability** | Ensure models provide **clear explanations** and decisions can be reviewed. |

> **Any three risks/controls** are sufficient for full marks.

---

## Master Summary Diagram

```mermaid
flowchart TD
    A[AI in Banking & Financial Services] --> B[Financial Services Foundation]
    A --> C[Life Cycle]
    A --> D[AI Applications]
    A --> E[Indian Bank Examples]
    A --> F[Evaluation]
    
    B --> B1[Banking]
    B --> B2[Payments]
    B --> B3[Insurance]
    B --> B4[Investments]
    B --> B5[Lending]
    
    C --> C1[Awareness]
    C --> C2[Application]
    C --> C3[Assessment]
    C --> C4[Approval]
    C --> C5[Delivery]
    C --> C6[Servicing]
    C --> C7[Review]
    
    D --> D1[Credit Risk]
    D --> D2[Fraud Detection]
    D --> D3[Default Prediction]
    D --> D4[Customer Experience]
    
    E --> E1[HDFC EVA]
    E --> E2[SBI Chatbot]
    E --> E3[ICICI AI/ML]
    
    F --> F1[Benefits]
    F --> F2[Limitations]
    F --> F3[Responsible Use]
```

---

*Notes generated from "Unit 3 | Lecture 11: AI in Banking and Financial Services".*