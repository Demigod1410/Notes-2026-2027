# LLM Fundamentals: Capabilities and Limitations
## Detailed Study Notes

**Session Scope:** Concepts and practical understanding — *not* programming or mathematics.

**Topics Covered:** Tokens • Training • Context window • Capabilities • Limitations • Model landscape

---

## Learning Outcomes

By the end of this session, you should be able to:

1. **Explain** in simple terms what a Large Language Model (LLM) is.
2. **Describe** tokens, training, and context window at a conceptual level.
3. **Explain** why an LLM generates responses **one token at a time**.
4. **Identify** common business and academic capabilities of LLMs.
5. **Recognise** limitations and decide when **human verification** is necessary.
6. **Distinguish** broad categories in today's LLM model landscape.

```mermaid
mindmap
  root((LLM Fundamentals))
    Definition
      Large
      Language
      Model
    Mechanics
      Tokens
      Training vs Inference
      Context Window
    Capabilities
      Generate & Rewrite
      Summarise & Extract
      Explain & Tutor
      Translate & Transform
      Code & Analysis
    Limitations
      Hallucination
      Bias
      Outdated Info
      Ambiguity
      Reasoning Errors
      Privacy
    Landscape
      Proprietary
      Open-weight
      Small/Specialised
      Multimodal
```

---

## 1. What is a Large Language Model (LLM)?

### Breaking Down the Term

| Component | Meaning |
|-----------|---------|
| **Large** | Trained using **very large collections of data** and a **large number of adjustable internal parameters**. |
| **Language** | Learns **statistical patterns in text** and, in many systems, other forms of information too. |
| **Model** | A **computational system** that uses learned patterns to **generate or transform content**. |

### Simple Explanation
> An LLM receives an **instruction or question** and generates a **response based on patterns learned during training**.

> **Important:** An LLM is **not a human mind** or a **database that simply retrieves one stored answer**.

---

## 2. What is an LLM? (In Practice)

### Large — In Practice
- **One model** can answer a policy question, summarise a complaint, and draft a reply in **English or Hindi**.
- **Older systems** needed a **separate tool for each task**.
- **Trade-off:** Training needs **thousands of GPUs**, so most firms **rent a model through an API** instead of building one.

### Language — In Practice
- **Code is treated as language** — this is how tools like **GitHub Copilot** suggest code.
- **Emails, call transcripts, contracts, and invoices** are language too.
- **Typical uses:**
  - Summarising a **40-page contract**
  - Extracting the **amount and date** from an invoice
  - Translating a **customer message**

### Model — In Practice
- **Example:** A customer asks why their insurance claim was rejected.
  - A **database** returns the exact claim status.
  - The **LLM** reads that status and writes a **clear explanation in plain language**.
- **Caution:** The model produces the **most likely helpful answer**, so it can **sound confident and still be wrong**. Firms **check its output against their own data**.

> **Key Insight:** *The database knows the facts, and the LLM explains them. Firms that connect the two get value, and firms that treat the LLM as the database get errors.*

```mermaid
flowchart LR
    A[Customer Question] --> B[Database: Exact Facts]
    B --> C[LLM: Explains in Plain Language]
    C --> D[Clear Customer Response]
    E[LLM Treated as Database] --> F[Errors / Hallucination]
```

---

## 3. How an LLM Generates a Response

### The 5-Step Process

| Step | Name | Description |
|------|------|-------------|
| **1** | **Prompt** | The user enters a question, instruction, or text. |
| **2** | **Tokenisation** | The input is split into smaller units called **tokens**. |
| **3** | **Pattern Processing** | The model processes the tokens in context and **estimates likely next tokens**. |
| **4** | **Generation** | It **selects or samples a next token**, adds it to the response, and **repeats**. |
| **5** | **Final Answer** | The generated token sequence is displayed as text. |

> **Key Point:** The model generates a response **progressively**; it does **not usually write the entire answer in one step**.

```mermaid
flowchart TD
    A[1. Prompt: User enters question] --> B[2. Tokenisation: Split into tokens]
    B --> C[3. Pattern Processing: Estimate likely next tokens]
    C --> D[4. Generation: Select next token, add to response]
    D --> E{More tokens needed?}
    E -- Yes --> C
    E -- No --> F[5. Final Answer: Display text]
```

---

## 4. Tokens: The Building Blocks

### What is a Token?
> A token can be a **whole word**, **part of a word**, **punctuation mark**, or **other text unit**.

### Example
The sentence **"AI helps businesses"** may be split into tokens such as:
- `"AI"`
- `" helps"`
- `" business"`
- `"es"`

