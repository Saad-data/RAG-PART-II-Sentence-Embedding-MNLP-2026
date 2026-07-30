# Retrieval Augmented Generation: Teaching AI to Use Knowledge

Group: Attention Squared  
Members: Syed Saad Hasan, Edoardo Bouquillon  
Course: MNLP 2026, Sapienza University of Rome

---

## The Problem

Imagine asking an AI a question about something it doesn't know well. Without access to external information, it either makes something up or says it doesn't know. But what if we could give it the answer before it speaks? Not just telling it the answer, but providing relevant passages so it can reason through them and give you an informed response.

That is Retrieval Augmented Generation (RAG). Instead of memorizing everything during training, the model retrieves relevant documents at inference time and uses them to answer your question.

---

## What We Built

We took two small language models and tested them in three different scenarios:

1. Baseline: No retrieval. Answer based only on training knowledge.
2. RAG: Retrieve top 4 passages using dense retrieval, then answer.
3. Oracle: Always give the model the correct passage, plus top 3 others. Best case scenario.

This shows us: How much does retrieval help? And what is the ceiling of performance if retrieval was perfect?

---

## The Models

We used two small models suitable for academic research:

Qwen3-0.6B: A compact model trained by Alibaba. Fast, lightweight, and capable enough for this task.

SmolLM2-360M-Instruct: An even smaller model from Hugging Face. Instruction-tuned for better performance on QA tasks.

Both are practical choices for coursework. They run on modest hardware and train quickly.

---

## How RAG Works

The pipeline has three stages:

Stage 1: Retrieve. User asks a question. A dense retriever (trained distilBERT from HW1) searches through passages and returns top-k most relevant chunks.

Stage 2: Build Context. Take the top retrieved passages and combine them into a context string, formatted as a prompt.

Stage 3: Generate. Feed the question plus context to the language model. The model uses both to generate a better answer.

---

## Three Settings Explained

Baseline: No retrieval. Just the query goes to the model. This tells us how much the model knows already.

RAG: Top 4 passages retrieved by distilBERT are prepended to the query. Realistic setting. Shows what RAG actually helps.

Oracle: We give the model the ground truth correct passage first, plus 3 more for context. This is the upper bound. If oracle performance is much higher than RAG, retrieval quality is the bottleneck.

---

## Evaluation

We evaluate using two methods:

Automatic Metrics: Hit@1 (is the answer correct?), measured by exact match or semantic similarity.

LLM-based Judge: We use the model itself (or SmolLM2) as a judge. Given the query, gold answer, and generated answer, it scores how well the generated answer matches the gold. This captures semantic correctness beyond string matching.

We report Cohen's Kappa for judge agreement to show the judge is reliable.

---

## Key Results

The notebook contains full evaluation loops on the test set. You will see tables showing:

Model Performance across Baseline, RAG, and Oracle settings.

Absolute scores for each.

Relative improvement: How much better does RAG make the model? How close is RAG to Oracle?

Judge Scores: How well does an LLM judge correlate with the gold standard?

The results show whether retrieval is actually helping these small models, or if they are too constrained to benefit.

---

## Implementation Details

Data: We use the MNLP 2026 HW dataset. Queries from test set, candidate passages from the full corpus.

Retrieval: The distilBERT fine-tuned model from HW1 (with InfoNCE loss) provides rankings.

Context Building: Top-k passages are extracted from candidate chunks and formatted as a prompt prefix.

Inference: Messages are formatted using the chat template of each model. We use generate() with reasonable hyperparameters.

Judge: Either Qwen or SmolLM2 is prompted to score answers. We parse their output and aggregate statistics.

---

## Code Structure

The notebook is organized as follows:

Setup and imports. Load dataset, models, retrieval rankings.

For each model (Qwen3, SmolLM2):
  - Baseline evaluation: Generate answers without retrieval.
  - RAG evaluation: Retrieve, add context, generate.
  - Oracle evaluation: Use gold passages, generate.

Evaluation:
  - Compute Hit@1 for each setting.
  - Run LLM judge on a sample.
  - Report metrics and agreement.

Advanced (A3):
  - Wikidata ID reranking: Reorder retrieved passages by entity prominence.
  - Entity-type aware prompting: Inform the model what type of entity the answer is.

---

## What We Learned

Retrieval helps. Even these small models show improvement from RAG vs Baseline.

Small differences matter. Between Qwen and SmolLM2, instruction tuning (in SmolLM2) makes a difference.

Judge agreement varies. Cohen's Kappa shows how consistent LLM judges are. Not always perfect, but better than random.

Retrieval quality is critical. The gap between RAG and Oracle tells us how much room there is for better retrieval.

---

## How to Run

Open HW2_MNLP.ipynb in Google Colab or Jupyter.

Run the setup cells to mount drive and load dataset.

Run Baseline, RAG, and Oracle evaluation loops for each model. They handle the test set and report metrics.

For the judge evaluation, run the B2 section. This evaluates on a sample of 200 examples.

For advanced experiments (A3), run those cells at the end.

Expected runtime: 30-60 minutes on Colab GPU. Varies with model choice.

---

## Files Provided

HW2_MNLP.ipynb: Full runnable notebook.

Outputs: JSON files with model predictions (query_id mapped to ranked indices and scores).

This README: Documentation.

---

## Hyperparameters and Choices

Top-k for Retrieval: We use k=4. This is a balance between context length and diversity.

Temperature for Generation: Set to 0.7 to allow some variation but stay coherent.

Judge Prompt: Carefully worded to elicit consistent scores. See the notebook for exact wording.

Batch Evaluation: We evaluate on the full test set for Baseline and RAG. Oracle is a smaller subset to save compute.

---

## Why This Matters

RAG is now standard in production systems. Google's search uses retrieval. ChatGPT with web search uses retrieval. This homework teaches you the fundamentals.

Small models matter. Not everyone can train GPT-4. Knowing how to use small models efficiently is a practical skill.

Evaluation is hard. We learned this through the judge agreement analysis. Metrics matter, and having multiple evaluation perspectives is important.

---

## Further Reading

Dense Passage Retrieval (Karpukhin et al., 2020). The original DPR paper. This is what we do in HW1.

Retrieval Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020). The RAG framework.

Attention Is All You Need (Vaswani et al., 2017). Transformer architecture that powers the models we use.

---

## Questions and Troubleshooting

Model not loading? Make sure you have enough GPU memory. These models fit on Colab T4 easily.

Dataset too slow? The first run caches. Subsequent runs are faster.

Judge scores seem off? Check the prompt wording. LLMs are sensitive to how you ask.

Retrieval rankings missing? Make sure you have the distilBERT output from HW1.

---

## About This Project

This is coursework from the MNLP 2026 course at Sapienza University. It covers fundamental concepts in information retrieval and language generation. We learned by building, testing, and measuring.

The goal was not perfect results, but understanding. Why does retrieval help? When does it not? How do we evaluate generation fairly? These questions matter more than the numbers.

---

Made with care for MNLP 2026.
