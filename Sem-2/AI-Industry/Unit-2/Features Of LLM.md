# Features of LLM — Detailed Notes

## Overview

Large Language Models (LLMs) are AI systems capable of understanding and producing human language. The presentation outlines **eight core features** of LLMs, each illustrated with a practical banking-domain example. These features form the foundation for building AI-powered applications such as customer support assistants, document processing pipelines, and complaint management systems.

```mermaid
mindmap
  root((Features of LLM))
    Understanding
      Natural Language Understanding
      Question Answering
      Sentiment Analysis
    Generation
      Text Generation
      Text Summarisation
      Translation
    Processing
      Classification
      Information Extraction
```

---

## 1. Natural Language Understanding (NLU)

**Definition:** LLMs can understand questions and instructions written in everyday human language — no special syntax or keywords required.

**Key points:**
- Interprets intent behind casual, conversational phrasing
- Handles ambiguity and context naturally
- Enables non-technical users to interact with systems

**Example:**
> A customer writes: *"I am unable to transfer money using my mobile banking app."*
> The LLM understands that the customer is reporting a **mobile banking problem**.

```mermaid
flowchart LR
    A[Customer Message] --> B[LLM]
    B --> C{Intent Recognition}
    C --> D[Mobile Banking Issue]
```

---

## 2. Text Generation

**Definition:** LLMs can generate new, meaningful text based on instructions provided by the user.

**Key points:**
- Produces coherent, contextually appropriate responses
- Can be guided by prompts (tone, format, length)
- Useful for drafting replies, reports, and notifications

**Example:**
> Generate a professional response to a customer complaining about a failed transaction.

```mermaid
flowchart LR
    A[Instruction / Prompt] --> B[LLM]
    B --> C[Generated Text Output]
```

---

## 3. Text Summarisation

**Definition:** LLMs can convert lengthy documents or paragraphs into shorter summaries while retaining important information.

**Key points:**
- Condenses large volumes of text
- Preserves key facts and meaning
- Useful for digesting reports, complaints, and documents

**Example:**
> Summarise 100 banking customer complaints into five key issues.

```mermaid
flowchart LR
    A[100 Complaints] --> B[LLM Summariser]
    B --> C[5 Key Issues]
```

---

## 4. Question Answering

**Definition:** LLMs can answer questions based on their learned knowledge and the information provided in the conversation.

**Key points:**
- Draws on pre-trained knowledge
- Also uses conversation context (provided information)
- Supports both general and domain-specific Q&A

**Example:**
> What are the common reasons for loan rejection?

```mermaid
flowchart LR
    A[User Question] --> B[LLM]
    B --> C[Context + Learned Knowledge]
    C --> D[Answer]
```

---

## 5. Translation

**Definition:** LLMs can translate text from one language into another.

**Key points:**
- Supports multilingual communication
- Preserves meaning across languages
- Useful for localized notifications and customer communications

**Example:**
> Translate a banking notification from English into Hindi or Marathi.

```mermaid
flowchart LR
    A[English Text] --> B[LLM Translator]
    B --> C[Hindi / Marathi Text]
```

---

## 6. Classification

**Definition:** LLMs can categorise text into predefined groups based on its meaning.

**Key points:**
- Assigns text to known categories
- Enables routing, triaging, and automation
- Works on unstructured input

**Example:**
> Classify customer complaints into **Loan, Credit Card, UPI, ATM, and Mobile Banking**.

```mermaid
flowchart TD
    A[Customer Complaint] --> B[LLM Classifier]
    B --> C[Loan]
    B --> D[Credit Card]
    B --> E[UPI]
    B --> F[ATM]
    B --> G[Mobile Banking]
```

---

## 7. Information Extraction

**Definition:** LLMs can identify and extract specific information from unstructured text.

**Key points:**
- Pulls structured fields out of free-form text
- Useful for forms, records, and databases
- Enables automation of data entry

**Example:**
> Extract **Complaint ID, Customer Name, Complaint Category, and Status** from a customer complaint.

```mermaid
flowchart LR
    A[Unstructured Complaint Text] --> B[LLM Extractor]
    B --> C[Complaint ID]
    B --> D[Customer Name]
    B --> E[Complaint Category]
    B --> F[Status]
```

---

## 8. Sentiment Analysis

**Definition:** LLMs can identify the emotional tone expressed in text.

**Key points:**
- Detects positive, negative, or neutral tone
- Helps prioritise urgent or dissatisfied customers
- Supports feedback analytics

**Example:**
> Identify whether a customer complaint expresses **positive, negative, or neutral** sentiment.

```mermaid
flowchart LR
    A[Customer Complaint] --> B[LLM Sentiment Analyser]
    B --> C[Positive]
    B --> D[Negative]
    B --> E[Neutral]
```

---

## Summary Table

| # | Feature | Purpose | Banking Example |
|---|---------|---------|-----------------|
| 1 | Natural Language Understanding | Interpret human language & intent | Detect mobile banking problem |
| 2 | Text Generation | Create new meaningful text | Draft professional reply |
| 3 | Text Summarisation | Condense long text | Summarise 100 complaints → 5 issues |
| 4 | Question Answering | Answer questions from knowledge/context | Common loan rejection reasons |
| 5 | Translation | Convert between languages | English → Hindi/Marathi notification |
| 6 | Classification | Categorise text into groups | Route complaints by category |
| 7 | Information Extraction | Pull specific fields from text | Extract ID, name, category, status |
| 8 | Sentiment Analysis | Detect emotional tone | Positive / Negative / Neutral |

---

## Key Takeaways

- LLMs combine **understanding, generation, and analysis** capabilities in a single model.
- These eight features map directly to real-world **banking customer service workflows**.
- Features can be **chained together** — e.g., classify → extract → summarise → generate reply.
- Together they enable automation of complaint handling, reporting, multilingual support, and analytics.

```mermaid
flowchart LR
    A[Raw Customer Complaint] --> B[Classify]
    B --> C[Extract Info]
    C --> D[Analyse Sentiment]
    D --> E[Summarise]
    E --> F[Generate Response]
```

---

*Notes generated from the presentation "Features Of LLM".*