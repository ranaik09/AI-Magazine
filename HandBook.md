# AI Handbook

A practical map for learning artificial intelligence, choosing tools, and building
useful systems. Start with the concepts, follow the provider guides when you need
platform-specific details, and use the live documentation links for information
that changes frequently.

## Quick links

- [GitHub Copilot](./GitHub%20Copilot/ReadMe.md) — AI assistance for understanding,
  writing, and maintaining software.
- [Anthropic and Claude](./Anthropic/ReadMe.md) — Claude models, the API, tool use,
  and production patterns.
- [OpenAI](./OpenAI/ReadMe.md) — OpenAI models, APIs, tools, and application patterns.
- [NVIDIA AI](./NVDIA/ReadMe.md) — GPU-accelerated development, model deployment,
  and NVIDIA's AI software stack.
- [NVIDIA model guide](./NVDIA/Models/ReadMe.md) — how to discover and evaluate
  models in NVIDIA's catalog.
- [Repository overview](./README.md) — the purpose and current organization of
  this repository.

## A learning path from foundations to production

### 1. Learn the foundations

Begin with [Google's Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
for supervised learning, data, loss, and evaluation. Then use the
[Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1)
for transformers, tokenizers, datasets, and fine-tuning concepts. The
[Attention Is All You Need paper](https://arxiv.org/abs/1706.03762) is a useful
primary source once the basic vocabulary is familiar.

Core ideas to be able to explain:

- **AI, machine learning, and deep learning:** AI is the broad goal of making
  systems perform tasks associated with intelligence. Machine learning learns
  patterns from examples; deep learning uses multi-layer neural networks.
- **Training and inference:** training adjusts model parameters using data and
  an objective; inference uses the resulting model to produce an output for an
  input. Most application developers consume models at inference time.
- **Foundation model and LLM:** a foundation model is trained broadly and adapted
  to many tasks. A large language model (LLM) predicts and generates token
  sequences; it is not a database or a guaranteed source of truth.
- **Token:** a unit used by a model's tokenizer. Tokens are not exactly words,
  and input and output token counts affect context limits, latency, and cost.
- **Context window:** the working input and output capacity of a model request.
  A larger window does not guarantee that every detail in it will be used well.
- **Embedding:** a numeric representation that can make semantic comparison and
  retrieval possible. Embeddings support search; by themselves they do not
  generate a grounded answer.
- **Multimodal model:** a model that can process or generate more than one type
  of content, such as text, images, audio, or video. Supported modalities differ
  by model and interface.

### 2. Learn to direct models

Write prompts as clear task specifications. Include the goal, relevant context,
constraints, expected output format, and examples when they help. Keep trusted
instructions separate from untrusted input. Ask for citations or source references
when factual grounding matters, then verify them.

Treat prompting as one part of **context engineering**: select the right model,
instructions, conversation history, retrieved documents, and tools for the task.
Use structured output schemas when software must consume a predictable response.
Do not assume that a longer prompt or a more elaborate chain of instructions will
make an answer correct.

### 3. Learn the main application patterns

- **Retrieval-augmented generation (RAG):** retrieve relevant, permission-checked
  source material at request time and provide it to a model. RAG can improve
  freshness and traceability; it does not eliminate retrieval errors or
  hallucinations.
- **Tool or function calling:** the model proposes a structured call; application
  code validates it, applies authorization and limits, executes it, and returns
  the result. A model suggestion is not permission to perform an action.
- **Agents:** software that uses a model in a loop to plan or select actions,
  observe results, and continue toward a goal. Prefer bounded tasks, explicit
  stop conditions, and human approval for consequential actions.
- **Fine-tuning:** further training a model on examples for a target behavior or
  task. It is not a substitute for live facts, access control, or evaluation.
- **Model Context Protocol (MCP):** an open protocol for connecting AI
  applications to external tools and data sources. Treat every connected server
  and returned result according to its permissions and trust level.
- **Multimodal AI:** applications that work with images, audio, video, or other
  media as well as text. Validate inputs, output quality, latency, and privacy
  for each modality.

### 4. Build and improve a real application

Use this repeatable loop:

1. Define one user problem and measurable success criteria.
2. Create a non-AI baseline; use AI only where it improves the outcome.
3. Choose a model and interface based on quality, latency, cost, modalities,
   license, privacy, and deployment needs—not model name alone.
4. Define input/output schemas, error handling, access controls, and safe limits.
5. Build a representative evaluation set, including difficult and unsafe cases.
6. Compare the baseline and model, inspect failures, and repeat evaluations after
   prompt, model, or data changes.
7. Release gradually. Monitor quality, latency, cost, safety, and user feedback;
   provide a fallback and a way to report problems.

Useful production topics include evaluation and observability, prompt and model
versioning, caching, rate limits, privacy and retention, security review,
accessibility, incident response, and human escalation. Benchmark with your own
task data: a public benchmark score is not a guarantee of application quality.

## Choose a learning route

- **AI-assisted software development:** start with [GitHub Copilot](./GitHub%20Copilot/ReadMe.md),
  then practice reviewing generated code and tests.
- **Hosted model APIs:** compare the [OpenAI](./OpenAI/ReadMe.md) and
  [Anthropic](./Anthropic/ReadMe.md) guides; build a small, evaluated application
  before adding tools or an agent loop.
- **Self-hosting and accelerated inference:** read the
  [NVIDIA guide](./NVDIA/ReadMe.md) and [model guide](./NVDIA/Models/ReadMe.md);
  first estimate hardware, memory, throughput, and operational requirements.
- **Research and fundamentals:** work through the foundational courses above,
  read papers alongside implementations, and reproduce a small result with
  documented data and evaluation.

## Current technology links

Model names, capabilities, prices, limits, and product availability change often.
This snapshot was checked on **2026-12-10**; always follow the linked live source
before choosing a model or planning a deployment.

- **OpenAI:** the [model catalog](https://developers.openai.com/api/docs/models)
  currently recommends GPT-6.2 Astra for its hardest reasoning and coding work,
  lists GPT-6.2 Sol as an everyday model, and links to specialized image, speech,
  and other model families.
- **Anthropic:** the [Claude model catalog](https://platform.claude.com/docs/en/models/overview)
  currently lists Claude Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. Consult
  that page for current model IDs, limits, pricing, and platform availability.
- **GitHub Copilot:** the [supported-model list](https://docs.github.com/en/copilot/reference/ai-models/supported-models)
  notes that availability depends on plan and client and can change over time.
- **NVIDIA:** the [AI Enterprise documentation](https://docs.nvidia.com/ai-enterprise/index.html)
  currently highlights Infrastructure 9.1 and Application Production Branch 7.
  Browse [NVIDIA's model and API catalog](https://build.nvidia.com/explore/discover)
  and [NIM documentation](https://docs.nvidia.com/nim/) for current offerings.

## Responsible-use checklist

- Keep API keys, personal data, and confidential source material out of prompts,
  logs, screenshots, and version control unless the service and policy explicitly
  permit their use.
- Treat retrieved pages, files, tool results, and model-generated code as
  untrusted until checked. Defend against prompt injection and unsafe tool use.
- Require human review for security-sensitive changes, financial or legal
  decisions, health-related advice, and actions that affect people or production.
- Check data rights, model and dataset licenses, privacy obligations, and
  provider retention settings before shipping.
- Be transparent about important AI use, make failures recoverable, and give
  users an appropriate route to a person.

## Keep this handbook current

For fast-changing details, update links rather than copying long model tables
into this guide. When adding a technology or project, record its intended use,
prerequisites, official documentation, evaluation approach, known limitations,
and the date its version-sensitive claims were checked.
