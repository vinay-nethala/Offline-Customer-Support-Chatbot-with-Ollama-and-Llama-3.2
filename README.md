# Offline Customer Support Chatbot (Ollama + Llama 3.2)

A simple offline customer support chatbot for an e-commerce store (`Chic Boutique`), built with Python and Ollama.

It compares **Zero-Shot** and **One-Shot** prompting using `llama3.2:3b`, logs outputs in `eval/results.md`, and includes a smooth **glassmorphism UI** in `static/`.

## What this project includes

- `chatbot.py` to run 20 adapted e-commerce queries
- `prompts/zero_shot_template.txt` and `prompts/one_shot_template.txt`
- `eval/results.md` with scoring rubric + result table
- `setup.md` for step-by-step setup
- `report.md` for analysis and conclusions
- `docs/` with Mermaid architecture/workflow docs

## Quick run

```bash
ollama pull llama3.2:3b
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python chatbot.py
```

Then open `eval/results.md`, score each response (Relevance, Coherence, Helpfulness), and complete `report.md`.

## UI preview

To test the web UI:

```bash
python -m http.server 8000
```

Open: `http://localhost:8000/static/`

## Notes

- Fully local workflow (privacy-friendly)
- No MIT/CONTRIBUTING extra files added
- Documentation kept short and practical
