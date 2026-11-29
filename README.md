# 🧠 Gemini Coding Brain

> An autonomous AI agent that learns coding concepts every day using the Gemini API,
> commits its growing knowledge base to GitHub automatically, and builds a fine-tuning
> dataset for future offline model training.

<!-- STATS_START -->
## 📊 Live Stats

| Metric | Value |
|---|---|
| Total Topics Learned | **5471** |
| Last Updated | `2026-11-29T01:01:48.843089+00:00` |
| Dataset Size | `5471 entries` |

## 📂 Categories Learned

| Category | Topics |
|---|---|
| data-structures | 4016 |
| algorithms | 351 |
| trading-strategies | 228 |
| crypto-blockchain | 218 |
| technical-analysis | 147 |
| system-design | 121 |
| market-analysis | 114 |
| stocks-markets | 71 |
| databases | 57 |
| security | 43 |
| probability-math | 27 |
| networking | 27 |
| machine-learning | 23 |
| web-dev | 9 |
| language-specific | 7 |
| devops | 7 |
| best-practices | 2 |
| data-visualization | 2 |
| testing | 1 |

## 🕐 Last 5 Topics Learned

- `Implementation of a lock-free thread-safe concurrent Bounding Volume Hierarchy (BVH) using atomic bounding-box-merging and node-refitting CAS primitives alongside hazard pointer memory reclamation for high-throughput ray-triangle intersection querying and multi-core parallel geometric collision detection execution in real-time computer graphics rendering pipelines and concurrent game physics simulation engines`
- `Implementation of a lock-free thread-safe concurrent Suffix Automaton using atomic state-transition-linking and string-extending CAS primitives alongside hazard pointer memory reclamation for high-throughput substring querying and multi-core parallel sub-linear pattern matching execution in real-time text analysis systems and concurrent genomic sequence processing engines`
- `Implementation of a lock-free thread-safe concurrent Disjoint-Set (Union-Find) data structure using atomic path-compression and rank-union CAS primitives alongside hazard pointer memory reclamation for high-throughput connected components analysis and multi-core parallel equivalence relation tracking execution in real-time graph processing platforms and concurrent network clustering engines`
- `Implementation of a lock-free thread-safe concurrent Priority Search Tree using atomic coordinate-pairing and priority-sorting CAS primitives alongside hazard pointer memory reclamation for high-throughput orthogonal range querying and multi-core parallel spatial database execution in real-time geographic information systems and concurrent GIS mapping engines`
- `Implementation of a lock-free thread-safe concurrent Tries-based Routing Table using atomic prefix-matching and node-allocating CAS primitives alongside hazard pointer memory reclamation for high-throughput packet forwarding and multi-core parallel next-hop lookup execution in real-time software-defined networking routers and concurrent telecommunication switching engines`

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
