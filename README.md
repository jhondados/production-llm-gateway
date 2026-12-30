# LLM Gateway Study

The first part of an LLM gateway: a semantic cache that reuses an answer when a new question is very similar to an earlier one.

> **Status:** study project. It does not come from client work, and it has no production results.

**[LLM router and gateway](https://jhondados.github.io/portfolio/demos/llm-router-gateway/)**

The demo runs in the browser. It is a separate implementation in the portfolio repository, with its own method and limits.

## What is in the repository

- `gateway/router.py`: the request format, a price table by model and the cache with Redis and sentence embeddings.

## Known limits

- The API has no routes and does not call any model provider yet.
- Routing, rate limits and fallback are not implemented.
- The cache compares at most 100 stored questions and lists all keys in Redis, which does not suit large volumes.
- The prices are fixed in the code and may be out of date.
- Savings and latency were not measured.
- There are no automated tests.

## License

[MIT](LICENSE)

---

Jhon Martinez · [LinkedIn](https://www.linkedin.com/in/jhon-e-martinez/) · [Portfolio](https://jhondados.github.io/portfolio/)
