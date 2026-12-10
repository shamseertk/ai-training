# AI Training Notebooks

This repository contains notebooks covering data exploration, APIs, model validation, OpenAI chat completions, and document embeddings.

## Notebooks

- [ai-chapterone.ipynb](./ai-chapterone.ipynb) — explores a customer-review dataset and its structure.
- [ai-fastapi.ipynb](./ai-fastapi.ipynb) — builds and tests a FastAPI sentiment-analysis service.
- [ai-google-adk-calc-agent-langgraph.ipynb](./ai-google-adk-calc-agent-langgraph.ipynb) — builds a LangGraph calculator agent that uses Gemini function-calling tools.
- [ai-googleadk-agent-framework.ipynb](./ai-googleadk-agent-framework.ipynb) — runs a Microsoft Agent Framework soccer-coach agent using Gemini through Google's OpenAI-compatible chat-completions endpoint.
- [ai-marketing-openai-langchain.ipynb](./ai-marketing-openai-langchain.ipynb) — calls OpenAI chat completions for marketing-related prompts and loads the API key from the environment.
- [ai-pydantic.ipynb](./ai-pydantic.ipynb) — validates review and sentiment request/response data with Pydantic models.
- [ai-text-generation-pipeline.ipynb](./ai-text-generation-pipeline.ipynb) — loads and chunks text/PDF documents, then creates embeddings with Hugging Face or OpenAI.

## Gemini Agent Framework notebook

Set `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) in the environment before running `ai-googleadk-agent-framework.ipynb`. It uses `OpenAIChatCompletionClient` with Google's `https://generativelanguage.googleapis.com/v1beta/openai/` endpoint and the configured Gemini model. Use the chat-completions client for this endpoint: `OpenAIChatClient` uses the OpenAI Responses API, which Gemini's OpenAI-compatible endpoint does not expose and returns a 404.

## Gemini LangGraph calculator notebook

Set `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) before running `ai-google-adk-calc-agent-langgraph.ipynb`. It uses `ChatGoogleGenerativeAI` with `vertexai=False` to call the Gemini Developer API directly. The native integration preserves Gemini thought signatures across function-call/tool-result turns; the OpenAI-compatible chat endpoint does not preserve the metadata required by Gemini models for those tool calls. Install the project dependencies with `uv sync` before running the notebook.