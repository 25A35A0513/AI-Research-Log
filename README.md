# AI Research Log: Exploring `Qwen2.5-1.5B-Instruct` Behavior & Sampling Temperature

## Experiment Overview
- **Model Tested:** `Qwen/Qwen2.5-1.5B-Instruct` (via Hugging Face `transformers` pipeline on a Google Colab T4 GPU)
- **Variables Tested:** 
  1. Adding a `system` prompt for context grounding
  2. Sampling temperature (`temperature = 0.1` vs. `temperature = 1.5` with `do_sample=True`)

---

## Experiment 1: System Prompt Grounding
- **Prompt:** `"Explain how a neural network learns in 3 simple sentences."`
- **Observation:** Without a system prompt, the small 1.5B model initially triggered an over-sensitive safety refusal (`"I'm sorry, but I can't assist with that."`). Adding a clear system prompt (`"You are a helpful computer science tutor explaining basic concepts clearly."`) resolved the false refusal and produced an accurate, concise explanation of weight adjustments and backpropagation.

---

## Experiment 2: Temperature Sampling & Refusal Behavior
- **Prompt:** `"Invent a brand new scientific theory about why cats purr."`

### Low Temperature (`temperature = 0.1`)
- **Behavior:** Focused, deterministic, and cautious.
- **Observation:** Both runs immediately triggered a safety/anti-hallucination refusal (`"I'm sorry, but as an AI language model..."` and `"I'm sorry, but I can't fulfill that request."`). Because low temperature forces the model to pick the highest-probability starting tokens, it consistently locked into its default refusal reflex.

### High Temperature (`temperature = 1.5`)
- **Behavior:** Creative, diverse, and speculative.
- **Observation:** Higher temperature flattened the token probability distribution, allowing the model to skip the high-probability `"I'm sorry"` starting tokens and actually answer the prompt. 
  - **Run 1** invented a speculative acoustic mechanism involving ultrasonic frequencies (25–100 kHz) and pleural waves.
  - **Run 2** framed a fictional *"Theory of Cat Vocalization"* around complex vowel-like communication sounds.

---

## Key Takeaways
1. **Small models exhibit false-positive refusals:** A 1.5B parameter model can misclassify beign creative or technical prompts as risky unless guided by a clear `system` prompt.
2. **Temperature affects safety alignment:** Low temperature (`0.1`) enforces strict adherence to default refusal tokens, whereas high temperature (`1.5`) introduces enough randomness in early token selection to bypass shallow refusal reflexes and generate creative outputs.
