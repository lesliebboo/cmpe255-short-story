# Short story video — talk track (10–15 min, one take)

**What this is:** a narration script for the 12-slide deck you already uploaded
(Speaker Deck: https://speakerdeck.com/weihao/rag-evaluation-slides) and the
Medium article you already published yourself
(https://medium.com/@fuweihao101/how-do-you-grade-a-rag-system-a-guide-to-rag-evaluation-8d8818419b98).
It is only a talk track for your own slides and article — read it as-is or
ad-lib around it. It adds no new article text.

**Timing:** ~1,600 words at a normal speaking pace (~130 words/min) ≈ 12–13 minutes,
inside the 10–15 minute requirement. Per-slide times below are a guide, not a
stopwatch — if you run short, slow down on slides 5 and 7; if you run long,
trim slide 9.

**Recording:** screen-record the slides while you talk, one take, no re-recording.
Export/compress to **under 100 MB**, then upload via the GitHub web UI into
`video/` in https://github.com/lesliebboo/cmpe255-short-story (same web-upload
steps as the slides PDF — the push tool cannot take a video file). The Canvas
submission (repo link, submitted 2026-11-10 03:03 PT, submission 4751833) does
not change when the video lands in the repo.

---

## Slide 1 — Title (0:00–0:45)

Hi, I'm Weihao Fu, and this is my CMPE-255 short story. The paper I'm covering
is "Retrieval Augmented Generation Evaluation in the Era of Large Language
Models: A Comprehensive Survey," by Gan and colleagues, published on arXiv in
2025. The question behind the whole paper is simple: how do you grade a RAG
system? A RAG system is supposed to give better answers by looking things up
first — but if the answer is wrong, how do you know what went wrong? That is
what this survey maps out, and I will walk through that map.

## Slide 2 — RAG is a librarian plus a writer (0:45–1:50)

Think of a RAG system as two students sharing one exam. One is the librarian:
the retriever hunts through a library for pages that might hold the answer.
The other is the writer: the generator reads those pages and drafts the answer.
The grader — the evaluation — has to say which part failed, or whether they
failed together. That is harder than grading a normal language model, because
a good writer cannot fix a librarian who brought the wrong pages, and a good
librarian cannot save a writer who misreads the right ones. So evaluation has
to look at each step, not just the final answer.

## Slide 3 — RAG runs in two halves (1:50–3:00)

The pipeline has two halves. The offline half is done once: collect a corpus,
like Wikipedia or company documents, clean it, cut it into chunks, turn each
chunk into an embedding — a vector that captures meaning — and store everything
in an index, keyword-based like BM25 or vector-based. The online half runs for
every question: understand the query, rewrite it or split it into sub-questions,
recall candidate documents, fuse and rerank them into a short list, and then
generate the answer, with the language model reading the question and the
selected documents inside a prompt template. The key point is that quality
depends on every step, and on how the steps work together.

## Slide 4 — The survey's map of RAG evaluation (3:00–4:00)

The survey splits evaluation into two layers. Internal evaluation asks: does
the pipeline work? For retrieval, that means relevance, comprehensiveness, and
correctness. For generation, relevance, faithfulness, and correctness. It also
covers upstream steps, like chunking and embedding quality. External evaluation
asks: can we trust and afford the system? That is safety — robustness,
factuality, attacks, privacy, fairness — and efficiency — latency and cost.
The survey also catalogs RAG benchmarks and tools, and runs a meta-analysis
over 582 papers. Keep this two-layer map in mind; everything else is detail
inside it.

## Slide 5 — Six internal checks (4:00–5:30)

This is the core of the paper, so I will go slowly. There are six checks, each
one comparing two things. For retrieval: relevance — retrieved documents versus
the query, do the pages match what was asked? Comprehensiveness — documents
versus each other, do they cover different useful angles or just repeat one
point? Correctness — retrieved documents versus all candidate documents, are
the truly relevant ones ranked above the irrelevant ones? For generation:
relevance — the answer versus the query, does it address the question?
Faithfulness — the answer versus the retrieved documents, does it stick to what
the documents say? And correctness — the answer versus a gold answer, is it
actually right? Faithfulness is the one I find most interesting. An answer can
be correct by luck and still be unfaithful to the retrieved text, and in a RAG
system that is a warning sign, because the whole point of retrieval is to
ground the answer in evidence.

## Slide 6 — The classic toolbox (5:30–6:45)

Most RAG papers still grade their systems with metrics borrowed from two older
fields. From information retrieval, for the retriever: Hit at K, Precision,
Recall, and F1 — did the right documents show up? And rank-aware ones — MRR,
NDCG, MAP — how high did the best documents rank? From natural language
generation, for the generator: Exact Match — is the answer identical to the
reference? Overlap metrics — ROUGE, BLEU, METEOR — how many words overlap?
And BERTScore, which asks whether the two texts mean the same thing even with
different words. The caution the survey adds is important: overlap metrics
punish a correct answer that is worded differently. For a medical or
customer-support assistant, a correct answer in different words is still
correct, so I would not rely on BLEU or ROUGE alone. Chunking and embedding
choices are judged through downstream retrieval, and through benchmarks like
MTEB.

## Slide 7 — The LLM era: a model grades the model (6:45–8:15)

Overlap metrics miss meaning, so newer work uses language models themselves
to judge RAG output. The survey sorts these into two groups. Output-based
methods read the text the model wrote: judge prompts, like RAGAS and
Databricks Eval, ask a strong model whether the answer is supported by the
retrieved context; FactScore breaks an answer into small atomic facts and
checks each one; there is also key-point recall, semantic perplexity, and
risk-aware metrics that separate answerable from unanswerable questions.
Representation-based methods look inside the model instead: embedding
similarity, like GPTScore and ARES, hidden-state signals like Thrust, and
attention — how much the answer actually used the retrieved context. The
trade-off is clear. Output-based methods are easy to read and work with closed
models, but they depend on the judge and the prompt. Representation-based
methods avoid surface wording, but a single similarity number is hard to
interpret. My take: an LLM judge is useful, but the judge needs to be checked
too. Have people label 20 to 50 answers and compare the judge's scores with
those labels. If they disagree often, the judge is not ready.

## Slide 8 — Beyond accuracy: safety and cost (8:15–9:15)

A system that scores well in the lab can still be risky or too expensive to
run. Plugging in an external knowledge base creates new weak spots that a
standalone language model does not have. On safety: robustness — misleading
retrieved text derails the answer; factuality — confident but unsupported
statements, measured by hallucination rate and citation precision and recall;
adversarial attacks — poisoned or hijacked documents steering the output;
privacy — the knowledge base or user queries leaking information; fairness;
and transparency — can users trace why an answer was given? On efficiency:
latency, time to first token and total response time, and cost — tokens,
infrastructure, storage, operations. The survey's conclusion is blunt: defenses
remain weak against sophisticated attacks, and safety evaluation needs more work.

## Slide 9 — Benchmarks keep multiplying (9:15–10:15)

The survey catalogs dozens of benchmarks and frameworks in two tables. A small
selection shows the range. RAGAS, from September 2023: reference-free scoring
with an LLM judge. ARES, November 2023: trained lightweight judges for context
and answer quality. RGB, December 2023: fresh news, testing noise robustness
and refusal of unanswerable questions. MultiHop-RAG: questions that need
several documents. CRAG: knowledge graphs plus web pages, with dynamic facts.
MTRAG: multi-turn conversations. And U-NIAH: very long contexts, needle in a
haystack. Three trends stand out: fresh news data, domain-specific corpora,
and synthetic questions with false premises. My advice from the article: pick
a benchmark that matches your domain, your language, and your need for fresh
data — no single benchmark covers everything.

## Slide 10 — What 582 papers show (10:15–11:00)

The meta-analysis is the part that surprised me most. Out of 582 papers,
90.9 percent evaluate generation quality and 89.3 percent evaluate retrieval
quality — but only 47.3 percent evaluate efficiency, and only 9.1 percent
evaluate safety. Classic metrics still dominate, but LLM-as-judge papers jumped
to 43 in the second half of 2024, up from 7 in the first half. So the field is
very good at measuring whether the answer looks right, and much weaker at
measuring whether the system is safe or affordable. That gap is the story of
this slide.

## Slide 11 — Open problems and my take (11:00–12:00)

The survey lists four open problems. One, LLM judges are black boxes and can
be unstable. Two, thorough evaluation is expensive. Three, reasoning models
and single components are barely tested. Four, most frameworks cover only
English and Chinese. My take is that the first one matters most. If scores
change when the judge model or the prompt changes, results from different
papers cannot be compared, and progress cannot be tracked. The practical fix
is simple: report the judge, its version, and the prompt, and check it against
a small human-labeled sample. For chatbots that cite sources, I would add one
more thing: a citation only helps if it really supports the claim, so citation
precision and recall matter more than a fluent answer.

## Slide 12 — Key takeaways (12:00–12:45)

Four takeaways. One, grade a RAG system in two layers: inside the pipeline
and around it. Two, classic metrics are the most used, but they miss meaning;
LLM judges fill that gap at the price of stability and cost. Three, safety and
efficiency are measured far less than quality — that is the clearest gap.
Four, pick a benchmark that matches your domain, language, and need for fresh
data. The paper is Gan and colleagues, 2025, arXiv 2504.14891, and the full
write-up is in my Medium article linked in the repository README. Thank you.
