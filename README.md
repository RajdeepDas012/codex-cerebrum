# 🧠 Gemini Coding Brain

> An autonomous AI agent that learns coding concepts every day using the Gemini API,
> commits its growing knowledge base to GitHub automatically, and builds a fine-tuning
> dataset for future offline model training.

<!-- STATS_START -->
## 📊 Live Stats

| Metric | Value |
|---|---|
| Total Topics Learned | **6198** |
| Last Updated | `2026-12-27T07:48:36.881895+00:00` |
| Dataset Size | `6198 entries` |

## 📂 Categories Learned

| Category | Topics |
|---|---|
| data-structures | 4654 |
| algorithms | 400 |
| crypto-blockchain | 244 |
| trading-strategies | 228 |
| technical-analysis | 147 |
| system-design | 122 |
| market-analysis | 114 |
| stocks-markets | 71 |
| databases | 64 |
| security | 46 |
| networking | 28 |
| probability-math | 27 |
| machine-learning | 25 |
| web-dev | 9 |
| language-specific | 7 |
| devops | 7 |
| best-practices | 2 |
| data-visualization | 2 |
| testing | 1 |

## 🕐 Last 5 Topics Learned

- `Implementation of a lock-free thread-safe concurrent Splay Tree using atomic root-rotation and zig-zag-splicing CAS primitives alongside hazard pointer memory reclamation for high-throughput self-adjusting search operations and multi-core parallel frequently-accessed-node promotion execution in real-time cache-conscious database platforms and concurrent in-memory indexing engine architectures`
- `Implementation of a lock-free thread-safe concurrent Cuckoo Filter using atomic bucket-kicking and fingerprint-relocation CAS primitives alongside hazard pointer memory reclamation for high-throughput space-efficient item deletion support and multi-core parallel approximate membership query execution in real-time distributed storage platforms and concurrent caching engine architectures`
- `Implementation of a lock-free thread-safe concurrent Levenberg-Marquardt algorithm using atomic Jacobian-updating and damping-factor CAS primitives alongside hazard pointer memory reclamation for high-throughput non-linear curve fitting and multi-core parallel least-squares optimization execution in real-time sensor calibration platforms and concurrent robotics parameter estimation engine architectures`
- `Implementation of a lock-free thread-safe concurrent T-Digest data structure using atomic centroid-merging and quantile-interpolation CAS primitives alongside hazard pointer memory reclamation for high-throughput accurate percentile estimation and multi-core parallel streaming metric aggregation execution in real-time cloud monitoring platforms and concurrent observability telemetry engine architectures`
- `Implementation of a lock-free thread-safe concurrent KD-Tree using atomic bounding-plane-splitting and child-node-linking CAS primitives alongside hazard pointer memory reclamation for high-throughput multi-dimensional spatial searching and multi-core parallel nearest-neighbor query execution in real-time robotic sensor simulation platforms and concurrent computer vision engine architectures`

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
