# Elastic Stack — Elasticsearch Use Cases & Architecture

This repository documents **3 practical Elasticsearch use cases** explaining **when**, **where**, **how**, and **under what operational conditions** to use Elasticsearch, illustrated with **Mermaid architecture diagrams** and simplified **JSON query examples**.

📄 **Main Document:** [`elasticsearch-architecture-use-cases.md`](./elasticsearch-architecture-use-cases.md)

---

## Contents Overview

| # | Use Case | Core Concepts Covered | Link |
| :--- | :--- | :--- | :--- |
| **1** | **E-Commerce Search & Autocomplete** | Inverted Index, Analyzers (`edge_ngram` / `search_as_you_type`), BM25 Scoring, Fuzziness, Eventual Consistency | [View Section](./elasticsearch-architecture-use-cases.md#use-case-1-e-commerce-search--autocomplete) |
| **2** | **Centralized Log Analytics (ELK Stack)** | Filebeat, Logstash, Kibana, Near Real-Time (NRT), Index Lifecycle Management (ILM) | [View Section](./elasticsearch-architecture-use-cases.md#use-case-2-centralized-log-analytics-elk-stack) |
| **3** | **Real-Time Data Aggregations & Analytics** | Doc Values, Scatter-Gather Topology, `keyword` vs `text` Mapping Rules, Sharding | [View Section](./elasticsearch-architecture-use-cases.md#use-case-3-real-time-data-aggregations--analytics) |

---

## What Each Use Case Includes

1. **When & Where to Use** — Clear problem fit and real-world domains.
2. **How It Works** — High-level internal mechanics.
3. **Architecture / Flow Diagram** — Mermaid diagram visualizing data flow.
4. **Important Conditions & Constraints** — Key trade-offs and production guardrails.
5. **Simple Query / Document Example** — Lightweight JSON pseudo-queries for quick reference.
