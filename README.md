# CivicSort

A resident reports a problem in English, Hindi, Marathi or Hinglish. CivicSort routes it to a department, flags uncertain cases for review and groups likely duplicates in an officer queue.

[Inspect sample data](results.json) · [Run locally](#run-locally) · [Evaluation](#evaluation-and-limits)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/profile/civic-dark.png">
  <img src="docs/profile/civic-light.png" width="100%" alt="54 sample reports in English, Hindi, Marathi and Hinglish flow to five municipal departments.">
</picture>

**What the diagram shows.** The 54 rows in [results.json](results.json) grouped by language and assigned department. Each band’s width is its report count. These are sample records, not municipal traffic.

## Why group by service area first?

A broken water pipe and a pothole outside the same school can look similar to a text model. Sending them to different teams is more useful than merging them. The [clustering code](backend/cluster.py) partitions reports by predicted category and department, then compares multilingual embeddings within each partition. A wrong routing decision can also keep real duplicates apart.

## How it works

1. The Next.js form at `/report` sends text and a landmark to [FastAPI](backend/api.py). The interface can fall back to local rules when disconnected.
2. [Fast rules](backend/fast_rules.py) handle clear cases. [Model triage](backend/triage.py) handles others. A [completeness score](backend/schema.py) flags reports for review.
3. The API uses bge-m3 embeddings and cosine agglomerative clustering. The [console client](frontend/lib/api.ts) fetches the queue at `/`. If clustering fails, the API can retain stored cluster IDs.

## Run locally

Use Python 3.12, Node.js 22 with npm and [Ollama](https://ollama.com/). Start Ollama and run these commands at the repository root. The model downloads require local disk space.

```sh
ollama pull gemma3:4b
ollama pull bge-m3
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
LLM_BACKEND=ollama OLLAMA_MODEL=gemma3:4b python -m uvicorn backend.api:app --host 127.0.0.1 --port 8000
```

In a second terminal at the repository root, start the web app.

```sh
cd frontend
npm install
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000 npm run dev
```

Open [the reporting form](http://localhost:3000/report), submit a fictional report with a landmark and look for it in [the officer queue](http://localhost:3000/). Check [API health](http://127.0.0.1:8000/health) if the page is using fallback data.

## Evaluation and limits

Run `python -m unittest discover -s tests` to check schema and scoring logic. With the model service running, use `python -m eval.cluster_check` to examine grouping. See [evaluation code](eval/evaluate.py) for label comparisons.

Rules and clustering thresholds were tuned on this same small dataset. The scores cannot estimate accuracy on new reports. Confidence measures completeness, not probability. Romanized Hinglish is a known weak spot. Photos do not reach the live queue. The Streamlit dashboard is an earlier prototype. Keep the demo local and use fictional reports.

## Team and credits

Hacktoberfest Hack Day project by Samarth G, Sujay Tudu, Manas Dhakulkar and Kritagya Gour. Manas contributed [API and console wiring](https://github.com/Mandy172/Rizzpository/commit/d5b0f96), [clustering changes](https://github.com/Mandy172/Rizzpository/commit/725e0f5) and [landmark handling](https://github.com/Mandy172/Rizzpository/commit/9952e58).

[MIT license](LICENSE) · [Sample photo credits](data/photos/ATTRIBUTION.md) · [Gemma terms](https://ai.google.dev/gemma/terms) · [BAAI bge-m3 model card](https://huggingface.co/BAAI/bge-m3)
