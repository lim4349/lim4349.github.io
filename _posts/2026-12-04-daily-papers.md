---
title: Hugging Face Daily Papers - 2026-12-04
permalink: /posts/daily-papers-2026-12-04/
date: 2026-12-04 09:15:00 +0900
categories: [Daily Papers, 일간]
tags: [huggingface, papers, daily, ai]
author: lim4349
---

# Hugging Face Daily Papers - 2026-12-04

총 **4개**의 논문이 수집되었습니다.

## 📊 좋아요 순위

1. **TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction** - 👍 4
   - 기관: ·8 authors1
   - [HF 페이지](https://huggingface.co/papers/2612.04347)
   - [논문 링크](https://arxiv.org/abs/2612.04347)
   - Abstract: Feed-forward reconstruction of urban driving scenes must aggregate synchronized multi-camera observations over long temporal horizons while preserving moving traffic participants. Existing methods often rely on global cross-view attention, whose quadratic cost becomes prohibitive for long driving clips. We present TTT-Drive, a local-to-global framework tailored to this structure: views synchronized at each timestep first exchange spatial evidence, and the resulting features are then aggregated into a TTT fast-weight memory. This hierarchy bounds explicit attention while enabling long-range temporal aggregation. To model motion, we separate static and dynamic Gaussians, propagate dynamic instances using object-motion cues, and apply dynamic-region and temporal-warp supervision. On long-horizon nuScenes and zero-shot Waymo and Argoverse 2 evaluations, TTT-Drive outperforms the evaluated baselines in full-image and dynamic-region quality while remaining feasible at horizons where several attention-based methods run out of memory. Our project page: this https URL

2. **DR Tulu 2: Scaling Simulated Environments for Deep Research Agents** - 👍 3
   - 기관: Ai21
   - [HF 페이지](https://huggingface.co/papers/2612.02821)
   - [논문 링크](https://arxiv.org/abs/2612.02821)
   - Abstract: Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that co-designs research tasks and simulated search environments for long-horizon RL. Given a document collection and a small set of seeds, DR-Anything uses a Deep Research agent to synthesize questions and verifiers grounded in the collection, and expands the local search corpus with web pages an agent is likely to issue queries for. We use DR-Anything to construct training environments for general web search, finance, and science. Local retrieval reduces search wait time per rollout 233-fold, enabling substantially higher training throughput without per-query API fees. We observe no sim-to-real gap across the three domains, with agents trained in simulation matching the performance of those trained using live search. Trained entirely in these simulated environments, our model, DR-Tulu2-4B, sets a new state of the art among open Deep Research agents on 9 of 10 diverse benchmarks, outperforming specialized agents nearly 10 times its size and on par with general models nearly 100 times its size.

3. **What and Where: Side-Decoupled Language-Image Pre-Training** - 👍 1
   - 기관: ·5 authors1
   - [HF 페이지](https://huggingface.co/papers/2612.02243)
   - [논문 링크](https://arxiv.org/abs/2612.02243)
   - Abstract: Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works attempt to enhance the spatial capability of CLIP-style vision encoders. However, by incorporating both semantic and spatial information into the same patch tokens, these methods ultimately end up sacrificing one capability in exchange for the other. Taking inspiration from biological vision, where semantic ("what") and spatial ("where") information are processed by separate cortical pathways, we model the two information as decoupled token sets within a single encoder. We present Side-Decoupled Language-Image Pre-Training (SdLIP), a vision foundation model that decouples visual representation into a full set of patch tokens and a small set of learnable composer tokens. The composer tokens interact with the patch tokens and are aligned to language through captioning supervision on image-text pairs, while the patch tokens are preserved through spatial alignment with the pre-trained SSL backbone. SdLIP surpasses the spatial capability of DINOv3 backbone on depth estimation and semantic segmentation, matches SigLIP2 on general VQA, and achieves the best overall spatial intelligence while substantially improving robotic intelligence. These results suggest that decoupling the "what" and the "where" into complementary token sets inside one encoder is a practical method toward stronger visual representation for physical intelligence.

4. **Time to Ground: Can GUI Grounding Match Human Efficiency?** - 👍 1
   - 기관: ·11 authors151
   - [HF 페이지](https://huggingface.co/papers/2611.41659)
   - [논문 링크](https://arxiv.org/abs/2611.41659)
   - Abstract: GUI tasks require repeated visual grounding, whose efficiency is key to completion time. Efficiency relative to humans matters for agents' practical value and adoption. High-performing agents often pursue accuracy through extended reasoning, zooming, and cropping at substantial latency costs, yet this trade-off lacks systematic human-referenced evaluation. We introduce ScreenSpot-Efficiency (SS-E), the most comprehensive GUI grounding efficiency benchmark to date. Its 9,160 tasks from real screen recordings span 36 scenario types across diverse devices, covering the vast majority of everyday work and life scenarios. These tasks cover routine grounding for fast localization in common operations and time-sensitive grounding for timely responses to interface changes and other participants' actions. We annotate every task in SS-E and 4 influential grounding benchmarks with human expert completion times. We propose Human-referenced Grounding Accuracy-Time Efficiency (H-GATE), a metric jointly evaluating accuracy and latency against per-task references. Our evaluation spans 5 benchmarks, 7 GPU types, 14 model families, 38 models, and 87 inference configurations. State-of-the-art agents approach human expert efficiency on simple tasks, yet all evaluated agents lag substantially behind on tasks involving small targets, complex interfaces, and stringent response-time requirements, as in SS-E. Extended reasoning and zooming generally reduce efficiency. Moderate reductions in visual-token budgets improve efficiency for some models. Some reduced budgets increase latency relative to the default setting, while aggressive reductions sharply lower grounding accuracy. The most efficient model varies across hardware, and mixture-of-experts models show strong efficiency potential. SS-E and H-GATE support human-referenced efficiency evaluation and guide the development of accurate, responsive GUI agents.