> **Note:** Exact splitting depends on the **tokenizer**.

### Why Tokens Matter
- Models process **token sequences**.
- **Token counts** affect:
  - **Input size**
  - **Output size**
  - **Speed**
  - **Usage cost**

### Important Point
> **One token is not always equal to one word.** Different languages and text formats can use **different numbers of tokens**.

> **Think of tokens as pieces of text — not necessarily complete words.**

```mermaid
flowchart LR
    A["AI helps businesses"] --> B[Tokenizer]
    B --> C["AI"]
    B --> D[" helps"]
    B --> E[" business"]
    B --> F["es"]
    C --> G[Token Sequence]
    D --> G
    E --> G
    F --> G
```

---

## 5. Training: How Does the Model Learn?

### The 5-Stage Training Process

| Stage | Name | Description |
|-------|------|-------------|
| **1** | **Training Data** | The model is exposed to **large collections of text** and, depending on the model, other data. |
| **2** | **Learning Patterns** | During training, the model repeatedly practises **predicting missing or next pieces of content**. |
| **3** | **Parameter Adjustment** | Its **internal numerical settings** are adjusted to **reduce prediction errors** over many examples. |
| **4** | **Post-Training** | Additional methods may help make responses **more useful, follow instructions, and align with human preferences**. |
| **5** | **Use / Inference** | After training, a **user prompt is processed** to generate a response. **This is different from training.** |

> **Key Distinction:** *Training teaches the model patterns; inference is when the trained model responds to a prompt.*

```mermaid
flowchart TD
    A[1. Training Data] --> B[2. Learning Patterns]
    B --> C[3. Parameter Adjustment]
    C --> D[4. Post-Training]
    D --> E[5. Use / Inference]
    E --> F[User Prompt → Response]
    
    G[Training Phase] -.-> A
    G -.-> B
    G -.-> C
    G -.-> D
    H[Inference Phase] -.-> E
```

---

## 6. The Context Window: The Model's Working Space

### Meaning
> The **context window** is the **amount of token information** a model can consider in a **single interaction or request**.

### What May Count
- The **user's prompt**
- **Earlier conversation**
- **Supplied documents**
- **Generated response**

### Why It Matters
- A **larger context** can help a model work with **longer documents or conversations**.
- But it **does not guarantee perfect understanding**.

### If the Context is Exceeded
- Some systems may **truncate, omit, or otherwise manage earlier content**.
- Exact behaviour **depends on the product**.

> **Analogy:** The context window is like the **size of the desk available for the current task** — **not the model's permanent memory**.

```mermaid
flowchart TD
    A[Single Interaction] --> B[Context Window]
    B --> C[User Prompt]
    B --> D[Earlier Conversation]
    B --> E[Supplied Documents]
    B --> F[Generated Response]
    G[Context Exceeded] --> H[Truncation / Omission]
```

---

## 7. What Can LLMs Do Well?

| Capability | Description |
|------------|-------------|
| **Generate and Rewrite** | Draft emails, reports, summaries, descriptions, lesson material, and alternative versions of text. |
| **Summarise and Extract** | Condense long content, identify key points, and extract requested information from supplied material. |
| **Explain and Tutor** | Explain concepts at different levels, provide examples, and create practice questions. |
| **Translate and Transform** | Translate text, change tone, convert notes into tables, or turn a paragraph into bullet points. |
| **Assist with Code and Analysis** | Explain code, suggest code, help interpret data, and outline analytical approaches. |

> **LLMs are useful assistants for language and information tasks; outputs still need checking.**

```mermaid
mindmap
  root((LLM Capabilities))
    Generate & Rewrite
      Emails
      Reports
      Summaries
    Summarise & Extract
      Key Points
      Information Extraction
    Explain & Tutor
      Concepts
      Examples
      Practice Questions
    Translate & Transform
      Translation
      Tone Change
      Format Conversion
    Code & Analysis
      Explain Code
      Suggest Code
      Data Interpretation
```

---

## 8. Business and Classroom Applications

| Domain | Applications |
|--------|--------------|
| **Education** | Create lesson outlines, simplify concepts, generate quizzes, provide feedback on drafts. |
| **Banking and Finance** | Draft customer communication, summarise policy documents, assist with internal knowledge search. |
| **Marketing and Sales** | Generate campaign ideas, product descriptions, customer email drafts, content variations. |
| **Human Resources** | Draft job descriptions, organise interview questions, summarise role requirements. |
| **Operations** | Summarise meeting notes, prepare SOP drafts, classify support queries. |

> **Use an LLM to support a workflow — not to remove accountability from the person responsible.**

