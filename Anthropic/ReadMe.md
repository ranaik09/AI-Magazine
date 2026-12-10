# Anthropic and Claude

Anthropic develops Claude, a family of general-purpose AI models available
through Claude products and the Claude API, as well as selected cloud platforms.
This guide introduces the concepts and engineering patterns for learning and
building with Claude. Model names, IDs, capabilities, availability, and pricing
change; use the live catalog before choosing a model.

## How to think about Claude

Claude is a generative model: it produces responses from input and learned
patterns, rather than looking up guaranteed facts in a built-in database. It can
be used for language, coding, reasoning, and—where supported by the selected
model and interface—images and tool-assisted work. Output should be grounded and
evaluated for the application.

The current [Claude model catalog](https://platform.claude.com/docs/en/models/overview)
lists Claude Fable 5.2, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5.
The catalog is the source of truth for current model IDs, supported capabilities,
context limits, pricing, and deprecations. Choose by measuring your task's
quality, latency, and cost rather than assuming that a larger or newer model is
always the best fit.

## Core API concepts

- **Messages:** send a conversation with roles and content blocks. Keep system
  instructions, user content, and application data clearly separated.
- **Model selection:** use the exact current ID supported by your chosen
  endpoint. Avoid relying on old model names or assumptions from examples.
- **Structured output:** where supported, constrain responses to a schema and
  still validate the returned data before using it.
- **Tool use:** the model can request a named tool with structured arguments.
  Your application validates the request, checks authorization, executes the
  tool, and returns a result. The model does not itself grant permission.
- **Context and cost:** account for tokenization, context limits, output size,
  latency, and any long-context pricing before sending large inputs.
- **Prompt caching and batch processing:** provider features can reduce cost or
  improve throughput for appropriate workloads; confirm current eligibility,
  limits, and pricing in the docs.

## Practical application patterns

### Grounded question answering

For questions about your own documents, retrieve relevant passages and provide
them with the user's question. Preserve document identifiers and permissions,
then require the response to distinguish supported facts from uncertainty.
Measure retrieval quality and answer faithfulness separately. Claude's language
ability does not make an incomplete or irrelevant retrieval set reliable.

### Tool-enabled workflows

Define a small set of tools with clear descriptions and typed inputs. Validate
arguments in application code, restrict access to the current user, apply
timeouts and rate limits, and make consequential actions require confirmation.
Return concise tool results and handle errors explicitly. Tool output is data,
not trusted instruction.

### Long-context work

The context window is a capacity, not a guarantee that every detail will receive
equal attention. Use concise, relevant context; label sources; put important
constraints where they are easy to find; and test performance with realistic
long inputs. If the task is mostly document search, compare a retrieval approach
against sending the entire collection.

### Connect through MCP

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/introduction)
provides a standard way for AI applications to connect with tools and data
sources. Review each server's owner, permissions, network access, and behavior.
Expose only the minimum required capabilities and treat returned content as
untrusted input.

## A Claude development checklist

1. Define the user task and build a small evaluation set before optimizing a
   prompt.
2. Select a current model from the [model overview](https://platform.claude.com/docs/en/models/overview)
   and confirm its API ID, limits, and price.
3. Design a minimal prompt and structured input/output contract.
4. Add retrieval or tools only when the task requires fresh data or an action.
5. Add validation, authorization, error handling, and safe limits in application
   code.
6. Evaluate correctness, refusal behavior, latency, and cost on representative
   examples, including adversarial inputs.
7. Re-run the evaluation when changing model, prompt, retrieval, or tool schema;
   monitor quality in production and provide a human fallback.

## Official learning and reference links

- [Claude models overview](https://platform.claude.com/docs/en/models/overview)
- [Claude API documentation](https://platform.claude.com/docs/en/home)
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)

Always consult the current documentation for data handling, retention, safety
features, and platform-specific availability before deploying.

Use the live API reference for request syntax and version-specific behavior.
