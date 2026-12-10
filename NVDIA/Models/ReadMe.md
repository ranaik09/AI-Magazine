# NVIDIA Models: discovery and evaluation

This folder is a guide to discovering and selecting models available through
NVIDIA's ecosystem. NVIDIA publishes its own models and makes community models
available through catalogs and supported deployment paths. The catalog changes
frequently; this page explains how to evaluate a model rather than maintaining a
copy of a version-sensitive model list.

## Start with the live catalogs

- [NVIDIA model and API catalog](https://build.nvidia.com/explore/discover) —
  browse models, APIs, and example workflows.
- [NVIDIA NIM documentation](https://docs.nvidia.com/nim/) — learn about
  deployable inference microservices and supported deployment options.
- [NVIDIA NeMo documentation](https://docs.nvidia.com/nemo-framework/user-guide/latest/overview.html) —
  explore model training, customization, and speech AI resources.
- [NVIDIA AI Enterprise](https://docs.nvidia.com/ai-enterprise/index.html) —
  check enterprise software releases, platform support, and lifecycle details.

As checked on **2026-12-10**, NVIDIA's catalog features Nemotron 3.5 models and
community models including DeepSeek V4.1 Flash. These are examples from a live
catalog, not a recommendation or a stable inventory. Confirm current model
cards, availability, terms, and versions before use.

## Understand what you are comparing

A **model** is the learned component that produces predictions or generated
content. A **model API** is an interface for using a model. An **inference
runtime** executes the model, potentially with hardware-specific optimization.
A **service** packages a runtime and an API for deployment. Products with a
similar name may differ in weights, tuning, quantization, runtime, or license.

Model families can serve different needs: language and code, vision-language,
image and video understanding, speech, physical AI and robotics, or synthetic
data. Check the actual model card rather than inferring capabilities from the
family name.

## Model selection checklist

For each candidate, record:

| What to check | Why it matters |
| --- | --- |
| Intended tasks and model card | Confirms supported uses and known limitations |
| Modality and input/output limits | Determines whether the model accepts the data you have |
| License and acceptable use | Establishes whether your planned use is permitted |
| Quality on your evaluation set | Tests suitability for your users and domain |
| Quantization and runtime | Can change memory needs, throughput, and output quality |
| GPU memory and hardware support | Determines if the model fits the target environment |
| Latency and throughput | Determines whether it meets user and service-level needs |
| Deployment and data handling | Affects privacy, networking, patching, and operations |
| Total cost | Includes hardware, storage, energy, engineering, and support |

Prefer a small evaluation over assumptions based on parameter count or public
leaderboards. Include difficult inputs, representative languages and formats,
and failure cases. Compare quality at the same operating conditions you intend
to deploy.

## Safe experimentation

For a prototype, use approved public or synthetic data, keep credentials outside
the repository, and avoid exposing inference endpoints publicly without
authentication. Test prompt injection and malformed inputs if the model will
consume external content. Restrict any connected tools and keep human approval
for consequential actions.

Record the catalog URL, model identifier, model/runtime version, hardware,
configuration, evaluation data version, measured results, and date checked. This
makes a later model upgrade reproducible and helps identify regressions.

For NVIDIA platform context, see the [NVIDIA AI guide](../ReadMe.md) and the
repository's [AI Handbook](../../HandBook.md).
