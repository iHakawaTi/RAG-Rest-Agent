# RAG Restaurant Agent

A retrieval-augmented chatbot that does a restaurant receptionist's job: it answers menu questions, recommends dishes and takes orders, then logs each confirmed order to a CSV file.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/iHakawaTi/RAG-Rest-Agent/blob/main/RAG_Restaurant_Agent.ipynb)

## How it works

1. **Knowledge base:** a small Jordanian / Levantine menu (prices in JOD) is embedded with `gemini-embedding-001` (768 dimensions) into an in-memory vector index.
2. **Retrieval tool:** `search_menu(query)` embeds the customer's question and returns the 5 closest menu items by cosine similarity.
3. **Agent:** `gemini-2.5-flash` runs with a sales and support system prompt and calls `search_menu` as a tool, so answers stay grounded in the real menu.
4. **Orders:** when the customer confirms, the agent emits a structured `ORDER_JSON` block. The notebook parses it and appends the order to `orders.csv` (a local stand-in for Google Sheets).

## Run it

1. Open the notebook in Colab (badge above).
2. Add your Gemini API key as a Colab secret named `GOOGLE_API_KEY` or `GEMINI_API_KEY` (or set it as an environment variable when running locally).
3. Run all cells. A scripted demo runs first, then an interactive chat loop.

## Stack

Python, Google Gen AI SDK (Gemini 2.5 Flash, Gemini embeddings), NumPy for the vector search, CSV for order logging.

## Built for

A university course demo, showing how a RAG agent with tool calling could replace a front-desk receptionist.
