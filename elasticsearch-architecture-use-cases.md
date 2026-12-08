# Elasticsearch: 3 Core Use Cases & Architecture Overview

**Topic:** Practical Use Cases, Flow Diagrams, and Operational Conditions for Elasticsearch

---

## Overview
Elasticsearch is a distributed search and analytics engine built on **Apache Lucene**. Unlike traditional SQL databases that use table scans for text matching, Elasticsearch breaks text into an **Inverted Index** for instant keyword search and relevance ranking.

Here are 3 practical use cases explaining **when**, **where**, **how**, and **under what conditions** to use Elasticsearch.

---

## Use Case 1: E-Commerce Search & Autocomplete

### 1. When & Where to Use
* **When:** You need fast product search, auto-suggestions while typing, and handling of typos (e.g., searching for "ifone" instead of "iPhone").
* **Where:** E-commerce stores, product catalogs, and online marketplaces.

### 2. How It Works
* Text fields pass through Analyzers (lowercasing, removing stop-words, stemming) and `edge_ngram` / `search_as_you_type` tokenizers for instant autocomplete suggestions.
* Words are stored in an **Inverted Index** linking terms to Product IDs.
* Results are ranked by relevance (**BM25 Scoring**), with higher weight (boost) given to matching titles over descriptions.

### 3. Workflow Diagram
```mermaid
graph LR
    User[User Search Request] --> API[Backend API]
    API -->|1. Primary DB Write| SQL[(PostgreSQL / MySQL)]
    SQL -->|2. Async Sync| ES[Elasticsearch Index]
    API -->|3. Fast Search Query| ES
    ES -->|4. Ranked Results| API
    API -->|5. Return Response| User
```

### 4. Important Conditions & Constraints
* ⚠️ **Not Source of Truth:** Never use Elasticsearch as your primary transactional database. Save orders and products in a SQL database first, then sync to Elasticsearch.
* 🔄 **Eventual Consistency:** Because syncing from SQL to Elasticsearch is asynchronous, new or updated products may take milliseconds to a few seconds before appearing in search results.
* ⚙️ **Field Boosting & Fuzziness:** Boost titles over descriptions (`title^3`) and enable fuzzy search for minor typos.

### 5. Simple Query Example
```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": {
              "query": "ifone",
              "fuzziness": "AUTO",
              "boost": 3.0
            }
          }
        }
      ],
      "filter": [
        { "term": { "status": "active" } }
      ]
    }
  }
}
```

---

## Use Case 2: Centralized Log Analytics (ELK Stack)

### 1. When & Where to Use
* **When:** You have multiple servers or microservices generating log lines and need to debug errors or monitor health from one place.
* **Where:** DevOps infrastructure, server monitoring, and error tracking pipelines.

### 2. How It Works
* **Filebeat** collects logs from server disks.
* **Logstash** cleans and structures the logs into JSON.
* **Elasticsearch** indexes the logs in time-series format.
* **Kibana** visualizes errors and server metrics in real time.

### 3. Log Pipeline Diagram
```mermaid
graph LR
    App1[Service A] --> FB[Filebeat]
    App2[Service B] --> FB
    FB -->|Ship Logs| LS[Logstash / Ingest]
    LS -->|Parse JSON| ES[Elasticsearch]
    ES -->|Visualize| Kibana[Kibana Dashboard]
```

### 4. Important Conditions & Constraints
* ⏱️ **Near Real-Time (NRT):** Logs become searchable after ~1 second (refresh interval).
* 🧹 **Index Lifecycle Management (ILM):** Auto-delete or archive old logs (e.g., after 30 days) to avoid filling up disk space.

### 5. Simple Log Document & Search Query Example
```json
// Indexed Log Document
{
  "@timestamp": "2026-12-08T10:15:30Z",
  "service": "payment-service",
  "level": "ERROR",
  "message": "Payment gateway connection timeout"
}

// Query: Find payment-service errors in the last 15 minutes
POST /logs-*/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "service.keyword": "payment-service" } },
        { "term": { "level.keyword": "ERROR" } },
        { "range": { "@timestamp": { "gte": "now-15m" } } }
      ]
    }
  }
}
```

---

## Use Case 3: Real-Time Data Aggregations & Analytics

### 1. When & Where to Use
* **When:** You need to calculate statistics, filter counts, or group data dynamically over millions of records (e.g., average price by brand or counts by category).
* **Where:** Analytics dashboards, e-commerce filter sidebars, and reporting tools.

### 2. How It Works
* Uses **Doc Values** (columnar storage on disk) to run calculations fast without overloading memory.
* Uses a **Scatter-Gather** mechanism: the request goes to a Coordinating Node, gets distributed across Data Shards, and partial results are merged back together.

### 3. Distributed Cluster Topology
```mermaid
graph TD
    Client[Client App] --> Coord[Coordinating Node]
    Coord -->|Scatter| Node1[Node 1: Shard 1]
    Coord -->|Scatter| Node2[Node 2: Shard 2]
    Node1 -->|Gather| Coord
    Node2 -->|Gather| Coord
    Coord -->|Final Result| Client
```

### 4. Important Conditions & Constraints
* 🛑 **Mapping Rule:** Always map fields used in aggregations as `keyword`, not `text`. Aggregating on `text` fields can overload memory and crash the server.
* 📦 **Sharding:** Distribute data across Primary and Replica shards for speed and high availability.

### 5. Simple Aggregation Example
```json
POST /products/_search
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        { "term": { "category.keyword": "Electronics" } }
      ]
    }
  },
  "aggs": {
    "by_brand": {
      "terms": { "field": "brand.keyword" }
    },
    "avg_price": {
      "avg": { "field": "price" }
    }
  }
}
```
