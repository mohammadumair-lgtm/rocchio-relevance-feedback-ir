# Rocchio Relevance Feedback — Information Retrieval

An intelligent retrieval system that improves search results through relevance feedback, built for the Open Ended Lab (Experiment 13, Task 5) in Information Retrieval.

Users often enter short or ambiguous queries, so search engines return irrelevant documents. This project implements TF-IDF ranked retrieval over a 36-document collection, then applies the Rocchio algorithm: the user marks relevant and non-relevant documents, the query vector is updated, and the refined ranking is compared with the original.

## Results

| Metric | Before feedback | After feedback |
|---|---|---|
| MAP | 0.7024 | 1.0000 |
| Mean nDCG@5 | 0.6548 | 1.0000 |

## Files

- `OEL_IR_Task5_s2024ai001.ipynb` — complete executed notebook (dataset creation, inverted index, TF-IDF retrieval, Rocchio feedback, evaluation, parameter experiment)
- [`EXPLANATION.md`](EXPLANATION.md) — plain-English explanation of the system, metrics, and results