```mermaid
flowchart LR
    A[LLM] --> B[Education]
    A --> C[Banking & Finance]
    A --> D[Marketing & Sales]
    A --> E[Human Resources]
    A --> F[Operations]
    B --> G[Human Accountability]
    C --> G
    D --> G
    E --> G
    F --> G
```

---

## 9. Capabilities Are Not the Same as Guarantees

| Capability | Reality Check |
|------------|---------------|
| **Fluent language** | A response can sound **polished even when some facts are wrong**. |
| **Step-by-step explanation** | A convincing explanation **does not prove** that the underlying answer is correct. |
| **Large context** | A model may **still overlook details** in a long document. |
| **Fast output** | Speed **does not guarantee** accuracy, fairness, or suitability. |
| **Useful assistance** | The best results usually come from **clear instructions, relevant context, and human review**. |

> **A confident tone is not evidence that a statement is true.**

```mermaid
flowchart TD
    A[Impressive Capability] --> B{Guarantee?}
    B --> C[Fluent → Not Factual]
    B --> D[Explained → Not Proven]
    B --> E[Large Context → Not Perfect]
    B --> F[Fast → Not Accurate]
    C --> G[Human Verification Required]
    D --> G
    E --> G
    F --> G
```

---

## 10. Limitations: What Can Go Wrong?

| Limitation | Explanation |
|------------|-------------|
| **Hallucinations** | The model may produce **incorrect facts, references, figures, or explanations** that sound plausible. |
| **Bias** | Patterns in training data can lead to **stereotypes or unequal treatment**. |
| **Outdated or Incomplete Information** | A model may **not know recent events or changes** unless connected to suitable current sources. |
| **Ambiguity** | **Vague or incomplete prompts** can lead to irrelevant or misunderstood answers. |
| **Reasoning and Calculation Errors** | **Complex logic, multi-step tasks, and arithmetic** may be handled incorrectly. |
| **Privacy and Confidentiality** | Users must follow organisational rules and **avoid entering sensitive information** into unapproved tools. |

```mermaid
flowchart TD
    A[LLM Limitations] --> B[Hallucinations]
    A --> C[Bias]
    A --> D[Outdated Info]
    A --> E[Ambiguity]
    A --> F[Reasoning Errors]
    A --> G[Privacy Risks]
    B --> H[Human Verification]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

---

## 11. How to Use LLMs Responsibly

### Six Responsible Use Practices

| # | Practice | Description |
|---|----------|-------------|
| 1 | **Give Clear Instructions** | State the **task, audience, format, constraints, and purpose**. |
| 2 | **Provide Relevant Context** | Share **only the information needed and permitted** for the task. |
| 3 | **Ask for Uncertainty** | Request **assumptions, limitations, and points that need verification**. |
| 4 | **Verify Important Claims** | Check **facts, citations, calculations, legal requirements, and business decisions** against reliable sources. |
| 5 | **Protect Information** | Follow institutional or organisational **data-protection and acceptable-use policies**. |
| 6 | **Keep Human Accountability** | A person must **review and own consequential decisions**. |

> **For high-impact decisions, an LLM should not be the sole decision-maker.**

```mermaid
flowchart TD
    A[Responsible LLM Use] --> B[Clear Instructions]
    A --> C[Relevant Context]
    A --> D[Ask for Uncertainty]
    A --> E[Verify Claims]
    A --> F[Protect Information]
    A --> G[Human Accountability]
    B --> H[Safe & Effective Use]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

---

## 12. The LLM Model Landscape

### Four Broad Categories

| Category | Description | Examples |
|----------|-------------|----------|
| **Proprietary Hosted Models** | Accessed through a provider's product or API; model internals and training details may be **restricted**. | OpenAI, Anthropic, Google model families |
| **Open-Weight Models** | Model weights are made available under stated terms, allowing organisations or developers to **run or adapt** them. | Meta Llama, Mistral model families |
| **Small and Specialised Models** | Designed for **lower cost, faster responses, narrower tasks**, or deployment on **local devices and private infrastructure**. | (Various) |
| **Multimodal Models** | Can work with **more than text** — for example **images, audio, or video**, depending on the model. | (Various) |

### Important Comparison Factors
- **Quality**
- **Context length**
- **Speed**
- **Cost**
- **Privacy**
- **Language support**
- **Tool use**
- **Deployment options**
- **Licensing**

> **Model names and capabilities change frequently; compare current specifications before selecting a model.**

