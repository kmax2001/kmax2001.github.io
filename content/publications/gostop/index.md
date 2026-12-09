---
title: "GoStop: Reinforcement Learning for Adaptive Temporal Aggregation in Event-Based Feature Tracking"
authors:
  - Youngho Kim
  - Hoonhee Cho
  - Jae-Young Kang
  - Kuk-Jin Yoon
author_notes:
  - "Equal contribution"
  - "Equal contribution"
date: "2026-01-01T00:00:00Z"
publishDate: "2026-01-01T00:00:00Z"
publication_types: ["paper-conference"]
publication: "European Conference on Computer Vision (ECCV), 2026"
publication_short: "ECCV 2026"
weight: 4
layout: gostop
url: /GoStop/
aliases: ['/publications/gostop/']
project_page: true
featured: true
links:
  - type: project
    url: /GoStop/
  - type: custom
    label: Preprint
    url: "https://arxiv.org/abs/2607.15699"
  - type: pdf
    url: "https://arxiv.org/pdf/2607.15699"
  - type: code
    url: "https://github.com/kmax2001/GoSTOP"
image:
  caption: ""
  focal_point: ""
  preview_only: false
projects: []
slides: ""
---

## Abstract

Feature tracking plays a fundamental role in understanding scene motion and supports various downstream tasks. Event cameras, with their high temporal resolution and asynchronous sensing, enable low-latency and motion-robust perception, making them well-suited for feature tracking under fast and non-linear motion. However, existing event-based feature tracking methods rely on fixed heuristic rules based on hand-tuning for event accumulation. Such strategies fail to adapt to diverse motion dynamics, leading to degraded performance under abrupt motion changes or low-motion scenarios. In this paper, we model event accumulation as a sequential decision-making problem and introduce reinforcement learning (RL) framework to adaptively control the accumulation process for online event-based feature tracking. Our approach trains a RL agent that decides whether to continue accumulating events or to perform tracking inference based on motion cues. The proposed adaptive temporal agent enables dynamic adaptation to varying motion patterns without relying on hand-crafted rules. Furthermore, we introduce a Dynamic Event-based Tracking (DEFT) dataset with dynamic motion distributions to evaluate the robustness of the feature tracking. Extensive experiments demonstrate that integrating our plug-and-play framework to existing feature tracking methods consistently outperforms heuristic-based approaches, improving robustness under dynamic motion while offering a better balance between tracking accuracy and efficiency. Our project codes and datasets are available at https://github.com/kmax2001/GoSTOP

## BibTeX

~~~bibtex
@inproceedings{kim2026gostop,
  title={GoStop: Reinforcement Learning for Adaptive Temporal Aggregation in Event-Based Feature Tracking},
  author={Kim, Youngho and Cho, Hoonhee and Kang, Jae-Young and Yoon, Kuk-Jin},
  booktitle={European Conference on Computer Vision},
  pages={315--336},
  year={2026},
  organization={Springer}
}
~~~
