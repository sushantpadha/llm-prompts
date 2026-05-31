# llm-prompts

An incursion into tweaking LLMs to work better. System prompts, test harnesses, and per-model specializations.

```
prompts/    # one file per model — prompt + rationale combined
tests/      # one test harness per model
CHANGELOG.md
```

## Roadmap

- [ ] Run GPT-5 test harness, patch failures into next version
- [ ] Port to Claude (different failure modes — over-hedges vs GPT's over-explains)
- [ ] Templates: coding assistant, research/summarization, thinking partner, writing editor
- [ ] Gemini specialization once tested
- [ ] Automated eval script via API
- [ ] Few-shot examples as complement to instruction-based prompting

## Notes

Prompts don't transfer between models — always re-test from scratch. GPT-5 has a hidden system prompt; instructions mirroring its own framing (e.g. `# Desired verbosity: 3/10`) are more robust than plain English equivalents.