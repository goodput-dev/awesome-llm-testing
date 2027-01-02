# Awesome LLM Testing

A curated list of open source tools for testing LLM applications: evaluation frameworks, benchmark harnesses, mock and simulated providers, record-and-replay, load testing and red teaming.

Software that calls a large language model is hard to test in the usual way. The same prompt can give a different answer each time, real API calls cost money and need network access, and the failures that matter most in production (a slow first token, a rate limit, a provider outage, a confidently wrong answer) rarely show up on a developer's laptop. Testing such software takes several kinds of tool. **Evaluation frameworks** score the quality of answers against test cases, often in CI. **Benchmark harnesses** run standard test sets to compare models. **Mock and simulated providers** stand in for a real model API so that tests are free, offline and repeatable, and can reproduce errors on purpose. **Record-and-replay** tools capture real API traffic once and play it back in later test runs. **Load-testing** tools measure throughput and latency of an inference server under realistic traffic, and **red-teaming** tools probe for prompt injection, jailbreaks and other security failures. This list collects open projects in each of those areas.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Evaluation frameworks](#evaluation-frameworks)
- [Model benchmark harnesses](#model-benchmark-harnesses)
- [Agent benchmarks and simulated users](#agent-benchmarks-and-simulated-users)
- [Mock and simulated providers](#mock-and-simulated-providers)
- [Record, replay and HTTP mocking](#record-replay-and-http-mocking)
- [Load and performance testing](#load-and-performance-testing)
- [Red teaming and security testing](#red-teaming-and-security-testing)
- [Related lists](#related-lists)

## Evaluation frameworks

- [agentest](https://github.com/srpadmanabhuni/agentest) - Pytest plugin for checking recorded agent traces and tool calls offline.
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style framework for unit testing LLM outputs with metrics such as answer relevancy, faithfulness and hallucination.
- [Evalkeeper](https://github.com/seanhudson/evalkeeper) - TypeScript eval harness that compares models on a person-confirmed answer key, with a weekly drift check.
- [Evidently](https://github.com/evidentlyai/evidently) - Framework for evaluating, testing and monitoring ML and LLM systems, with built-in metrics and test suites.
- [Inspect](https://github.com/UKGovernmentBEIS/inspect_ai) - Framework from the UK AI Security Institute for writing and running LLM evaluations, including agentic and tool-using tasks.
- [NeoMundi Integrations](https://github.com/neomundi-io/neomundi-integrations) - Connectors and examples for measuring application and agent outputs, with live measurements requiring the NeoMundi API.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Command-line tool and library for testing prompts, agents and RAG pipelines with assertions, model comparisons and red teaming.
- [Ragas](https://github.com/vibrantlabsai/ragas) - Library for evaluating retrieval-augmented generation and other LLM applications with reference-free and reference-based metrics.
- [serum](https://github.com/agentskillspro/serum) - Command-line tool that ranks models on domain test batteries and fails CI on behaviour regressions (maintained by the list authors' affiliates).
- [TruLens](https://github.com/truera/trulens) - Library for evaluating and tracking LLM experiments and agents with feedback functions on traces.

## Model benchmark harnesses

- [Arena-Hard-Auto](https://github.com/Arena-OSS/arena-hard-auto) - Automatic benchmark that uses an LLM judge on hard, real user prompts to approximate human preference rankings.
- [HELM](https://github.com/stanford-crfm/helm) - Stanford framework for holistic, reproducible evaluation of language models across many scenarios and metrics.
- [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - Framework for few-shot evaluation of language models on hundreds of standard benchmarks.
- [Lighteval](https://github.com/huggingface/lighteval) - Hugging Face toolkit for evaluating LLMs across several inference back ends.
- [LMMs-Eval](https://github.com/EvolvingLMMs-Lab/lmms-eval) - Evaluation toolkit for multimodal models across text, image, video and audio tasks.
- [OpenAI Evals](https://github.com/openai/evals) - Framework and registry of benchmarks for evaluating LLMs and systems built on them.
- [OpenCompass](https://github.com/open-compass/opencompass) - Evaluation platform that runs many models across more than a hundred datasets.

## Agent benchmarks and simulated users

- [AgentBench](https://github.com/THUDM/AgentBench) - Benchmark that evaluates LLMs as agents across environments such as operating systems, databases and web shopping.
- [Gorilla](https://github.com/ShishirPatil/gorilla) - Project for training and evaluating LLMs on function calls, home of the Berkeley Function Calling Leaderboard.
- [OpsGym](https://github.com/skelf-labs/opsgym) - Procedurally generated operations-research tasks with solver-checked verifiers, for evaluating reasoning and agentic models (maintained by the list authors' affiliates).
- [Scenario](https://github.com/langwatch/scenario) - Testing library that runs an agent against a simulated user and a judge to check multi-turn behaviour.
- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Benchmark that tests whether models can resolve real GitHub issues by producing patches that pass the project's tests.
- [tau2-bench](https://github.com/sierra-research/tau2-bench) - Benchmark of tool-using agents talking to a simulated user in customer-service domains.
- [WebArena](https://github.com/web-arena-x/webarena) - Self-hosted, realistic web environment for evaluating autonomous web agents.

## Mock and simulated providers

- [llm-d inference simulator](https://github.com/llm-d/llm-d-inference-sim) - Lightweight simulator that mimics a vLLM server's API and timing without GPUs or real models.
- [llm-mock](https://github.com/piyook/llm-mock) - Local mock LLM API server with OpenAI-, Claude- and Gemini-compatible endpoints for development and tests.
- [mock-llm](https://github.com/dwmkerr/mock-llm) - Configurable mock server for OpenAI completions and responses, MCP and A2A, for testing scenarios and failures.
- [simllm](https://github.com/goodput-dev/simllm) - Synthetic upstream LLM provider that speaks several providers' wire formats with realistic streaming, latency, rate limits and errors, fully offline (maintained by the list authors).
- [Toxiproxy](https://github.com/Shopify/toxiproxy) - TCP proxy that injects latency, timeouts and dropped connections, used to test how clients handle a failing upstream.
- [Vidur](https://github.com/microsoft/vidur) - Simulator for LLM inference systems that estimates latency and throughput of serving configurations without running them.

## Record, replay and HTTP mocking

- [Mock Service Worker](https://github.com/mswjs/msw) - API mocking library for JavaScript that intercepts requests, used to stub LLM API calls in tests.
- [pytest-httpx](https://github.com/Colin-b/pytest_httpx) - Pytest fixture for mocking HTTPX, the HTTP client used by the OpenAI and Anthropic Python SDKs.
- [pytest-recording](https://github.com/kiwicom/pytest-recording) - Pytest plugin built on VCR.py that records HTTP traffic once and replays it in later runs.
- [VCR.py](https://github.com/kevin1024/vcrpy) - Records HTTP interactions to cassette files and replays them, so tests that call model APIs run offline and repeatably.
- [WireMock](https://github.com/wiremock/wiremock) - HTTP mock server that can stub, record and replay any API, including LLM provider endpoints.

## Load and performance testing

- [AIPerf](https://github.com/ai-dynamo/aiperf) - Benchmarking tool that measures throughput, time to first token and inter-token latency of generative AI inference servers.
- [GuideLLM](https://github.com/vllm-project/guidellm) - Tool for load testing LLM deployments with realistic traffic to size hardware and check latency targets.
- [Inference Benchmarker](https://github.com/huggingface/inference-benchmarker) - Hugging Face tool for benchmarking LLM inference servers under different load profiles.
- [k6](https://github.com/grafana/k6) - Load-testing tool scripted in JavaScript, usable for HTTP and streaming LLM endpoints.
- [Locust](https://github.com/locustio/locust) - Load-testing tool where user behaviour is written in plain Python, usable for LLM API endpoints.
- [MLPerf Inference](https://github.com/mlcommons/inference) - Reference implementations of the MLPerf inference benchmarks, including LLM workloads.

## Red teaming and security testing

- [garak](https://github.com/NVIDIA/garak) - LLM vulnerability scanner that probes models for prompt injection, jailbreaks, data leakage and other failures.
- [PurpleLlama](https://github.com/meta-llama/PurpleLlama) - Meta tools for assessing and improving LLM security, including the CyberSecEval benchmarks.
- [PyRIT](https://github.com/microsoft/PyRIT) - Microsoft framework for automated red teaming of generative AI systems.

## Related lists

- [Awesome LLM Eval](https://github.com/onejune2018/Awesome-LLM-Eval) - Tools, benchmarks, leaderboards and papers for evaluating base models.
- [Awesome LLMOps](https://github.com/tensorchord/Awesome-LLMOps) - Broad list of tools for building and running LLM applications.
- [Awesome LLMOps (InftyAI)](https://github.com/InftyAI/Awesome-LLMOps) - List of LLMOps tools, including evaluation, serving and observability.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by goodput-dev, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
