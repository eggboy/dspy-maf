# Hands-on Workshop: Production-Grade AI Agents with DSPy and Microsoft Agent Framework

Build, optimize, and deploy production-ready AI agents by combining **DSPy** for systematic LM optimization with **Microsoft Agent Framework** for robust agent orchestration.

## What You Will Learn

Each section builds on the previous one — concepts from earlier sections are directly applied in later ones to build real AI agents.

| Section | Topic | Key Takeaway |
|---------|-------|--------------|
| 1 | Environment Setup & Configuration | Configure Azure OpenAI credentials shared by both frameworks |
| 2 | DSPy Fundamentals — Signatures, Modules, and Chain-of-Thought | Replace hand-crafted prompts with composable, declarative programs |
| 3 | DSPy Optimization — Metrics, Evaluators, and Optimizers | Automatically improve LM outputs using metrics and training data |
| 4 | Microsoft Agent Framework — Agents, Tools, and Chat Clients | Build agents that interact with external systems via tool calling |
| 5 | Integrating DSPy with Microsoft Agent Framework | Combine DSPy's optimization with Agent Framework's orchestration |
| 6 | Multi-Agent Orchestration with DSPy-Optimized Components | Build complex workflows using specialized, collaborating agents |

The notebook includes **🔑 Key Concept**, **👀 What to Watch**, **💡 Why This Matters**, and **🔗 Connection** callouts to help you understand *why* each concept matters and how it applies to real AI agent development.

## Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager
- An Azure OpenAI resource with a deployed model (e.g., `gpt-4o`)

## Getting Started

1. **Install uv** (if not already installed):

   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. **Clone this repository**:

   ```bash
   git clone https://github.com/eggboy/maf-dspy.git
   cd maf-dspy
   ```

3. **Install dependencies**:

   ```bash
   uv sync
   ```

4. **Configure environment variables**:

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and fill in your Azure OpenAI credentials:

   ```
   AZURE_OPENAI_API_KEY=your-api-key
   AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
   AZURE_OPENAI_CHAT_DEPLOYMENT_NAME=gpt-4o
   AZURE_OPENAI_API_VERSION=2024-12-01-preview
   ```

5. **Launch the workshop notebook**:

   ```bash
   uv run jupyter notebook notebooks/workshop.ipynb
   ```

## Tech Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| [DSPy](https://dspy.ai/) | ≥3.1.0 | Programming and optimizing language models |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | ≥1.0.0rc4 | Production-grade AI agent SDK |
| [Python](https://python.org) | 3.12+ | Runtime |
| [uv](https://docs.astral.sh/uv/) | Latest | Package management |
| [Jupyter](https://jupyter.org/) | Latest | Interactive notebook environment |

## Project Structure

```
maf-dspy/
├── notebooks/
│   └── workshop.ipynb       # Main workshop notebook
├── .env.example             # Environment variable template
├── .gitignore
├── pyproject.toml           # Project configuration and dependencies
└── README.md
```

## License

This project is for educational purposes.
