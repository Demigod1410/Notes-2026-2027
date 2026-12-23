# Limitations and Risks of Large Language Models (LLMs)
## Lecture 8 — Detailed Study Notes

**Core Message:** *LLMs are useful assistants, not guaranteed sources of truth.*

---

## Learning Objectives

By the end of this lecture, you should be able to:

1. **Explain hallucination** and why LLM answers can be incorrect.
2. **Recognise bias**, context-window limits, and token usage.
3. **Identify privacy**, confidentiality, and over-reliance risks.
4. **Apply simple checks** before using AI-generated information.

```mermaid
mindmap
  root((Limitations & Risks of LLMs))
    Accuracy
      Hallucination
      Outdated / Incomplete Training
      Vague Prompts
    Fairness
      Bias
      Skewed Training Data
    Technical Limits
      Tokens
      Context Window
    Trust & Safety
      Privacy
      Confidentiality
      Over-Reliance
    Mitigation
      Verification Checklist
      Responsible Use
      Human Judgement
```

---

## 1. Hallucination

### Definition
> **Hallucination** occurs when an LLM produces information that **sounds convincing but is false, made-up, or unsupported**.

Key characteristics:
- The answer is written **confidently**, even when the model does not know the correct fact.
- Fluent language does **not** guarantee factual accuracy.

### Examples

| Context | Hallucination Example |
|---------|----------------------|
| Academic | A student asks for a research paper citation; the AI **invents an author, journal, or publication year**. |
| Business | An AI assistant gives a **made-up company policy** or an **incorrect product specification**. |
| Banking | AI provides a **precise RBI circular number that does not exist**, with an **incorrect effective date**. |

### Case Example: RBI Loan Fee Rule
- **Question asked:** *"What is the latest RBI rule on a specific loan fee?"*
- **Expected:** An accurate, current regulatory answer.
- **Possible hallucinated response:**
  - AI gives a precise circular number that does not exist.
  - It states an incorrect effective date.
  - The answer sounds formal, but the details are false.
- **Safe response:** Verify the circular number, date, and rule on the **official RBI source**.

```mermaid
flowchart TD
    A[User asks a factual question] --> B[LLM generates fluent answer]
    B --> C{Is the answer verified?}
    C -- No --> D[Hallucination risk: false facts, fake citations]
    C -- Yes --> E[Check official source]
    E --> F[Reliable answer]
    D --> E
```

> **Remember:** A fluent answer is not necessarily a factual answer.

---

## 2. Why Do LLMs Sometimes Give Incorrect Answers?

| Reason | Explanation |
|--------|-------------|
| **Pattern-based generation** | LLMs generate likely next words based on patterns learned during training; they do **not automatically verify every fact**. |
| **Training data limits** | Training information may be **incomplete, outdated, or inaccurate**. |
| **Prompt ambiguity** | A **vague or confusing prompt** can lead to a wrong interpretation. |
| **Missing current info** | The model may **lack current information** or access to the required document. |

**Example:** Asking *"What is the current market share?"* without specifying **country, industry, or date** can produce an unreliable answer.

```mermaid
flowchart LR
    A[Incomplete Training Data] --> D[Incorrect Answer]
    B[Vague Prompt] --> D
    C[No Access to Current Info] --> D
    D --> E[Verification Required]
```

---

## 3. Bias in AI

### Definition
> **Bias** means an AI system produces **unfair or systematically different results** for some people or groups.

### Sources of Bias
- **Unbalanced training data**
- **Historical decisions** (past data reflects past discrimination)
- **Task design** (how the problem is framed)

### Examples

| Domain | Bias Example |
|--------|--------------|
| **Recruitment** | A recruitment tool trained on past hiring data may **favour profiles similar to those hired earlier**. |
| **Banking** | A loan-support model may give **poorer recommendations** if its historical data **under-represents certain customer groups**. |

