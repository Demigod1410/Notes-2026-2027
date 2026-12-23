# Examination Questions – Model Answers (5 Marks Each)

**Source:** Question and Answers.docx | **Context:** Lecture 12 – AI in Credit Risk and Loan Approval


## Q1. Define credit risk. Explain why it is important for banks.

**Definition:** Credit risk is the possibility that a borrower may fail to repay a loan or meet financial obligations according to the agreed terms, resulting in financial losses for the bank.

**Importance of Credit Risk for Banks:**

1. **Prevents Financial Losses:** Assessing credit risk helps banks identify borrowers who may fail to repay and take appropriate precautions before lending.
2. **Improves Lending Decisions:** Banks can evaluate the repayment capacity of customers before approving loans, ensuring informed decisions.
3. **Maintains Profitability:** Effective credit risk management reduces loan defaults and helps banks maintain profits.
4. **Protects Bank Stability:** Managing credit risk helps banks maintain sufficient funds and remain financially stable.
5. **Supports Regulatory Compliance:** Banks must follow banking regulations and maintain appropriate capital to manage potential credit losses.

**Example:** If a customer applies for a loan of ₹10 lakh, the bank evaluates the customer's income, existing loans, and repayment history to determine whether the customer can repay the loan.

```mermaid
flowchart LR
    A[Credit Risk Assessment] --> B[Prevents Losses]
    A --> C[Improves Decisions]
    A --> D[Maintains Profitability]
    A --> E[Protects Stability]
    A --> F[Regulatory Compliance]
```


## Q2. What is a credit score? Explain any four factors that may influence it.

**Definition:** A credit score is a numerical value that represents a borrower's creditworthiness based on their credit history and repayment behaviour. In India, CIBIL credit scores generally range from **300 to 900**. A higher score indicates better creditworthiness.

**Four Factors Influencing Credit Score:**

1. **Payment History:** Regular and timely repayment of loans and credit card bills positively influences the credit score. Delayed or missed payments can reduce the score.
2. **Credit Utilisation:** This refers to the percentage of available credit being used. High credit utilisation may negatively affect the credit score.
3. **Length of Credit History:** A longer credit history with responsible repayment behaviour helps lenders assess the borrower's financial reliability.
4. **Credit Mix:** Having different types of credit (home loans, personal loans, credit cards) and managing them responsibly can positively influence the credit score.

**Example:** A customer who pays EMIs regularly, maintains low credit card balances, and has a good repayment history is likely to have a better credit score than a customer who frequently misses payments.

```mermaid
mindmap
  root((Credit Score Factors))
    Payment History
      Timely EMIs
      Credit Card Bills
    Credit Utilisation
      Percentage Used
      Low Balance Preferred
    Length of History
      Longer = Better
    Credit Mix
      Home Loan
      Personal Loan
      Credit Cards
```


## Q3. Define loan default. Differentiate a delayed EMI from loan default.

**Definition:** Loan default occurs when a borrower fails to meet the repayment obligations of a loan according to the terms and conditions agreed upon with the lender.

**Difference Between Delayed EMI and Loan Default:**

| Basis | **Delayed EMI** | **Loan Default** |
|-------|-----------------|------------------|
| **Meaning** | A scheduled loan instalment is not paid by its due date. | The borrower fails to fulfil repayment obligations as defined in the loan agreement. |
| **Duration** | May involve a short payment delay. | May involve continued non-payment or a breach of repayment conditions. However, even a single missed payment may constitute default under some loan agreements. |
| **Financial Consequences** | May result in late payment charges. | May result in additional charges, recovery action, or other contractual consequences. |
| **Credit Score Impact** | A reported late payment may negatively affect the credit score. | Default can seriously damage the borrower's credit history and reduce future borrowing opportunities. |
| **Bank Action** | The bank may send reminders requesting payment. | The bank may initiate recovery procedures according to applicable rules and the loan agreement. |

**Example:**
- **Delayed EMI:** A customer misses the EMI due date but pays the instalment five days later.
- **Loan Default:** A customer repeatedly fails to repay outstanding instalments and does not resolve the overdue amount, leading the bank to initiate recovery action.

```mermaid
flowchart TD
    A[Missed EMI Due Date] --> B{Paid Shortly After?}
    B -- Yes --> C[Delayed EMI: Late Charges]
    B -- No --> D{Repeated Non-Payment?}
    D -- Yes --> E[Loan Default: Recovery Action]
    D -- No --> F[Overdue: Reminders Sent]
    C --> G[Credit Score Impact]
    E --> H[Serious Credit Damage]
```


## Q4. Explain how AI helps a bank assess a loan application.

**Overview:** Artificial Intelligence (AI) helps banks assess loan applications by analysing customer data and identifying patterns associated with creditworthiness and repayment risk.

**How AI Supports Loan Assessment:**