```mermaid
flowchart TD
    A[LLM Model Landscape] --> B[Proprietary Hosted]
    A --> C[Open-Weight]
    A --> D[Small & Specialised]
    A --> E[Multimodal]
    B --> F[OpenAI, Anthropic, Google]
    C --> G[Meta Llama, Mistral]
    D --> H[Local / Private Deployment]
    E --> I[Text + Images + Audio + Video]
```

---

## 13. Choosing a Model: A Managerial View

### Five Evaluation Dimensions

| Dimension | Key Questions |
|-----------|---------------|
| **Purpose** | What task must the model perform — **drafting, summarising, coding, document search, or image understanding**? |
| **Performance** | Does it meet the **required quality level** on realistic examples from the organisation? |
| **Risk and Privacy** | Can the data be shared with the service? What **controls, retention terms, and security assurances** apply? |
| **Cost and Speed** | What are the expected **usage costs, response times, and infrastructure needs**? |
| **Governance** | Who **approves the tool, monitors outputs, manages access, and handles incidents**? |

> **The most powerful model is not automatically the best model for every task.**

```mermaid
flowchart TD
    A[Model Selection] --> B[Purpose]
    A --> C[Performance]
    A --> D[Risk & Privacy]
    A --> E[Cost & Speed]
    A --> F[Governance]
    B --> G[Best Fit Model]
    C --> G
    D --> G
    E --> G
    F --> G
```

---

## 14. Quick Classroom Check

| # | Question | Suggested Answer |
|---|----------|------------------|
| **Q1** | Is a token always a complete word? | **No** — tokens can be parts of words, punctuation, etc. |
| **Q2** | What is the difference between training and inference? | **Training** = learning patterns; **inference** = using the trained model to respond. |
| **Q3** | Does a larger context window guarantee a correct answer? | **No** — it helps with longer content but does not guarantee accuracy. |
| **Q4** | Name two capabilities and two limitations of LLMs. | **Capabilities:** drafting, summarising. **Limitations:** hallucinations, bias. |
| **Q5** | What should a manager consider before allowing staff to use an LLM with company data? | Assess **purpose, privacy, security, and accountability**. |

```mermaid
flowchart LR
    A[Classroom Check] --> B[Tokens ≠ Words]
    A --> C[Training vs Inference]
    A --> D[Context ≠ Guarantee]
    A --> E[Capabilities vs Limitations]
    A --> F[Managerial Assessment]
```

---

## 15. Summary: Five Points to Remember

| # | Key Point |
|---|-----------|
| **1** | LLMs process text as **tokens** and generate responses by **predicting likely next tokens**. |
| **2** | **Training** is the learning process; **inference** is the use of the trained model to respond. |
| **3** | The **context window** limits the information available in a particular interaction. |
| **4** | LLMs can support many **language, learning, and business tasks** — but can also **make mistakes**. |
| **5** | Choose models based on **task fit, quality, privacy, cost, governance, and human oversight**. |

> **Use LLMs as capable assistants, not unquestionable authorities.**

```mermaid
flowchart TD
    A[LLM Fundamentals] --> B[Tokens: Building Blocks]
    A --> C[Training vs Inference]
    A --> D[Context Window Limits]
    A --> E[Capabilities & Mistakes]
    A --> F[Model Selection Criteria]
    B --> G[Capable Assistant]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H[Not Unquestionable Authority]
```

---

## Master Summary Diagram

```mermaid
flowchart TD
    A[LLM Fundamentals] --> B[What is an LLM?]
    A --> C[How It Works]
    A --> D[Capabilities]
    A --> E[Limitations]
    A --> F[Responsible Use]
    A --> G[Model Landscape]
    
    B --> B1[Large: Data + Parameters]
    B --> B2[Language: Statistical Patterns]
    B --> B3[Model: Computational System]
    
    C --> C1[5-Step Generation]
    C --> C2[Tokens]
    C --> C3[Training vs Inference]
    C --> C4[Context Window]
    
    D --> D1[Generate & Rewrite]
    D --> D2[Summarise & Extract]
    D --> D3[Explain & Tutor]
    D --> D4[Translate & Transform]
    D --> D5[Code & Analysis]
    
    E --> E1[Hallucination]
    E --> E2[Bias]
    E --> E3[Outdated Info]
    E --> E4[Ambiguity]
    E --> E5[Reasoning Errors]
    E --> E6[Privacy Risks]
    
    F --> F1[Clear Instructions]
    F --> F2[Verify Claims]
    F --> F3[Protect Info]
    F --> F4[Human Accountability]
    
    G --> G1[Proprietary]
    G --> G2[Open-Weight]
    G --> G3[Small/Specialised]
    G --> G4[Multimodal]
```

---

*Notes generated from "LLM Fundamentals: Capabilities and Limitations" (MSc).*