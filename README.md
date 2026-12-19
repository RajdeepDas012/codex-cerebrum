# 🧠 Gemini Coding Brain

> An autonomous AI agent that learns coding concepts every day using the Gemini API,
> commits its growing knowledge base to GitHub automatically, and builds a fine-tuning
> dataset for future offline model training.

<!-- STATS_START -->
## 📊 Live Stats

| Metric | Value |
|---|---|
| Total Topics Learned | **6009** |
| Last Updated | `2026-12-19T05:31:44.492503+00:00` |
| Dataset Size | `6009 entries` |

## 📂 Categories Learned

| Category | Topics |
|---|---|
| data-structures | 4490 |
| algorithms | 388 |
| crypto-blockchain | 238 |
| trading-strategies | 228 |
| technical-analysis | 147 |
| system-design | 121 |
| market-analysis | 114 |
| stocks-markets | 71 |
| databases | 61 |
| security | 44 |
| probability-math | 27 |
| networking | 27 |
| machine-learning | 25 |
| web-dev | 9 |
| language-specific | 7 |
| devops | 7 |
| best-practices | 2 |
| data-visualization | 2 |
| testing | 1 |

## 🕐 Last 5 Topics Learned

- `Implementation of a lock-free thread-safe concurrent Radix Tree using atomic prefix-bit-matching and child-node-allocation CAS primitives alongside hazard pointer memory reclamation for high-throughput IP routing table lookups and multi-core parallel longest prefix matching execution in real-time software-defined networking platforms and concurrent packet forwarding engines`
- `Implementation of a lock-free thread-safe concurrent HNSW (Hierarchical Navigable Small World) graph using atomic layer-connection and node-neighborhood-descriptor CAS primitives alongside hazard pointer memory reclamation for high-throughput approximate nearest neighbor vector searches and multi-core parallel high-dimensional similarity querying execution in real-time vector database platforms and concurrent machine learning embedding retrieval engines`
- `Implementation of a lock-free thread-safe concurrent K-D Tree using atomic bounding-box-splitting and point-insertion CAS primitives alongside hazard pointer memory reclamation for high-throughput multi-dimensional nearest neighbor searches and multi-core parallel spatial clustering execution in real-time machine learning inference platforms and concurrent spatial database indexing engines`
- `Implementation of a lock-free thread-safe concurrent B+ Tree using atomic leaf-sibling-linking and split-descriptor CAS primitives alongside hazard pointer memory reclamation for high-throughput range queries and multi-core parallel sorted index execution in real-time in-memory databases and concurrent storage engine architectures`
- `Implementation of a lock-free thread-safe concurrent Quotient Filter using atomic metadata-bit-shifting and run-descriptor CAS primitives alongside hazard pointer memory reclamation for high-throughput approximate membership queries and multi-core parallel high-density storage execution in real-time distributed caching platforms and concurrent database storage engines`

<!-- STATS_END -->

---

## 🚀 How It Works

```
GitHub Actions (every ~72 min = 20x per day)
        ↓
  agent.py picks next topic from queue
        ↓
  Gemini learns it deeply → returns structured JSON
        ↓
  Saves to data/knowledge_base.json
        ↓
  Writes daily log to data/logs/YYYY-MM-DD.md
        ↓
  Exports training pair to export/finetune_ready.jsonl
        ↓
  Updates README stats
        ↓
  GitHub Actions commits everything automatically
```

---

## 📁 Project Structure

```
gemini-coding-brain/
├── .github/
│   └── workflows/
│       └── daily_train.yml      ← runs 20x per day
├── agent/
│   ├── agent.py                 ← main orchestrator
│   ├── topic_manager.py         ← picks next topic
│   ├── learner.py               ← asks Gemini, structures response
│   ├── logger.py                ← daily logs + README updates
│   └── exporter.py              ← JSONL export for fine-tuning
├── data/
│   ├── knowledge_base.json      ← 📈 grows with every run
│   ├── topics_queue.json        ← topic queue (auto-refills)
│   └── logs/
│       └── YYYY-MM-DD.md        ← daily learning logs
├── export/
│   └── finetune_ready.jsonl     ← future fine-tuning dataset
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup (5 minutes)

### 1. Fork / Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/gemini-coding-brain
cd gemini-coding-brain
```

### 2. Get a Gemini API Key

Go to [aistudio.google.com](https://aistudio.google.com) → Get API key → Copy it

**It's free** — Gemini 3.5 Flash lite has a generous free tier.

## 🧪 Run Locally (Optional)

```bash
# Install dependency
pip install -r requirements.txt

# Set your key
export GEMINI_API_KEY="your-key-here"   # Mac/Linux
set GEMINI_API_KEY=your-key-here        # Windows

# Run once
python agent/agent.py
```

---

## 📂 Knowledge Base Format

Each entry in `knowledge_base.json` looks like:

```json
{
  "topic": "Python list comprehensions vs loops",
  "category": "language-specific",
  "language": "python",
  "difficulty": "intermediate",
  "summary": "...",
  "key_points": ["...", "..."],
  "code_example": {
    "language": "python",
    "description": "...",
    "correct": "...",
    "wrong": "..."
  },
  "common_mistakes": ["..."],
  "best_practices": ["..."],
  "when_to_use": "...",
  "when_not_to_use": "...",
  "interview_questions": [
    { "question": "...", "answer": "..." }
  ],
  "related_topics": ["...", "..."],
  "confidence_score": 0.95,
  "learned_at": "2025-06-15T10:30:00+00:00",
  "run_number": 42
}


---

### 📂 Licence

MIT — use it, fork it, build on it.