1. **Data Analysis:** AI analyses large amounts of customer information, including income, existing loans, credit history, and repayment behaviour.
2. **Credit Risk Prediction:** Machine learning models can estimate the probability that a borrower may default on a loan.
3. **Faster Loan Processing:** AI can automate parts of the loan evaluation process, reducing the time required to assess applications.
4. **Identification of Risk Patterns:** AI can identify complex relationships between customer characteristics and previous loan defaults that may be difficult to detect manually.
5. **Decision Support:** AI provides risk scores or recommendations that help bank officers make informed lending decisions.

**Example:** A customer applies for a personal loan of ₹5 lakh. An AI system analyses the customer's income, existing debt, credit score, and repayment history. It estimates the customer's probability of default and provides a risk assessment to support the bank's lending decision.

> **Important:** AI-based assessments should be monitored for **accuracy, fairness, and transparency**. **Human review** is important, especially for high-risk or uncertain decisions.

```mermaid
flowchart LR
    A[Loan Application] --> B[AI: Data Analysis]
    B --> C[Risk Prediction]
    C --> D[Risk Score / Recommendation]
    D --> E[Bank Officer: Human Review]
    E --> F[Final Decision]
```


## Q5. Describe any five types of customer information used in credit risk assessment.

**Overview:** Banks use different types of customer information to evaluate the ability and willingness of borrowers to repay loans.

**Five Types of Customer Information:**

1. **Income Information:** Details about salary, business income, and other regular earnings help banks determine the customer's repayment capacity.
2. **Employment Information:** Employment status, job stability, and length of employment help banks evaluate the reliability of the customer's income.
3. **Credit History:** Previous loans, credit card payments, delayed payments, and defaults help banks understand the customer's past repayment behaviour.
4. **Existing Financial Obligations:** Information about outstanding loans, EMIs, and other financial commitments helps banks determine how much additional debt a customer can afford.
5. **Assets and Liabilities:** Information about savings, property, investments, and outstanding debts helps banks assess the customer's overall financial position.

**Example:** A customer applying for a home loan provides salary details, employment information, bank statements, existing loan details, and credit history. The bank uses this information to evaluate whether the customer has sufficient financial capacity to repay the proposed home loan.

```mermaid
mindmap
  root((Customer Information))
    Income
      Salary
      Business Income
    Employment
      Status
      Stability
      Length
    Credit History
      Previous Loans
      Delayed Payments
      Defaults
    Existing Obligations
      Outstanding Loans
      EMIs
    Assets & Liabilities
      Savings
      Property
      Investments
```


## Q6. Explain any three benefits and any two risks of AI-based credit decisions.

**Overview:** AI-based credit decisions involve using Artificial Intelligence and machine learning models to analyse borrower information and support loan approval decisions.

### Three Benefits of AI-Based Credit Decisions

1. **Faster Decision-Making:** AI systems can analyse large amounts of customer data quickly, reducing the time required to evaluate loan applications.
   - *Example:* AI can help banks evaluate applications automatically instead of relying entirely on manual processing.

2. **Improved Risk Assessment:** AI models can identify complex patterns in customer data and help banks estimate the probability of loan default.
   - *Example:* A machine learning model may identify combinations of high debt, irregular income, and previous missed payments that indicate increased credit risk.

3. **Consistent Decision-Making:** AI systems can evaluate applications using predefined criteria and models, helping banks apply the same assessment process across similar applications.
   - *Example:* Applicants with similar financial characteristics can be evaluated using consistent criteria.

### Two Risks of AI-Based Credit Decisions

1. **Bias and Discrimination:** If AI models are trained using biased or unrepresentative historical data, they may produce unfair lending decisions for certain groups of customers.
   - *Example:* If historical lending data reflects unfair treatment of a particular group, the AI model may learn and reproduce those patterns.

2. **Lack of Explainability:** Some AI models are complex, making it difficult to understand why a particular loan application was approved or rejected.
   - *Example:* A bank may find it difficult to explain the reasons behind a loan rejection if it relies on a complex machine learning model without suitable explanation methods.

```mermaid
flowchart TD
    A[AI-Based Credit Decisions] --> B[Benefits]
    A --> C[Risks]
    B --> B1[Faster Decision-Making]
    B --> B2[Improved Risk Assessment]
    B --> B3[Consistent Decision-Making]
    C --> C1[Bias & Discrimination]
    C --> C2[Lack of Explainability]
    C1 --> D[Human Oversight Required]
    C2 --> D
```


## Conclusion

AI can improve the **speed, consistency, and effectiveness** of credit risk assessment. However, banks must ensure that AI-based decisions are **fair, transparent, accurate, and subject to appropriate human oversight**.

> **Key Takeaway:** AI supports lending decisions — it does not replace human judgement or bank accountability.

---

*Model answers compiled from Question and Answers.docx, aligned with Lecture 12: AI in Credit Risk and Loan Approval.*