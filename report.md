# Report: Zero-Shot vs One-Shot (Llama 3.2 Offline)

## Introduction

This project evaluates whether a local LLM (`llama3.2:3b` via Ollama) can support e-commerce customer support tasks offline, and compares **Zero-Shot** vs **One-Shot** prompting quality.

## Methodology

- Source style: Ubuntu Dialogue Corpus-inspired support queries
- Adapted set: 20 e-commerce customer queries
- Prompting methods:
  - Zero-Shot (`prompts/zero_shot_template.txt`)
  - One-Shot (`prompts/one_shot_template.txt`)
- Evaluation log: `eval/results.md`
- Manual scoring (1-5):
  - Relevance
  - Coherence
  - Helpfulness

## Quantitative Summary

Fill these after scoring:

| Criterion | Zero-Shot Avg | One-Shot Avg |
|---|---:|---:|
| Relevance |  |  |
| Coherence |  |  |
| Helpfulness |  |  |
| Overall |  |  |

## Qualitative Analysis

Add short observations from your results:

1. Where One-Shot improved consistency/tone.
2. Where both methods failed (for unknown policy or live data).
3. Cases where Zero-Shot was sufficient.

Include 2-3 specific query examples from `eval/results.md`.

## Conclusion

Local LLM support is feasible for first-level support drafts and safe offline deployment, but it still needs clear policy grounding and escalation behavior for account/order-specific issues.

## Limitations

- No real-time order/account database access
- Potential hallucination risk
- Slower responses on CPU-only setups
- Single-turn evaluation focus
