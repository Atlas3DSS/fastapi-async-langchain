# fastapi-async-langchain

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **No Atlas3DSS authorship or verification:** `Atlas3DSS/fastapi-async-langchain` is a fork of [`ajndkr/lanarky`](https://github.com/ajndkr/lanarky) (formerly `ajndkr/fastapi-async-langchain`), authored by Ajinkya Indulkar. All non-README code/assets match upstream commit `07cb84a5c0c186d810171c8cd1b635920621ce25` (`0` non-README code commits ahead of `07cb84a5c0c186d810171c8cd1b635920621ce25`); the sole Atlas3DSS addition is this README-only epistemic header. Atlas3DSS has not audited, reproduced, or executed upstream installation, runtime, streaming, or security claims (`0` GitHub Actions runs on this fork).
- **Stale snapshot of a deprecated upstream:** This fork captures the `2023-05-03` tree (`07cb84a5c0c186d810171c8cd1b635920621ce25`), `140` commits behind upstream `main` (`43375b45f4e17cc0bd75752f2ef6b45829864cee`). Upstream `ajndkr/lanarky` is archived on GitHub (last pushed `2024-07-06`, described as `[deprecated]`). We cannot say this code builds, installs, or runs under current Python, FastAPI, Pydantic, LangChain, OpenAI, or Gradio releases.
- **No production-readiness guarantee:** We cannot say this library is production-ready, thread/concurrency-safe, or secure. The repository contains no automated unit or integration test suite (`tests/` is absent; `.github/workflows/code-check.yaml` runs only `pre-commit` formatting and lint hooks), no load or latency benchmarks, and no authentication, rate limiting, or backpressure controls.
- **Known legacy-API and operational boundaries:** `pyproject.toml` targets version `0.4.1` with `python = "^3.9"`, `fastapi = "^0.95.1"`, and `langchain = "^0.0.157"`. The source uses 2023-era interfaces (`pydantic.BaseSettings`, Pydantic v1 `.dict()` / `class Config`, `langchain` `0.0.x` imports, Gradio v3 `.style(...)`, and deprecated `abc.abstractstaticmethod`), while both `examples/*/requirements.txt` files leave dependencies unpinned. `BaseLangchainStreamingResponse.stream_response` catches bare `Exception` and streams raw `str(e)` after HTTP response headers are sent, and `examples/retrieval_qa_w_sources/app.py` deserializes a committed `3,233,229`-byte Python pickle (`examples/retrieval_qa_w_sources/vector_stores/langchain-python.pkl`) via `FAISS.load_local(...)` whose contents Atlas3DSS has not audited.

## What We Can Falsify

| # | Falsifiable Statement | Binary Kill Condition | Status |
|---|---|---|---|
| F1 | All non-README code/assets match upstream `ajndkr/lanarky` commit `07cb84a5c0c186d810171c8cd1b635920621ce25` (`0` non-README code commits ahead of `07cb84a5c0c186d810171c8cd1b635920621ce25`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff 07cb84a5c0c186d810171c8cd1b635920621ce25 HEAD -- . ':!README.md'` produces non-empty output. | `not yet falsified` |
| F2 | Upstream `ajndkr/lanarky` is archived on GitHub (last pushed `2024-07-06`), and this fork's code base (`07cb84a5c0c186d810171c8cd1b635920621ce25`) is `140` commits behind upstream `main` (`43375b45f4e17cc0bd75752f2ef6b45829864cee`). | GitHub API reports `ajndkr/lanarky` unarchived, or `merge_base_commit.sha` / `behind_by` relative to `43375b45f4e17cc0bd75752f2ef6b45829864cee` differs from `07cb84a5c0c186d810171c8cd1b635920621ce25` / `140`. | `not yet falsified` |
| F3 | `pyproject.toml` declares package `fastapi-async-langchain` version `0.4.1` with dependencies `python = "^3.9"`, `fastapi = "^0.95.1"`, and `langchain = "^0.0.157"`, and `fastapi_async_langchain/` exports `LLMChainStreamingResponse`, `RetrievalQAStreamingResponse`, `LLMChainWebsocketConnection`, `RetrievalQAWebsocketConnection`, async callback classes, and `mount_gradio_app`. | Any of those metadata fields or exported symbols is absent from `pyproject.toml` or `fastapi_async_langchain/` at `HEAD`. | `not yet falsified` |
| F4 | The repository contains zero automated test files (`tests/` absent), and `.github/workflows/code-check.yaml` executes only `pre-commit run --all` (`pre-commit-hooks`, `black`, `ruff`, `isort`, `prettier`). | Any `tests/` directory, `test_*.py`/`*_test.py` file, or test-runner invocation (`pytest`/`unittest`) exists in the tree, `.github/workflows/`, or `.pre-commit-config.yaml`. | `not yet falsified` |
| F5 | Upstream's `"production-ready"` tagline and `CONTRIBUTING.md` reference to `"tests"` are backed by automated test suites, benchmarks, or reliability/security verification artifacts inside this repository. | Repository inspection finds zero test files, zero CI test-execution steps, zero benchmarks, raw `str(e)` streaming on failure, and an unaudited pickle asset (`langchain-python.pkl`). | `falsified` |
| F6 | `pip install fastapi-async-langchain` and the demo apps (`examples/conversation_chain/app.py`, `examples/retrieval_qa_w_sources/app.py`) install cleanly, import without error, and stream tokens over HTTP (`/chat`) and WebSocket (`/ws`) against a live `OPENAI_API_KEY`. | Installation, module import, or end-to-end `/chat` or `/ws` streaming fails in a clean environment. | `untested` |

## What We Cannot Falsify

The following are chosen human, licensing, and repository-stewardship commitments with zero weight inside formal or empirical verdicts:

- Keeping `Atlas3DSS/fastapi-async-langchain` as a frozen historical fork of `ajndkr/lanarky` at `07cb84a5c0c186d810171c8cd1b635920621ce25` rather than archiving, deleting, or porting it to modern FastAPI/Pydantic v2/LangChain APIs.
- Retaining the upstream MIT License (`Copyright (c) 2023 Ajinkya Indulkar`) in [`LICENSE`](./LICENSE) and preserving the verbatim upstream README below for provenance and attribution.
- Upstream design choices: wrapping LangChain `LLMChain` and `BaseRetrievalQA` callbacks inside Starlette/FastAPI `StreamingResponse` and WebSocket handlers, using Poetry, and bundling an optional Gradio prototyping UI.

---

> **Upstream Documentation (Verbatim):** Everything below this line is the verbatim upstream `README.md` from [`ajndkr/lanarky`](https://github.com/ajndkr/lanarky) (formerly `ajndkr/fastapi-async-langchain`) at commit `07cb84a5c0c186d810171c8cd1b635920621ce25` (MIT License, Copyright (c) 2023 Ajinkya Indulkar).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/ajndkr/fastapi-async-langchain/blob/main/LICENSE)
[![PyPI version](https://badge.fury.io/py/fastapi-async-langchain.svg)](https://pypi.org/project/fastapi-async-langchain/)

Ship production-ready [LangChain](https://github.com/hwchase17/langchain) projects with [FastAPI](https://github.com/tiangolo/fastapi).

## :rocket: Features

- supports token streaming over HTTP and Websocket
- supports multiple langchain `Chain` types (ongoing...)
- simple gradio chatbot UI for fast prototyping

## 💾 Installation

The library is available on PyPI and can be installed via `pip`.

```bash
pip install fastapi-async-langchain
```

## 🎯 Demo Examples

See [`examples/`](examples/README.md) for list of available demo examples.

![demo](assets/demo.gif)

## 🤝 Contributing

[![Code check](https://github.com/ajndkr/fastapi-async-langchain/actions/workflows/code-check.yaml/badge.svg)](https://github.com/ajndkr/fastapi-async-langchain/actions/workflows/code-check.yaml)
[![Publish](https://github.com/ajndkr/fastapi-async-langchain/actions/workflows/publish.yaml/badge.svg)](https://github.com/ajndkr/fastapi-async-langchain/actions/workflows/publish.yaml)

Contributions are more than welcome! If you have an idea for a new feature or want to help improve fastapi-async-langchain, please create an issue or submit a pull request
on [GitHub](https://github.com/ajndkr/fastapi-async-langchain).

See [CONTRIBUTING.md](./CONTRIBUTING.md) for more information.

## ⚖️ License

The library is released under the [MIT License](https://github.com/ajndkr/fastapi-async-langchain/blob/main/LICENSE).
