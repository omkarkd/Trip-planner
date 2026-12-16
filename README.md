# Trip Planner — Multi-Agent Travel Planning with LangGraph

Type a trip request in plain English, such as *"suggest a 5 day trip from UK to India"* or *"4 days in Edinburgh"*. The planner works out where and when you want to go, finds real flights and hotels, and writes a day-by-day itinerary.

Built with **LangGraph**, **LangChain** and open-weight LLMs served through **Ollama**.

## How it works

The planner is a LangGraph state graph. Each node does one job, and flight and hotel searches run in parallel.

```mermaid
flowchart LR
    A[extract_trip] -->|no destination| B[suggest_destination]
    A -->|country| C[plan_country]
    A -->|city| D[prepare_search]
    B --> D
    C --> D
    D --> E[search_flight]
    D --> F[search_hotel]
    E --> G[build_itinerary]
    F --> G
```

| Node | What it does |
|---|---|
| `extract_trip` | A small, fast LLM (`qwen2.5:1.5b`, temperature 0) pulls origin, destination, dates and trip length out of the request into a validated Pydantic schema |
| `suggest_destination` | If no destination is given, picks one in your home country that suits the season |
| `plan_country` | If a whole country is given, picks cities and splits the days between them |
| `prepare_search` | Resolves cities to IATA airport codes and works out dates and season |
| `search_flight` | Live flight schedules from the **OAG** API |
| `search_hotel` | Hotel and place research via **Tavily** web search |
| `build_itinerary` | A larger LLM (`llama3.2`) writes the final day-by-day plan |

**Engineering details**
- **One model factory** (`llm.py`): local Ollama or a remote, key-protected Ollama server is a `.env` change, with no code changes.
- **Cached tool calls** (`tools/cache.py`) avoid repeated API hits while developing.
- **Offline geo helpers** (`airportsdata`, `pycountry`): airport lookup, country detection and hemisphere-aware seasons, all without an LLM call.
- **Checkpointing**: each run has a thread ID, so conversations can be resumed (in-memory by default, Postgres supported).

## Tech stack

Python 3.11 · LangGraph · LangChain · Ollama (Qwen 2.5, Llama 3.2) · Pydantic · OAG Flights API · Tavily · uv

## Run it

```bash
cd travel_agent
uv sync
```

Create a `.env` file in the project root:

```env
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_API_KEY=            # only if your Ollama server needs one
OAG_FLIGHT_API_KEY=your_key
TAVILY_API_KEY=your_key

# optional
DEFAULT_ORIGIN=LGW
EXTRACT_MODEL=qwen2.5:1.5b
ITINERARY_MODEL=llama3.2
```

Then plan a trip:

```bash
uv run python scripts/run.py "suggest a 5 day trip from uk to india"
uv run python scripts/run.py "4 days in Edinburgh" --quiet
```

`run.py` streams each node as it finishes, with timings, so you can watch the graph work.

## Repository layout

```
travel_agent/     current version (LangGraph graph, nodes, tools, scripts)
v1/               first prototype and LangGraph learning notebook
tools/            early standalone flight and Tavily tools
```

## License

Apache-2.0
