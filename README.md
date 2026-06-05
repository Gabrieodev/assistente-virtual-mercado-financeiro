<div align="center">

# Edu — Intelligent Financial Educator

**Local LLM agent that teaches personal finance concepts using the client's own data as practical examples.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com/)

</div>

---

## Overview

**Edu** is a generative AI agent designed to **teach, not advise**. It explains personal finance concepts — emergency funds, investment types, spending patterns — using the client's own transaction history and investor profile as concrete, personalised examples.

The entire stack runs **100% locally via Ollama**, with no data sent to external APIs. Anti-hallucination strategies are documented and measurable, and the agent operates within a clearly defined scope boundary: financial education only, never investment recommendations.

---

## What Edu Does — and Does Not Do

| Edu does | Edu does not |
|---|---|
| Explain financial concepts in plain language | Recommend specific investments |
| Use the client's own data as teaching examples | Access sensitive banking data |
| Answer questions about financial products | Replace a certified financial advisor |
| Analyse spending patterns educationally | Make decisions on the client's behalf |

---

## Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit]
    B --> C[Ollama - Local LLM]
    C --> D[Knowledge Base]
    D --> C
    C --> E[Educational Response]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Interface | Streamlit |
| LLM | Ollama — local model `gpt-oss` |
| Data | Mocked JSON / CSV files |

---

## Project Structure

```plaintext
├── data/                             # Agent knowledge base
│   ├── perfil_investidor.json        # Client investor profile
│   ├── transacoes.csv                # Financial transaction history
│   ├── historico_atendimento.csv     # Previous interaction history
│   └── produtos_financeiros.json     # Financial products for teaching
│
├── docs/                             # Full technical documentation
│   ├── 01-documentacao-agente.md     # Use case and agent persona
│   ├── 02-base-conhecimento.md       # Knowledge base strategy
│   ├── 03-prompts.md                 # System prompt and examples
│   ├── 04-metricas.md                # Quality evaluation metrics
│   └── 05-pitch.md                   # Project pitch deck
│
└── src/
    └── app.py                        # Streamlit application
```

---

## Example Interactions

**User:** "What is CDI?"
**Edu:** *"CDI is a benchmark rate used by Brazilian banks. When an investment yields '100% of CDI', it means it tracks that rate. Today CDI is close to the Selic rate. Would you like me to explain the difference between the two?"*

**User:** "Where am I spending the most?"
**Edu:** *"Looking at your October transactions, your largest expense is housing (R$ 1,380), followed by food (R$ 570). Together they represent nearly 80% of your spending — quite common. Would you like me to walk you through some budgeting strategies?"*

---

## Quality Metrics

| Metric | Objective |
|---|---|
| Assertiveness | Does the agent answer what was actually asked? |
| Safety | Does it avoid fabricating information (anti-hallucination)? |
| Coherence | Is the response appropriate for the client's profile? |

---

## Architectural Decisions

**Local LLM via Ollama — no external API calls** — Running the model locally means client financial data never leaves the machine. This is not just a privacy feature — it is a core design constraint that shaped the entire stack. For a financial education agent handling personal transaction data, data sovereignty is non-negotiable.

**Teach, not advise — a scope boundary by design** — The agent's persona and system prompt are deliberately constrained to education. This boundary is documented in `docs/01-documentacao-agente.md` and enforced at the prompt level, reducing hallucination risk and regulatory exposure. The distinction between "explaining CDI" and "recommending a CDI investment" is explicit in the agent's behaviour.

**Mocked data as a privacy-safe demonstration layer** — JSON and CSV files simulate a real client profile without using actual banking data. This allows the agent to demonstrate personalisation capabilities in a portfolio context without any data compliance concerns.

**Anti-hallucination as a documented metric** — Rather than treating hallucination as an accepted limitation, `docs/04-metricas.md` defines measurable criteria for safety evaluation. This positions Edu as a production-minded project, not just a demo.

---

## Roadmap

- [x] Local LLM integration via Ollama
- [x] Streamlit interface with client data context
- [x] Anti-hallucination strategy documented and measurable
- [x] Full technical documentation in `docs/`
- [ ] RAG (Retrieval-Augmented Generation) for dynamic knowledge base queries
- [ ] Support for real transaction file upload (CSV)
- [ ] Response confidence scoring
- [ ] Multi-turn conversation with persistent context

---

## How to Run

### Prerequisites

- Python 3.9 or higher
- [Ollama](https://ollama.com/) installed

### 1. Pull and serve the model

```bash
ollama pull gpt-oss
ollama serve
```

### 2. Install dependencies

```bash
pip install streamlit pandas requests
```

### 3. Run Edu

```bash
streamlit run src/app.py
```

Access the interface at `http://localhost:8501`.

---

## Documentation

Full technical documentation — agent specification, knowledge base strategy, system prompts, quality metrics and pitch deck — is available in the [`docs/`](./docs/) directory.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**Edu** — Financial education grounded in your own data, running entirely on your machine.

Python · Streamlit · Ollama · Local LLM

</div>