### Mitigation
- **Test results across relevant groups** (fairness testing).
- **Keep human review** for important decisions.
- Check AI output for **fairness**, not only accuracy.

```mermaid
flowchart TD
    A[Historical Data with Past Bias] --> B[LLM Training]
    B --> C[Biased Output]
    C --> D[Unfair Decisions]
    D --> E[Group Testing + Human Review]
    E --> F[Fairer Outcomes]
```

---

## 4. Tokens

### Definition
> A **token** is a small piece of text processed by an LLM.

- A token may be a **whole word**, **part of a word**, **punctuation**, or a **space-related unit**.
- **Tokens are not always equal to words.**

### Simple Examples
- `"AI is useful."` is split into **several tokens**.
- A **long technical word** may be split into **multiple tokens**.
- **More text** generally means **more tokens** to process.

### Why It Matters
- **Token limits** can affect how much text a model can **read or generate**.

### Practical Classroom Example
A manager pastes a **100-page annual report** into an AI tool and asks for a summary:
- The report contains **far more text** than a short prompt or email.
- The tool may **not process the entire report in one request**, depending on its token limit.
- **Practical approach:** Summarise sections separately, then **combine the verified summaries**.
- **Do not assume** that one page always equals a fixed number of tokens.

```mermaid
flowchart LR
    A["AI is useful."] --> B[Token 1: "AI"]
    A --> C[Token 2: " is"]
    A --> D[Token 3: " useful"]
    A --> E[Token 4: "."]
```

---

## 5. Context Window

### Definition
> The **context window** is the amount of information an LLM can consider in a **single interaction**.

### What It Includes
- The **current prompt**
- **Earlier conversation**
- **Uploaded text**
- The **model's response**

### Key Points
- If the conversation or document is **too long**, some **earlier information may not be available** to the model.
- **Example:** After a very long conversation, the AI may **miss a condition mentioned much earlier**.
- A **larger context window** can handle more information, but it **does not guarantee perfect understanding**.

```mermaid
flowchart TD
    A[Single Interaction] --> B[Context Window]
    B --> C[Current Prompt]
    B --> D[Earlier Conversation]
    B --> E[Uploaded Text]
    B --> F[Model Response]
    G[Exceeds Window] --> H[Earlier Info Lost]
```

---

## 6. Tokens vs Context Window

| Aspect | **Tokens** | **Context Window** |
|--------|------------|--------------------|
| **What it is** | Small units of text processed by the model | The model's working capacity for the interaction |
| **Used for** | Measuring input and output length | Total capacity available for the interaction |
| **Example** | A long report contains **many tokens** | The report may **exceed the available context window** |
| **Analogy** | **Tokens are the items** | **The context window is the size of the basket** |

```mermaid
flowchart LR
    A[Tokens = Items] --> C[Basket = Context Window]
    B[More Tokens = More Items] --> C
    C --> D[If Items exceed Basket, some items don't fit]
```

> **Easy analogy:** *Tokens are the items; the context window is the size of the basket.*

---

## 7. Why AI-Generated Information Must Be Verified

### Risks of Unverified AI Output
- AI may produce **incorrect facts, calculations, dates, quotations, or references**.
- Decisions based on unverified answers can cause **financial, legal, or reputational loss**.

### Verification Actions
- **Check facts** against reliable original sources (official regulations, company records, research publications).
- **Recalculate important figures** independently.
- **Verify citations** before using them.

**Example:** Before submitting an AI-generated GST explanation, check the relevant **official notification or tax guidance**.

### The 5-Step Verification Checklist

| Step | Check | Question to Ask |
|------|-------|-----------------|
| 1 | **Facts** | Are names, dates, figures, and definitions correct? |
| 2 | **Sources** | Does the cited document or website actually exist? |
| 3 | **Currency** | Is the information up to date? |
| 4 | **Calculations** | Recalculate important totals and percentages. |
| 5 | **Suitability** | Is the answer complete, unbiased, and relevant to the task? |

