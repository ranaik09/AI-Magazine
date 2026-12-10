# NVIDIA AI

NVIDIA's AI ecosystem spans accelerated computing hardware, software for
training and inference, deployable model services, and application blueprints.
It is useful for teams that need GPU-accelerated development, self-managed
inference, model customization, or a supported enterprise deployment. The right
choice depends on workload, available hardware, operational skills, data
requirements, licensing, and budget.

> The repository folder is named `NVDIA` for compatibility with its existing
> path; the company name is NVIDIA.

## Understand the stack

- **GPU and CUDA:** NVIDIA GPUs provide parallel compute. CUDA and its libraries
  are foundational software for GPU-accelerated workloads. Check compatibility
  among GPU hardware, drivers, CUDA, frameworks, and container images.
- **NVIDIA AI Enterprise:** an enterprise software platform that includes
  application and infrastructure components, deployment guidance, and support.
  Its release branches have separate lifecycles; check the current release and
  compatibility matrix before upgrading.
- **NVIDIA NIM:** deployable microservices for serving supported foundation
  models with production-oriented inference runtimes. NIM availability and
  requirements depend on the model, deployment target, and release.
- **NVIDIA NeMo:** tools and frameworks for building, customizing, and deploying
  generative AI, language, multimodal, and speech systems. Individual NeMo
  components have their own documentation and release requirements.
- **NVIDIA AI Blueprints:** sample end-to-end workflows that can help explain
  architectures such as retrieval-augmented generation. A blueprint is a
  starting point, not a production security review.
- **Model catalog:** discover model options and runnable APIs through
  [NVIDIA's catalog](https://build.nvidia.com/explore/discover). Read the model
  card, license, supported hardware, and current deployment instructions before
  adopting one.

## A practical route to a first deployment

1. Describe the workload: model and modality, input size, requests per second,
   latency target, expected concurrency, and acceptable quality.
2. Decide whether a hosted API, a managed service, or self-hosting best meets
   privacy, residency, availability, and operational requirements.
3. For self-hosting, confirm GPU memory, GPU architecture, drivers, container
   runtime, framework versions, and model license.
4. Start from the official model instructions or an appropriate NIM service.
   Record the exact model and software versions used.
5. Benchmark with representative inputs. Measure quality, time to first token,
   end-to-end latency, throughput, memory use, and cost.
6. Harden the service: authenticate clients, restrict network exposure, manage
   secrets, patch images and drivers, set quotas, log safely, and monitor health.
7. Test upgrades in a separate environment and repeat quality and performance
   evaluations before rollout.

## When to explore NVIDIA

- You need accelerated inference or model serving close to your data.
- You are evaluating a model that has a supported NVIDIA deployment path.
- Your team needs to customize or fine-tune models and has suitable data and
  compute.
- You want to learn GPU infrastructure, containers, and production AI serving.

For a small prototype, compare the cost and complexity of managing GPUs with a
hosted API first. Self-hosting gives more infrastructure control, but it also
makes your team responsible for hardware capacity, upgrades, security, scaling,
and availability.

## Current references

As checked on **2026-12-10**, NVIDIA AI Enterprise documentation highlights
Infrastructure 9.1 and Application Production Branch 7. These release numbers
are a dated snapshot; always verify the current support lifecycle, release notes,
and compatibility requirements.

- [NVIDIA AI Enterprise documentation](https://docs.nvidia.com/ai-enterprise/index.html)
- [NVIDIA NIM documentation](https://docs.nvidia.com/nim/)
- [NVIDIA model and API catalog](https://build.nvidia.com/explore/discover)
- [NVIDIA NeMo Framework](https://docs.nvidia.com/nemo-framework/user-guide/latest/overview.html)
- [NVIDIA AI documentation](https://docs.nvidia.com/ai/)
- [NVIDIA developer resources](https://developer.nvidia.com/ai)
- [Model evaluation guide](./Models/ReadMe.md)

## Learn by building

1. Run a small model through a supported hosted or local endpoint.
2. Build a document question-answering prototype with retrieval and source
   references.
3. Measure inference performance at more than one concurrency level.
4. Add authentication, rate limiting, monitoring, and a documented upgrade path.

Keep provider and product claims linked to their official sources. Avoid
committing model weights, credentials, private datasets, or generated artifacts
without checking storage requirements, permissions, and licenses.

Check the current release notes and model cards before reusing a deployment example.
