### Hi, I'm Ronish 

CS senior at **San Francisco Bay University** (graduating Dec 2026). I build **AI applications that do real work**: LLM agents, retrieval (RAG) and tool-calling systems, and the evals that prove they're reliable.

I'm looking for **Forward Deployed Engineer · Solutions Engineer · Applied AI** roles, where the job is to take a customer's messy problem and ship something that works.

---

#### Flagship: [JUTTI.AI](https://github.com/sushanthum616/Jutti.ai) · team capstone, expo Dec 5, 2026

*"Your POS shows the numbers. JUTTI.AI tells you why they moved."* Restaurant managers ask about sales, stock, forecasts or house policy in plain English; a **local LLM** (qwen3.5:9b on Ollama) picks the right lookup, the restaurant's own data supplies every number, and every answer links to its source.

**I owned the whole AI layer** (plus the product design). The design decisions I'm proudest of:

- **Model routing by measured need, not by habit.** Local 9B by default (private, free per question, works offline). It also *beat* the cloud model on tool routing, 181/183 vs. 173/183. The cloud model (OpenAI) is used only where an eval showed a real gap: drafting review replies, 6/6 vs. 3/6. Invoice photos never leave the building. Every answer is labelled with the model that wrote it.
- **Failover that degrades gracefully.** On a timeout or connection error, `ModelFailover` switches to the cloud, skips the local model for a 60 s cooldown, then retries, and the UI shows an amber "cloud" label.
- **Skills with progressive disclosure.** The prompt lists only skill names; the agent calls `load_skill` to pull in full steps and unlock extra tools for that question only, enforced in the graph at run time. That kept the prompt short enough for a 9B model and took multi-step tasks from **3/12 to 11/12**.
- **Evals decide, not vibes.** 189/192 correct tool calls (held-out 23/24); 9B over 3B 100/102 vs. 93/102; a grader that fails any answer whose money amounts aren't in a tool result.
- **Guardrails in code, not prompts.** "A prompt is a request; code is a guarantee": SSRF checks, rate limits, a filter for prices no tool returned, and nothing written to stock without manager approval.
- LangGraph agent · 14 tools · RAG (BM25) over policy docs · streaming FastAPI · invoice photo → stock (54/54 lines) · 917 agent tests in CI

#### [MiniLang](https://github.com/ronish645/minilang-compiler) · [Live demo →](https://ronish645.github.io/minilang-compiler/) · [REST API →](https://minilang-api.onrender.com/docs)

Can an LLM learn a programming language it has never seen? I wrote a compiler from scratch in Python (lexer → parser → type checker → three-address code → sandboxed interpreter) and turned it into an **uncontaminated LLM benchmark**: Claude, GPT and a local Qwen model learn it from the spec and debug through a compiler-as-tool agent loop, across 890 graded runs. Ships an MCP server and a hardened FastAPI service on Render.

#### [Job-Prep Copilot](https://github.com/ronish645/job-prep-copilot)

RAG research assistant: company docs in, cited answers out. Built by hand first, then with LangChain. Structure-aware chunking raised MRR from 0.66 to 0.93.

#### [BayAir: Bay Area Pollution & Asthma](https://github.com/ronish645/bay-area-data-projects) · [Live demo →](https://ronish645.github.io/bay-area-data-projects/)

An interactive study of 1,581 census tracts across nine Bay Area counties: maps, county comparisons, and ML models validated on held-out counties with 5 km spatial buffers to prevent data leakage. Finding: socioeconomic factors predict asthma ER visits better than pollution alone (MAE 25.1 vs. 28.0).

#### More

- **Yaadon** (private client work): full-stack storefront for a small business: auth, inventory, Stripe Checkout, security review. Demo on request.

#### Toolbox

`Python` · `GenAI` · `LLM Evals` · `LangGraph` · `Ollama` · `RAG` · `MCP` · `Claude / OpenAI APIs` · `FastAPI` · `PostgreSQL` · `React + TypeScript` · `pytest` · `Playwright` · `Docker` · `GitHub Actions`

---

[LinkedIn](https://www.linkedin.com/in/ronish-shrestha-b24884260/) · ronishxtha04@gmail.com