> For **high-impact decisions**, involve a **qualified human reviewer**.

```mermaid
flowchart TD
    A[AI-Generated Output] --> B[1. Check Facts]
    B --> C[2. Check Sources]
    C --> D[3. Check Currency]
    D --> E[4. Check Calculations]
    E --> F[5. Check Suitability]
    F --> G{High-Impact Decision?}
    G -- Yes --> H[Qualified Human Reviewer]
    G -- No --> I[Use with Confidence]
    H --> I
```

---

## 8. Privacy and Confidentiality Risks

### Definitions
| Risk | Definition |
|------|------------|
| **Privacy risk** | Arises when **personal information** is entered into an AI tool without proper safeguards. |
| **Confidentiality risk** | Arises when **sensitive business information** is exposed to an unauthorised party. |

### Examples of Sensitive Data
- Customer names
- Phone numbers
- Bank details
- Passwords
- Employee records
- Unpublished financial results

> A user may **unintentionally share confidential information** by pasting an internal report into a public AI tool.

### Safeguards
- Follow **organisational policy**
- Use **approved tools**
- Apply **access controls**
- Comply with **data-protection requirements**

### Unsafe vs Safer Prompting

| ❌ Unsafe Practice | ✅ Safer Practice |
|--------------------|-------------------|
| Paste a customer spreadsheet with **names, account numbers, and balances** | **Remove names and account numbers**; use anonymised sample data |
| Upload **confidential employee salary records** to an unapproved tool | Use only **organisation-approved AI tools and workflows** |
| Share **passwords or access credentials** | **Never enter passwords, authentication codes, or secrets** |

**Example:** Ask AI to analyse a **fictional customer dataset** instead of uploading real customer records.

```mermaid
flowchart TD
    A[Data to be entered into AI tool] --> B{Contains personal/confidential info?}
    B -- Yes --> C[STOP: Anonymise or use approved tool]
    B -- No --> D[Safe to proceed]
    C --> E[Remove names, account numbers, secrets]
    E --> D
```

---

## 9. Over-Reliance on AI

### Definition
> **Over-reliance** means trusting AI too much and accepting its output **without independent thinking or checking**.

### Warning Signs
- People stop **questioning answers**
- People stop **checking sources**
- People stop **applying professional judgement**

### Examples
| Context | Example |
|---------|---------|
| **Academic** | A student submits an AI-generated assignment **without understanding the topic**. |
| **Business** | A manager **approves a loan recommendation only because an AI system suggested it**. |

> **Use AI to support human judgement, not replace accountability.**

```mermaid
flowchart LR
    A[AI Recommendation] --> B{Human Review?}
    B -- No --> C[Over-Reliance Risk]
    B -- Yes --> D[Human Judgement + Accountability]
    C --> D
```

---

## 10. Responsible Use of LLMs

### Guidelines
1. **Use clear prompts** and provide relevant context.
2. **Verify important facts**, sources, and calculations.
3. **Avoid sharing personal, confidential, or restricted information**.
4. **Check outputs for bias**, missing viewpoints, and outdated content.
5. **Keep a human responsible** for important decisions.
6. **Follow institutional and organisational AI-use policies**.

> **Responsible use = AI assistance + verification + privacy + human judgement.**

```mermaid
flowchart TD
    A[Responsible LLM Use] --> B[AI Assistance]
    A --> C[Verification]
    A --> D[Privacy Protection]
    A --> E[Human Judgement]
    B --> F[Effective Work]
    C --> F
    D --> F
    E --> F
```

---

## 11. Classroom Discussion: Identify the Risk

| Scenario | Risk Type |
|----------|-----------|
| **1.** AI gives a fake journal reference. | **Hallucination** |
| **2.** A recruiter uses an AI shortlist that favours one group. | **Bias** |
| **3.** An employee uploads customer account details to a public chatbot. | **Privacy / Confidentiality breach** |
| **4.** A manager accepts an AI forecast without checking the data. | **Over-reliance** |

