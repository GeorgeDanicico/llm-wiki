# Language models

Review questions for the [Language models](../../wiki/language-models/index.md) topic.

## LLM-TOK-001 — Why can equal-length texts have different token counts?

Source: [Text tokens and tokenization](../../wiki/language-models/text-tokens-and-tokenization.md)

Expected points:

- A token may be a word, word fragment, punctuation, or a piece including a space.
- Token count is not the same as word count or character count.
- The tokenizer's vocabulary and model affect how text is split.
- Use the specific model's tokenizer for accurate counts.

## LLM-TOK-002 — Why does token count matter when planning a prompt and response?

Source: [Text tokens and tokenization](../../wiki/language-models/text-tokens-and-tokenization.md)

Expected points:

- Prompt and response tokens relate to context limits.
- They can affect API costs and processing time.
- The exact cost and timing depend on the model or service.

## LLM-LRM-001 — What is a large reasoning model, and at which training stage does its reasoning focus mainly come from?

Source: [Large reasoning models](../../wiki/language-models/large-reasoning-models.md#how-an-lrm-is-trained)

Expected points:

- It is an LLM trained to generate intermediate reasoning before answering.
- The focus comes mainly from post-training, not pretraining.
- Post-training can combine supervised chain-of-thought examples, reinforcement learning, and distillation.
- Base LLMs can already reason somewhat; post-training makes it more reliable and sustained.

## LLM-LRM-002 — How do RLHF, verifiable rewards, outcome reward models, and process reward models differ?

Source: [Large reasoning models](../../wiki/language-models/large-reasoning-models.md#where-the-rl-reward-comes-from)

Expected points:

- All are reward sources for reinforcement learning, which is the training method.
- RLHF rewards responses people prefer, usually through a reward model trained on human rankings.
- Verifiable rewards check objective correctness, such as a math result or unit tests.
- An outcome reward model scores the final answer; a process reward model scores each intermediate step.

## LLM-LRM-003 — How does distillation transfer reasoning ability between models, and why use it?

Source: [Large reasoning models](../../wiki/language-models/large-reasoning-models.md#distillation)

Expected points:

- A stronger teacher model generates outputs, often including reasoning traces.
- A usually smaller student model is trained on those outputs.
- The student gains much of the ability at a lower running cost.

## LLM-LRM-004 — Why do reasoning models take longer and cost more, and does that guarantee better accuracy?

Source: [Large reasoning models](../../wiki/language-models/large-reasoning-models.md#the-trade-off)

Expected points:

- They generate extra reasoning tokens before the answer.
- Those tokens come from planning, decomposition, trying alternatives, and backtracking as well as verification.
- Accuracy tends to improve on hard multi-step problems but is not guaranteed.
- Gains flatten out, and a model can overthink simple questions.

## LLM-LRM-005 — When would you raise or lower a model's reasoning level, and when would raising it not help?

Source: [Large reasoning models](../../wiki/language-models/large-reasoning-models.md#choosing-a-reasoning-level)

Expected points:

- Raise it for math, difficult debugging, planning, or multi-constraint decisions.
- Lower it for lookups, extraction, classification, rewriting, or latency-sensitive work.
- More reasoning does not supply missing facts; retrieval or tools help more there.
