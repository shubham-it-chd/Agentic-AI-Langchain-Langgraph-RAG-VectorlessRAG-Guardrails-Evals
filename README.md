# Agentic AI — LangChain, LangGraph, RAG, Guardrails & Evals

Enterprise AI pipeline playground exploring autonomous LangGraph workflows, retrieval-augmented generation (RAG and VectorlessRAG), security guardrails, and response evaluation.

## Repository Structure

- `main.py` — Starter entry point script.
- `src/01-langchainintro.ipynb` — Introductory LangChain notebook.
- `pyproject.toml` / `uv.lock` — Python project metadata and locked dependencies managed with `uv`.
- `requirements.txt` — Pip-compatible dependency list.
- `.python-version` — Pinned Python runtime version.

## Setup & Usage

Using `uv` (recommended):

```bash
uv sync
uv run python main.py
```

Using `pip`:

```bash
python -m venv .venv
pip install -r requirements.txt
python main.py
```

To explore the notebook, open `src/01-langchainintro.ipynb` in Jupyter or VS Code with the virtual environment selected.

## License

Licensed under the [MIT License](LICENSE).
