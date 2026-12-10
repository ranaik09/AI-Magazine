# OpenAI

OpenAI provides AI models and APIs for building applications that work with
language, code, images, audio, and other supported modalities. Product and model
capabilities vary by interface, model, account, and availability. Use the live
documentation linked below for current names, limits, pricing, and supported
features.

## Model families and selection

The [OpenAI model catalog](https://developers.openai.com/api/docs/models) is the
authoritative source for current models. As checked on **2026-12-10**, it
recommends GPT-6.2 Astra for the hardest reasoning and coding work, GPT-6.2 Sol
for everyday work, and GPT-6 Luna for cost-sensitive high-volume work; it also
lists specialized image, speech, transcription, and realtime models. Treat this
as a dated snapshot, not a permanent recommendation.

Choose a model by running your own representative evaluation. Consider:

- task quality and failure types;
- input and output modalities;
- supported tools and structured-output behavior;
- context and output limits;
- response latency and throughput;
- input/output pricing and expected volume;
- data handling, retention, and deployment requirements.

A model's benchmark score or advertised capability does not establish that it
will be accurate for your application.

## The Responses API and application building blocks

The [Responses API](https://developers.openai.com/api/docs/api-reference/responses)
is the documented API for generating responses. Its available capabilities
depend on the model and configuration. Common building blocks include:

- **Text and multimodal input:** provide supported content such as text and
  images; audio, video, and real-time use cases have their own model and API
  requirements.
- **Structured outputs:** constrain a response to a machine-readable schema,
  then validate it and handle refusal, truncation, and errors.
- **Function calling and tools:** let a model request application-defined work.
  Your service must authorize, validate, and execute calls; never treat a tool
  request as proof that an action is safe.
- **File search and retrieval:** make selected documents available to a model
  when answers need to draw on a private or changing knowledge base. Maintain
  access control and source references.
- **Agents and orchestration:** combine model responses, tools, and application
  logic in a bounded workflow. Add explicit approval and stop conditions for
  actions with real-world effects.
- **Image and speech generation:** use modality-specific models and endpoints,
  and test quality, consent, and latency for the intended use.

## A safe implementation workflow

1. State the task in user terms and define what a correct result looks like.
2. Choose a baseline and create a small, representative evaluation dataset.
3. Select a current model and API after checking the [model catalog](https://developers.openai.com/api/docs/models).
4. Start with a simple request; add structured output, retrieval, or tools only
   when they solve a demonstrated requirement.
5. Keep secrets server-side. Validate inputs and outputs, enforce user-level
   authorization, and apply timeouts, rate limits, and budgets.
6. Test normal, ambiguous, adversarial, and failure cases. Treat model output,
   retrieved content, and tool arguments as untrusted.
7. Monitor quality, latency, errors, and cost. Version prompts and evaluation
   cases, and re-run evaluations when changing a model or workflow.

## Important production topics

- **Evaluation:** score task success and critical failure modes with human
  review where appropriate. Compare model and prompt changes against a stable
  baseline.
- **Grounding:** use trusted sources and citations for factual questions; test
  retrieval and answer quality separately.
- **Privacy and data controls:** check the current [data-use documentation](https://developers.openai.com/api/docs/guides/your-data),
  retention options, and applicable organization policies before sending
  sensitive material.
- **Security:** protect credentials, constrain tools, defend against prompt
  injection, and require human confirmation for consequential actions.
- **Cost and reliability:** estimate token and tool usage, set budgets, handle
  rate limits and transient errors, and provide a useful fallback.

## Official references

- [OpenAI API documentation](https://developers.openai.com/api/docs)
- [Models](https://developers.openai.com/api/docs/models)
- [Model selection guide](https://developers.openai.com/api/docs/guides/model-selection)
- [Tools](https://developers.openai.com/api/docs/guides/tools)
- [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- [Agents](https://developers.openai.com/api/docs/guides/agents)
- [Evaluation](https://developers.openai.com/api/docs/guides/evals)
- [Data use and controls](https://developers.openai.com/api/docs/guides/your-data)

Check those references before implementation: APIs, model availability, pricing,
and limits are version-sensitive and may change after this guide was written.

Use the live API reference for request syntax and version-specific behavior.
