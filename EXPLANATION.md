# Rocchio Relevance Feedback — Explanation

## Problem
Users enter short or ambiguous queries, so a search engine returns irrelevant documents. This project improves search results through relevance feedback: the user marks documents as relevant or non-relevant, and the system updates the query accordingly.

## Dataset
36 documents across 6 topics (AI, Climate, Health, Space, Cyber Security, Economics), each document 3 paragraphs, average 155 words.

## Q1 — Indexing
Preprocessing: lowercase, tokenization, stopword removal. An inverted index is built as a Python dictionary: `term -> {doc_id: term frequency}`. Vocabulary: 485 terms.

## Q2 — TF-IDF Retrieval
Documents and queries are TF-IDF vectors. Ranking uses cosine similarity. The ambiguous query "data models security" returns a mix of AI and Cyber Security documents in the top 10 — the problem feedback solves.

## Q3 — Rocchio Algorithm
`q_new = α·q + β·(relevant centroid) − γ·(non-relevant centroid)` with α=1, β=0.75, γ=0.15. The updated query contains topic terms the user never typed (query expansion), and the refined ranking puts relevant documents on top.

## Q4 — Evaluation
6 test queries, MAP and nDCG@5 before/after feedback:
- MAP: 0.7024 → 1.0000
- Mean nDCG@5: 0.6548 → 1.0000

A 10-setting α/β/γ experiment shows the gain comes from feedback: with feedback almost off MAP falls to 0.7542, without feedback 0.7024. Feedback can hurt when users mark wrong documents or relevant documents span topics (query drift). The dataset is small and clean, which is why the score is perfect; a large real corpus would improve but not reach 1.0.

## Definitions
- **MAP**: mean over queries of average precision; relevant documents ranked higher give a higher score.
- **nDCG@5**: quality of the top 5 results, with position discount, normalized to 0–1.
- **Centroid**: average vector of a set of documents.
- **Query drift**: updated query moving away from the original topic due to bad feedback.
