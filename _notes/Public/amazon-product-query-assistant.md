---
title: Amazon Product Query Assistant
category: project
format: notes
feed: show
date: 2026-03-01
---
<!-- markdownlint-disable MD033 MD059 -->

Amazon Product Query Assistant is a Streamlit app for exploring Amazon product listings and reviews. We used a subset of the [Amazon Reviews 2023](https://amazon-reviews-2023.github.io/) appliance data to compare how keyword search, semantic search, and retrieval-augmented generation (RAG) answer the same shopping question.

<p align="center">
      <img src="../../assets/img/thumbnails/amazon-assistant-rag-workflow.svg" width="100%" alt="Workflow from a shopping question through hybrid retrieval to a generated answer">
      <em>Figure 1: Hybrid retrieval and answer generation</em>
</p>

The app provides two ways to explore the data:

- **Retrieval Mode**: Compare BM25 keyword matches, semantic matches based on embeddings, and a hybrid ranking that combines the two.
- **RAG Mode**: Ask a question in plain language and read a generated answer alongside the retrieved product listings and review excerpts.

This is a collaborative project. I added the Hybrid RAG tab while preserving the original search flow, so users can compare a generated answer with the search results behind it.

Click [here](https://yhouyang02-dsci-575-project-yuhengo-mkcchoy.share.connect.posit.cloud/) to try the app. View the source code on [GitHub <img src="../../assets/img/github-icon.svg" alt="GitHub" width="16"/>](https://github.com/yhouyang02/amazon-product-query-assistant).

<u>Technologies</u>: BM25 • FAISS • LangChain • Python • RAG • Streamlit
