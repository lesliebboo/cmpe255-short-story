# How Do You Grade a RAG System? A Short Story on RAG Evaluation

**Course:** CMPE 255 (Data Mining), Short Story Assignment
**Author:** Weihao Fu

This repository contains all artifacts for my short story assignment. The topic is a recent survey on how to evaluate retrieval-augmented generation (RAG) systems.

## 1. The paper

| | |
| --- | --- |
| **Title** | Retrieval Augmented Generation Evaluation in the Era of Large Language Models: A Comprehensive Survey |
| **Authors** | Aoran Gan, Hao Yu, Kai Zhang, Qi Liu, Wenyu Yan, Zhenya Huang, Shiwei Tong, Enhong Chen, Guoping Hu |
| **Affiliation** | University of Science and Technology of China, with McGill University, Tencent, and iFLYTEK |
| **Year / venue** | 2025, arXiv preprint (formatted for Frontiers of Computer Science) |
| **Link** | https://arxiv.org/abs/2504.14891 |

## 2. Deliverables

| Deliverable | Where to find it |
| --- | --- |
| Medium article (written from scratch and published by me) | [How Do You Grade a RAG System? A Guide to RAG Evaluation](https://medium.com/@fuweihao101/how-do-you-grade-a-rag-system-a-guide-to-rag-evaluation-8d8818419b98) |
| Slide deck on Speaker Deck | [RAG Evaluation Slides](https://speakerdeck.com/weihao/rag-evaluation-slides) |
| Slide deck file (PDF) | [`slides/`](slides/) |
| 10 to 15 minute explanation video | [YouTube](https://youtu.be/FgK0Vuat1cw) |
| This README | you are reading it |

## 3. Summary of the paper

A RAG system pairs a retriever (finds relevant documents) with a generator (a language model that writes the answer from them). Because quality depends on both parts and on how they interact, the survey builds a map of how to evaluate them.

- **Internal evaluation** checks the pipeline itself. For retrieval it defines relevance, comprehensiveness, and correctness. For generation it defines relevance, faithfulness, and correctness. It also covers upstream steps such as chunking and embedding models.
- **Classic metrics** come from information retrieval (Hit@K, Precision, Recall, F1, MRR, NDCG, MAP) and text generation (Exact Match, ROUGE, BLEU, METEOR, BERTScore).
- **LLM-era metrics** let a model act as the grader. Output-based methods read the generated text (RAGAS, FactScore, key-point recall, semantic perplexity). Representation-based methods look at embeddings and hidden states (GPTScore, ARES, Thrust).
- **External evaluation** covers safety (robustness, factuality, adversarial attacks, privacy, fairness, transparency) and efficiency (latency and cost).
- **Resources:** the survey catalogs RAG benchmarks, datasets, and evaluation frameworks in two tables.
- **Meta-analysis of 582 papers:** generation quality is evaluated in 90.9% of papers and retrieval quality in 89.3%, but efficiency in only 47.3% and safety in only 9.1%. Classic metrics still dominate, while LLM-as-judge papers grew sharply (43 papers in 2024 H2).
- **Open problems:** unstable LLM judges, high evaluation cost, untested reasoning models, and limited language coverage.

## 4. Why this fits CMPE 255

Retrieval in RAG is similarity search over embeddings, the same family of ideas behind nearest-neighbor search, clustering, and recommender systems. The survey also discusses evaluation metrics, ranking quality, and meta-analysis of the literature, all of which connect to data mining topics from the course.

## 5. My own take (short version)

Unstable LLM judges are the most urgent open problem. If scores change with the judge model or prompt, results from different papers cannot be compared. A practical fix is to report the judge, its version, and the prompt, and to check it against a small human-labeled sample. The full discussion is in the Medium article.

## 6. Repository structure

```
.
├── README.md
├── slides/      slide deck (PDF)
├── video/       explanation video
└── images/      diagrams used in the article and slides
```

## 7. Assignment checklist

- [ ] Public GitHub repository with this README
- [ ] Repository link added to the course spreadsheet
- [x] Medium article published (from scratch, paraphrased, with figures and my own opinions)
- [x] Slides published on Speaker Deck (SlideShare upload unavailable)
- [ ] 10 to 15 minute video with slides uploaded to this repository
- [ ] Medium and SlideShare links filled in above

## 8. Reference

Gan, A., Yu, H., Zhang, K., Liu, Q., Yan, W., Huang, Z., Tong, S., Chen, E., Hu, G. (2025). *Retrieval Augmented Generation Evaluation in the Era of Large Language Models: A Comprehensive Survey.* arXiv preprint arXiv:2504.14891.