**Discussion Question:** *What should the user do before relying on the output?*
→ Verify facts/sources, check for bias, protect privacy, apply human judgement.

```mermaid
flowchart LR
    A[Scenario] --> B{Risk Type?}
    B --> C[Fake reference = Hallucination]
    B --> D[Favours one group = Bias]
    B --> E[Uploads customer data = Privacy]
    B --> F[Blind acceptance = Over-Reliance]
```

---

## Key Takeaways

| Concept | Summary |
|---------|---------|
| **Hallucination** | Confident but **false or unsupported** information. |
| **Bias** | **Unfair or systematically skewed** AI output. |
| **Tokens** | Small units of text. |
| **Context Window** | The model's **interaction capacity**. |
| **Verification** | Check **facts, sources, dates, and calculations**. |
| **Privacy** | Do **not expose** personal or confidential data. |
| **Over-Reliance** | Retain **human judgement and accountability**. |

> **LLMs can assist work effectively, but their output must be checked and used responsibly.**

---

## Exam Preparation — 5-Mark Questions

1. **Define hallucination** in LLMs. Explain with **two examples**. *(5 marks)*
2. **What is bias in AI?** Explain how bias can affect **recruitment or loan decisions**. *(5 marks)*
3. **Differentiate between tokens and context window** with suitable examples. *(5 marks)*
4. Explain **any five reasons** why AI-generated information must be verified. *(5 marks)*
5. Discuss **privacy and confidentiality risks** while using LLMs. *(5 marks)*
6. **What is over-reliance on AI?** Suggest measures for responsible use. *(5 marks)*

---

## 10-Mark Case Study: AI Use in a Bank

### Scenario
A bank introduces an **LLM-based assistant** for customer-service employees. Staff use it to answer questions about **loan eligibility, interest rates, and documentation**.

**Incidents observed:**
1. The assistant gives an **incorrect interest-rate condition** and cites a **circular that cannot be found**.
2. An employee **pastes a customer's name, account number, and salary details** into an **unapproved public AI tool**.
3. The assistant gives **less helpful responses for some customer groups**.
4. A few employees begin **copying its answers without checking them**.

```mermaid
flowchart TD
    A[Bank LLM Assistant] --> B[Incorrect rate + fake circular = Hallucination]
    A --> C[Customer data in public tool = Privacy Breach]
    A --> D[Less helpful for some groups = Bias]
    A --> E[Copying without checking = Over-Reliance]
```

### Questions & Model Answers

**a) Identify and explain any four risks in this case. (4 marks)**

| Risk | Explanation |
|------|-------------|
| **Hallucination** | Assistant gives an incorrect interest-rate condition and cites a non-existent circular. |
| **Privacy/Confidentiality breach** | Employee pastes customer name, account number, and salary details into an unapproved public AI tool. |
| **Bias** | Assistant gives less helpful responses for some customer groups. |
| **Over-reliance** | Employees copy answers without checking them. |

**b) Explain how the bank should verify AI-generated answers before sharing them with customers. (2 marks)**

- Apply the **5-step verification checklist**: check facts, sources, currency, calculations, and suitability.
- Verify circular numbers and rates against **official RBI/bank sources**.
- Involve a **qualified human reviewer** for high-impact answers.

**c) Suggest measures to protect customer privacy and reduce bias. (2 marks)**

- **Privacy:** Use only approved AI tools; anonymise data (remove names, account numbers); never enter passwords/secrets; follow data-protection policy.
- **Bias:** Test outputs across customer groups; review training data for under-representation; keep human review for loan decisions.

**d) Explain why human review is necessary in this situation. (2 marks)**

- AI can hallucinate and produce biased or outdated answers.
- Human accountability is required for financial decisions; human judgement ensures fairness, accuracy, and legal compliance.

---

*Notes generated from "Lecture 8: Limitations and Risks of Large Language Models (LLMs)".*