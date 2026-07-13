# Options Trading Playbook — AI Training Data

JSONL training corpus for the **Options Trading Playbook** by Amit Kak.

## What Is This?

This file contains 174 structured training records extracted from the *Options Trading Playbook: How to Train AI to Help Manage Your Trades*. Each record is formatted as a `system` / `user` / `assistant` triple, ready for fine-tuning LLMs on options trading decision rules.

## How to Use

### Fine-tune your own AI trading assistant

Each line in `playbook_training.jsonl` is a JSON object:

```json
{
  "system": "You are an expert options trading assistant...",
  "user": "Chapter 1: How Options Actually Work / Delta: Directional Exposure",
  "assistant": "Delta measures how much your option moves for every $1 move..."
}
```

Use this with any LLM fine-tuning pipeline:

- **OpenAI**: `openai api fine_tuning.create --training_file playbook_training.jsonl --model gpt-4o-mini`
- **Anthropic**: Use the JSONL as a training dataset for Claude fine-tuning
- **Open-source**: Compatible with LLaMA-Factory, Axolotl, or any HuggingFace trainer

### Build a RAG assistant

Load the JSONL as a vector knowledge base. Each record maps to a specific playbook chapter and section, making it ideal for retrieval-augmented generation.

## File Details

| Field | Value |
|-------|-------|
| File | `playbook_training.jsonl` |
| Records | 174 |
| Size | ~157 KB |
| Format | JSONL (one JSON object per line) |
| Source | Options Trading Playbook, 1st Edition (2026) |

## Coverage

The training data covers all 6 parts of the playbook:

1. **The Foundation** — Greeks, position basics, portfolio architecture
2. **The Options Calculus Notation** — Structure codes, equations, state machines
3. **Core Structures** — LC, LCV, CFLY, CBWB, PFLY, PBWB, Iron Condors, Ratio Spreads
4. **The Adjustment Engine** — All morph rules, time-driven and directional adjustments
5. **Meta-Patterns** — 15 master patterns from real trade data across market regimes
6. **Risk Framework** — Portfolio architecture, risk management rules

## Feedback

Found an error or have a suggestion? Open an issue at [github.com/amitkak/options-playbook-training/issues](https://github.com/amitkak/options-playbook-training/issues) or email me at **amitkak@outlook.com**.

## Contact

If you have trouble accessing or using this file, reach out:

**Amit Kak** — amitkak@outlook.com

## License

This training data is derived from the *Options Trading Playbook* by Amit Kak. Please do not redistribute without permission. For personal use in training your own AI assistant, you're welcome to use it.

---

*Part of the Options Trading Playbook project. [Buy the book on Amazon](https://www.amazon.com/dp/B0XXXXXXXX).*
