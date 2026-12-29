### Miguel López Ferreiro

**AI Engineer · I build AI agents and MCP servers for finance · Madrid**

BSc Computer Engineering (UPM).

**Experience**

- **Now:** building AI agents for finance.
- **Deloitte:** AI agents and MCP servers for enterprise finance applications.
- **Accenture:** MLOps on a data and AI platform for a bank.

**How I build:** every number is computed in code, every claim links to its source, and the system says what it could
not check.

**Some cool projects done lately**

- **[morning-signal](https://github.com/Miguellf02/morning-signal)**: daily AI briefing agent. Every morning it picks
  the one AI story most relevant to a private reader profile and emails it before 08:00, for €0 on GitHub Actions and
  Claude subscription auth (not the paid API). Collection, dedupe and scheduling are plain Python; Claude only ranks and
  writes, against a Pydantic v2 schema with one retry, and must pick a URL it was given. Public repo, private profile:
  the profile is a secret and a PII check runs in CI.
- **[agents-with-taste](https://github.com/Miguellf02/agents-with-taste)**: due-diligence agent built at the AI Agents
  Berlin hackathon. Takes a software vendor's URL and returns a Green / Yellow / Red verdict on the product and the
  company. Deterministic signals (domain registry, web archive, exploited CVEs, breaches) plus web search; Claude judges
  but never writes a URL, quotes are verified against their source, and the final label is set in Python. 333 passing
  offline tests, local web UI. Built with Pablo Crespo Vallina and Daniel Serrano García.
- **[training-agent-mcp](https://github.com/Miguellf02/training-agent-mcp)**: read-only MCP server with two agents
  (Haiku extracts, Sonnet plans) that review a training week and plan the next one. All arithmetic in code, field-based
  evals with measured cost, Logfire traces with no content by default, mypy strict.
- **[rag-from-scratch](https://github.com/Miguellf02/rag-from-scratch)**: RAG in one commented Python file on local
  Ollama models, numpy retrieval, no framework. Shows where retrieval fails, not only where it works.

**Stack**

Python · Pydantic v2 · MCP · PydanticAI · FastAPI · pytest · AWS

[LinkedIn](https://www.linkedin.com/in/miguel-lopez-ferreiro/) · [miguellf02@gmail.com](mailto:miguellf02@gmail.com)
