# Obsidian Docs Assistant

COMP6708 Assignment 3 · Group 21

[Watch the demo](submission/Assignment3-Group21-demo.mp4) · [Download the presentation](submission/Assignment3-Group21.pptx)

Obsidian Docs Assistant answers questions about Obsidian and its Dataview and Tasks plugins using their official manuals. Ask a question in English or Chinese, then follow a numbered citation to the exact Markdown lines behind the answer. The models, search index, and source documents run locally, so you can ask questions and inspect citations offline after setup.

For example, select **Dataview** and ask “How do I hide the default File column in a table?” In **Docs** mode, you can open a citation to inspect the documented query syntax. Switch to **Compare** to see how the same model answers the question with and without the retrieved passages.

## Run locally

You need Python 3.11, Git, SQLite with FTS5 support, and [Ollama](https://ollama.com/download). Start Ollama on your machine. If you use the CLI, run `ollama serve` in a separate terminal.

From the repository root, create a Python environment and download the embedding and generation models. The initial setup requires an internet connection.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp -n .env.example .env
ollama pull bge-m3
ollama pull qwen3:4b
```

Fetch the manuals and build the search index once.

```sh
python prepare_docs.py
python ingest.py
```

With Ollama running and the Python environment active, launch the app and open <http://127.0.0.1:8501>.

```sh
python -m streamlit run app.py --server.address 127.0.0.1
```

## How the assistant finds an answer

1. **Fetch the manuals.** [prepare_docs.py](prepare_docs.py) downloads Markdown from the [Obsidian Help](https://github.com/obsidianmd/obsidian-help), [Dataview](https://github.com/blacksmithgu/obsidian-dataview), and [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) repositories into `data/`. Each source is pinned to a Git commit in [config.py](config.py), so citations refer to the same version the assistant searched.
2. **Index the passages.** [ingest.py](ingest.py) reads the committed Markdown, splits it by heading, and breaks long sections into overlapping passages. It stores the text, BGE-M3 embeddings, file paths, and source line numbers in a local Chroma database under `chroma_db/`.
3. **Retrieve and answer.** [rag.py](rag.py) searches the selected manuals in two ways. Vector search finds passages related in meaning, while SQLite FTS5 keyword search picks up literal terms such as `WITHOUT ID`. Reciprocal rank fusion combines the rankings. The assistant merges adjacent hits from the same section and gives the numbered excerpts to the local language model as context.

## Configuration

The defaults in [.env.example](.env.example) use Ollama with `qwen3:4b` for answers and `bge-m3` for embeddings. To try another generation model, pull it with Ollama, set `OLLAMA_MODEL` in `.env`, and restart the app. You can reuse the existing index. If you change the embedding model with `OLLAMA_EMBED_MODEL`, rebuild the index with `python ingest.py` and restart the app.

For a Hugging Face setup, install [requirements-huggingface.txt](requirements-huggingface.txt), set both `LLM_BACKEND` and `EMBEDDING_BACKEND` to `huggingface`, and configure `QWEN_MODEL_PATH` and `EMBEDDING_MODEL_PATH` in `.env` before indexing.

## Inspect retrieval

After fetching the manuals, run `python ingest.py --dry-run` to see how the documents split into passages. Once the index is built, run `python check_demo.py` to check whether sample questions retrieve the expected documentation lines and whether the returned excerpts match the source files.
