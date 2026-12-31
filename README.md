# Magma

**Training mixture-of-experts models on 16 GB consumer GPUs**

**English** · [한국어](README.ko.md) · [AI Lab](https://github.com/ailab-kr) · [2026 milestone](MILESTONE-2026-12-31.md)

> **Status, December 2026:** research preview. The code is private. Magma is built on [Unsloth](https://github.com/unslothai/unsloth) and Unsloth Zoo, and credit for the original implementation belongs to their authors and contributors.

## The problem

A mixture-of-experts (MoE) model sends each token to a few of its many expert layers. That keeps inference cheap, but training is awkward on a small GPU. The full set of weights has to stay within reach, and the work arriving at each expert changes on every step.

Magma asks two questions:

1. Can a 35B MoE model be adapted on hardware that fits under a desk?
2. When we make training faster, can we show that it is still the same training?

## Design

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/design-en-dark.svg">
    <img src="assets/design-en-light.svg" alt="Task data and a frozen 4-bit open model enter a training run. Equivalence checks compare it with a control. If it differs the change is rejected. If it matches, the LoRA adapter goes to an independent WISDOM test." width="100%">
  </picture>
</p>

| Principle | What it means |
|---|---|
| **Weights stay packed** | The base model remains in a 4-bit format (NVFP4) and is never updated. Only a small LoRA adapter is trained. |
| **Work follows the hardware** | Computation is planned around how many tokens each expert receives, and independent micro-batches overlap across two GPUs. |
| **Speed must not change the result** | Each optimization is compared with a control on loss, divergence from the base model, gradient norms and the final adapter bytes. |
| **Training does not grade itself** | An adapter is adopted only after an independent [WISDOM](https://github.com/ailab-kr/wisdom-overview) evaluation. |

## Results

Two RTX 5070 Ti 16 GB cards and 64 GB of system memory, training Qwen4-35B-A3B. Each run covered 3,734 updates and about 9.88 million tokens.

| Run | Training time | Throughput | Relative |
|---|---:|---:|---:|
| Unsloth, deterministic control | 218.2 min | 754.6 tokens/s | 1.00× |
| **Magma, mean of two runs** | **83.0 min** | **1,984.4 tokens/s** | **2.63×** |

**Equivalence.** Batches, token counts, learning rates, loss, divergence and gradient norms matched the control. All three epoch adapters and the final adapter were byte-identical to the control in both Magma runs.

**A second baseline.** The control uses settings that make a run repeatable, and those settings cost speed. An earlier run without them reached 1,393.3 tokens/s, so the advantage over it is 1.42×. Its settings differed and its batches were not recorded, so we treat this ratio as context only.

### Limits of this result

- One workload, one random seed and one PC. Other GPUs and settings may behave differently.
- Data preparation, model conversion and independent evaluation are not included in the times.
- It measures training speed. It does not show that the trained model is better at its job.

## Open problem: learning without forgetting

Teaching a model new work can weaken abilities it already had. In one series, all six adapters kept every one of 118 knowledge questions the base model had answered correctly. In other experiments, correct answers fell in areas outside the training data. Task completion is also still below our internal target.

No Magma adapter has passed the full evaluation yet, so none is used in a product.

## Direction for 2027

1. Measure what is forgotten as carefully as what is learned, and use that signal during training.
2. Extend the equivalence checks from two GPUs to larger systems.
3. Build compact models for specific industries, starting from tasks with verifiable answers.

## Provenance

Magma includes code derived from Unsloth and Unsloth Zoo, whose files carry Apache-2.0, LGPL-3.0 and AGPL-3.0 notices. Any future code release will follow those terms.

## Availability

**Core training recipes and full experiment logs are maintained in private repositories and shared exclusively with consortium and enterprise partners under a separate agreement.**

## Questions, citation and license

Open an [issue](https://github.com/ailab-kr/magma-overview/issues) in English or Korean, including when a claim here looks wrong. Citation metadata is in [CITATION.cff](CITATION.cff). The text and diagrams are available under [CC BY 4.0](LICENSE). The license does not cover the private project, its name or logos.
