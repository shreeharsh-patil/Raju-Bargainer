# Raju's Royal Artifacts

A fictional-bazaar demo built with Google ADK, Gemini, and FastAPI. Chat with a shopkeeper character, ask about the built-in inventory, and negotiate a simulated purchase. The demo does not connect to retailers, process payments, or purchase real products. Inventory and session state are held in memory.

![Raju's Royal Artifacts banner](assets/banner.png)

## Run locally

Create a Python virtual environment, then install the requirements:

```sh
python -m pip install -r requirements.txt
```

Set the required Gemini configuration locally using [`.env.example`](.env.example) as a reference; never commit real credentials. Start the app with:

```sh
python -m uvicorn app.fast_api_app:app --reload --port 8000
```

Open `http://localhost:8000`. The agent's responses depend on the configured model service.

## Project map

- [`index.html`](index.html): Bazaar chat interface.
- [`app/agent.py`](app/agent.py): Shopkeeper agent and inventory functions.
- [`app/fast_api_app.py`](app/fast_api_app.py): Local API and streaming interface.
- [`tests/test_agent.py`](tests/test_agent.py): Agent and inventory tests; run with `python -m pytest tests/test_agent.py`.
