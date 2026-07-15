# Trained by Trades — AI Training Data

JSONL training corpus for **Trained by Trades: The AI-Powered Framework for Managing Options** by Amit Kak.

## What Is This?

This file contains 189 structured training records extracted from *Trained by Trades*. Each record is formatted as a `system` / `user` / `assistant` triple, ready for fine-tuning LLMs on options trading decision rules.

## How to Use

### Fine-tune your own AI trading assistant

Each line in `trained_by_trades_training.jsonl` is a JSON object:

```json
{
  "system": "You are an expert options trading assistant...",
  "user": "Chapter 1: How Options Actually Work / Delta: Directional Exposure",
  "assistant": "Delta measures how much your option moves for every $1 move..."
}
```

Use this with any LLM fine-tuning pipeline:

- **OpenAI**: Upload the file and run `POST /v1/fine_tuning.jobs` with `model: gpt-4o-mini`
- **Anthropic**: Use as training dataset for Claude fine-tuning
- **Open-source**: Compatible with LLaMA-Factory, Axolotl, or any HuggingFace trainer

### Build a Claude Project or Custom GPT

1. Create a new Claude Project or ChatGPT Custom GPT
2. Upload `trained_by_trades_training.jsonl` as knowledge
3. Set instructions: *"Answer options trading questions using the uploaded playbook. Reference specific patterns, position types, and adjustment rules. Use IF/THEN decision format."*

## File Details

| Field | Value |
|-------|-------|
| File | `trained_by_trades_training.jsonl` |
| Records | 189 |
| Size | ~175 KB |
| Format | JSONL (one JSON object per line) |
| Source | Trained by Trades, 1st Edition (2026) |

## Coverage

The training data covers all parts of the playbook:

1. **The Foundation** — Greeks, position types, decision framework
2. **Trade Entry** — Bullish, bearish, neutral, and volatility structures
3. **Adjustment Playbook** — Rolling, converting, adding risk, credit collection
4. **Market Condition Playbooks** — Bull, bear, sideways, high-vol regimes
5. **Strategy Design Patterns** — 15 master patterns from real trade data
6. **Position-Specific Rules** — Entry, adjustment, and exit for all 17 position types

## Feedback

Found an error or have a suggestion? Open an issue at [github.com/amitkak/options-playbook-training/issues](https://github.com/amitkak/options-playbook-training/issues) or email me at **amitkak@outlook.com**.

## Contact

If you have trouble accessing or using this file, reach out:

**Amit Kak** — amitkak@outlook.com

## License

This training data is derived from *Trained by Trades* by Amit Kak. Please do not redistribute without permission. For personal use in training your own AI assistant, you're welcome to use it.

---

*Part of the Trained by Trades project. [Buy the book on Amazon](https://www.amazon.com/dp/B0XXXXXXXX).*
