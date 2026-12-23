---
layout: default
image: /assets/profile.jpg
---

<!-- Edit this Markdown file for the main homepage content. Profile/sidebar fields live in _config.yml. -->

## About Me {#about}

I am a PhD student in Computer Science at the Hong Kong University of Science and Technology (HKUST), advised by [Ke Yi](https://cse.hkust.edu.hk/~yike/) and [Nian Si](https://niansi.people.ust.hk/). I also earned my BSc in Mathematics and Computer Science at HKUST, graduating with First Class Honors.

I study **reinforcement learning** and applied probability. How much data does an agent need to make good decisions over the long run, especially when [its simulator differs from the real environment](#robust-rl)? I also study how an agent can [learn policies for several rewards](#multi-reward) from the same interactions.

My other research interests include [stochastic optimization](#reshuffling) and [differential privacy for database queries](#private-joins).

## News {#news}

- **ICLR 2027** Our papers on [multi-reward RL](#multi-reward) and [robust average-reward RL under weak communication](#weak-communication) were both accepted.
- **Oct. 2026** Zihan Zhang and I posted a [preprint on the last iterate of random-reshuffling SGD](#reshuffling).
- **Jan. 2026** Our [Q-learning preprint](#q-learning) introduces a new contraction principle for average-reward problems.
- **Nov. 2025** I joined WeBank to work on offline reinforcement learning.
- **2025** Our paper on [distributionally robust average-reward RL](#robust-rl) appeared at NeurIPS.
- **2024** Our paper on [differentially private joins](#private-joins) appeared at SIGMOD.
{: .news-list}

## Publications {#publications}

### Optimal Multi-Reward Reinforcement Learning {#multi-reward}

**Zijun Chen**, Zihan Zhang

*ICLR 2027* (accepted) · [arXiv:2609.36486](https://arxiv.org/abs/2609.36486) · [PDF](https://arxiv.org/pdf/2609.36486)
{: .venue}

Our algorithm learns a near-optimal policy for each of several known reward functions. The number of episodes it needs grows only logarithmically with the number of rewards.

This paper supersedes our earlier manuscript, [Tighter Regret Bounds for Contextual Action-Set Reinforcement Learning](https://arxiv.org/abs/2605.15692v2).
{: .version-note}

### Distributionally Robust Average-Reward Reinforcement Learning: Finite-Sample Guarantees under Weak Communication {#weak-communication}

Chenyu Lu, **Zijun Chen**, Nian Si

*ICLR 2027* (accepted) · [arXiv:2609.32727](https://arxiv.org/abs/2609.32727) · [PDF](https://arxiv.org/pdf/2609.32727)
{: .venue}

We bound how many samples an agent needs to estimate the optimal robust average reward and learn a near-optimal policy under weak communication.

### Sample Complexity of Distributionally Robust Average-Reward Reinforcement Learning {#robust-rl}

**Zijun Chen**, Shengbo Wang, Nian Si

*NeurIPS 2025* · [Proceedings](https://proceedings.neurips.cc/paper_files/paper/2025/hash/7b75da9b61eda40fa35453ee5d077df6-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/7b75da9b61eda40fa35453ee5d077df6-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2505.10007) · [OpenReview](https://openreview.net/forum?id=9Sb7YIHK4e)
{: .venue}

We show that two approaches, discounting future rewards and anchoring transitions to a reference state, achieve near-optimal sample complexity under uniform ergodicity and small model uncertainty.

### Continual Observation of Joins under Differential Privacy {#private-joins}

Wei Dong, **Zijun Chen**, Qiyao Luo, Elaine Shi, Ke Yi

*SIGMOD 2024* · Proceedings of the ACM on Management of Data, 2(3), Article 128 · [DOI](https://doi.org/10.1145/3654931) · [PDF](https://cse.hkust.edu.hk/~yike/DynamicJoinDP.pdf)
{: .venue}

Our mechanism releases differentially private join counts as a database grows. Its error adapts to observed frequencies, so users need not specify frequency bounds in advance.

## Preprints {#preprints}

### Large-Step Last-Iterate Convergence of Random-Reshuffling Stochastic Gradient Descent {#reshuffling}

**Zijun Chen**, Zihan Zhang

*Oct. 2026* · [arXiv:2610.19444](https://arxiv.org/abs/2610.19444) · [PDF](https://arxiv.org/pdf/2610.19444)
{: .venue}

For smooth convex problems, we show that the final iterate can match the convergence rate of the averaged iterate up to logarithmic factors, even with large step sizes.

### Achieving &epsilon;<sup>&minus;2</sup> Dependence for Average-Reward Q-Learning with a New Contraction Principle {#q-learning}

**Zijun Chen**, Zaiwei Chen, Nian Si, Shengbo Wang

*Jan. 2026* · [arXiv:2601.21301](https://arxiv.org/abs/2601.21301) · [PDF](https://arxiv.org/pdf/2601.21301)
{: .venue}

Under a reachability assumption, we show how adding a chance of staying in the current state makes the Bellman operator contractive in a suitable seminorm.

## Honors, Awards, and Fellowships {#awards}

- **2022 - 2026** Hong Kong PhD Fellowship (HKPFS), Hong Kong Research Grants Council.
- **2022** HKUST Academic Achievement Medal, top 1% university-wide.
- **2022** Chern-Class Achievement Scholarship, HKUST.
- **2020** 15th Epsilon Fund Award, Department of Mathematics, HKUST.
- **2019 - 2022** University's Scholarship Scheme for Continuing Undergraduate Students, HKUST.
{: .award-list}

## Experience {#experience}

### Researcher on Reinforcement Learning, WeBank

*Nov. 2025 - Present*  
Building an offline RL framework for interest rate adjustment using TD3-BC, BCQ, and CQL on 9M historical decision logs. The project includes state/action modeling, reward design, and safety constraints aligned with business requirements.

### PhD in Computer Science, HKUST

*2022 - Present*  
Working on reinforcement learning theory and sequential decision-making, advised by Prof. Ke Yi and Prof. Nian Si. Expected graduation: 2027.

### BSc in Mathematics and Computer Science, HKUST

*2018 - 2022*  
CGA: 3.938/4.3. First Class Honors; top 5 in the BSc in Mathematics program; top 1% university-wide at HKUST.

## Teaching and Service {#teaching-service}

### Teaching

- COMP 3711: Design and Analysis of Algorithms, HKUST, Spring 2025.
- COMP 3711: Design and Analysis of Algorithms, HKUST, Spring 2024.
- COMP 2711: Discrete Mathematical Tools for Computer Science, HKUST, Spring 2023.

### Professional Service

- Reviewer, International Conference on Machine Learning (ICML).
- Reviewer, International Conference on Data Engineering (ICDE).

## Skills and Interests {#skills}

- Python
- PyTorch
- NumPy
- pandas
- C++
- SQL
- Linux
- Git
- LaTeX
{: .tags}

Outside research, I enjoy badminton, road cycling, and long-distance running.
