---
title: 'One Step is Enough: Multi-Agent Reinforcement Learning Based on One-Step Policy Optimization for Order Dispatch on Ride-Sharing Platforms'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - admin
  - Sen Li


# Author notes (optional)
author_notes:


date: '2026-11-04T00:00:00Z'
doi: '10.1016/j.trc.2026.10613'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-11-04T00:00:00Z'

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ['2']

# Publication name and optional abbreviated publication name.
publication: In *Transportation Research Part C -- Emerging Technologies*
publication_short: In *Transportation Research Part C*

abstract: Real-time order assignment in ride-sharing platforms involves complex decision-making, requiring the platform to dynamically bundle passenger orders and assign them to vehicles in real time. This problem is particularly challenging due to dynamic and uncertain passenger demand, high-dimensional state spaces, and the need for scalable, coordinated order assignment strategies. Existing Multi-Agent Reinforcement Learning (MARL) approaches are fundamentally constrained by their reliance on accurate value function estimation (Q-values or V-values), which is prone to estimation bias, especially in large-scale, real-world environments. While Policy Gradient (PG) methods eliminate bias, they introduce large variance through Monte Carlo sampling, which hinders convergence in large-scale multi-agent systems. In this work, we propose a novel RL framework that fundamentally bypasses value function estimation by leveraging Group Relative Policy Optimization (GRPO). Specifically, we tailor GRPO to the ride-sharing context by replacing conventional value-function baselines with a fleet-wide average reward-to-go, thereby eliminating critic estimation errors and yielding an unbiased policy-gradient estimator that, as a full-horizon Monte-Carlo method, still incurs relatively high variance. Building on this, we further introduce K-Froward Policy Optimization (KFPO), which exploits the symmetry of homogeneous AV agents and the rapid mixing property of large-scale ride-sharing systems to optimize the policy using only a short, $K$-forward cumulative rewards, thereby introducing a bounded bias in exchange for substantially reduced variance. Moreover, we prove that GRPO and One-Step Policy Optimization (OSPO) represent the two extremes of the KFPO family, balancing bias and variance. Although OSPO exhibits the largest bias within the KFPO family, this bias in fast-mixing homogeneous AV systems is outweighed by the accompanying variance reduction, making OSPO the most lightweight and efficient RL approach in this context. To further enhance adaptability to varying demand patterns and transition dynamics, we propose a novel single-parameter tuning mechanism that dynamically adjusts action certainty for the entire fleet, ensuring robust performance across diverse operational scenarios. Extensive experiments on real-world Manhattan ride-hailing data demonstrate that the proposed OSPO framework achieves strong performance even with simple multilayer perceptron networks and incurs the lowest training costs. With our single-parameter tuning, OSPO exhibits significant improvements across all scenarios, achieving State-Of-The-Art (SOTA) performance and surpassing existing SOTA results by approximately 4.08% in cumulative reward, 10.52% in pickup time, and 1.40% in service rate. Meanwhile, OSPO achieves the best objective value while maintaining the fastest runtime and lightweight GPU usage -- for a 30-minute simulation, it uses less than 5.8 GB of GPU memory and completes within 34 seconds, compared with 3.9-21.5 GB and 35-92 seconds for competing methods. The code and trained parameters for this paper are available at https://github.com/RS2002/Scale-OSPO .

# Summary. An optional shortened abstract.
summary: 

tags: []

# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
# links:
# - name: 
#   url: 

url_pdf: 'https://www.sciencedirect.com/science/article/pii/S0968090X26006157?dgcid=coauthor'
url_code: 'https://github.com/RS2002/Scale-OSPO'
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: 
---
