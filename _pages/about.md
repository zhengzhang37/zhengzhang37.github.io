---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am a final-year PhD student at the [Centre for Vision, Speech and Signal Processing (CVSSP)](https://www.surrey.ac.uk/centre-vision-speech-signal-processing), University of Surrey, supervised by [Prof. Gustavo Carneiro](https://www.surrey.ac.uk/people/gustavo-carneiro), [Prof. Kevin Wells](https://www.surrey.ac.uk/people/kevin-wells) and [Dr. Cuong Nguyen](https://www.surrey.ac.uk/people/cuong-nguyen). Before that, I received my master's degree from Harbin Institute of Technology, Shenzhen, where I worked with [Prof. Yunming Ye](https://homepage.hit.edu.cn/yeyunming) on precipitation nowcasting and remote sensing. In February 2027, I will join the Probabilistic Machine Learning group at [Aalto University](https://www.aalto.fi/en) and [ELLIS Institute Finland](https://www.ellisinstitute.fi) as a postdoctoral researcher.

My research focuses on **collaborative AI** to build machine-learning systems that reason about and adapt to the people with whom they interact, and the application for scientific problems, such as healthcare decision making. My longer-term goal is to develop collaborative AI systems that infer latent properties of their human partners, and adapt their interaction strategies across diverse human populations.

My current interests include:

- **Human-AI Cooperation** with multiple human experts
- **Sequential decision making** with dynamic human performance
- **Multi-agent LLM systems** for decision aggregation

If you would like to discuss research or a possible collaboration, please [email me](mailto:{{ site.author.email }}).

# News
{: #news}

- *2026.12*: I will join **Aalto University** and **ELLIS Institute Finland** as a postdoctoral researcher in February 2027.
- *2026.11*: Our late-breaking abstract, "AI Enhanced MRI Biomarker for Patient Selection and Staging in Alzheimer Immunotherapies", was accepted by **RSNA 2026**.
- *2026.11*: Our paper on fairness-aware human-AI decision support for mammography was accepted by **European Journal of Radiology Artificial Intelligence**.
- *2026.10*: Our paper on one-step MRI super-resolution (DRIFT) was accepted by **MICCAI 2026** SASHIMI workshop.
- *2026.08*: Our paper on MRI enhancement for Alzheimer's disease classification was accepted by **JMRI**.

<details class="news-more" markdown="1">
- *2026.05*: Our abstract, ["2D to 3D MR Image Super-Resolution using Cross-Contrast Guidance"](https://echo.ismrm.org/abstracts/view/d2211ab5-502e-46ae-a84e-f1b83a403e0f), was accepted by **ISMRM 2026**.
- *2026.05*: Our preprint on multi-agent decision making with LLMs is on [arXiv](https://arxiv.org/abs/2605.06028).
- *2026.04*: Our preprint on fairness-aware human-AI cooperation (PecMan) is on [arXiv](https://arxiv.org/abs/2604.26991).
- *2026.04*: Our preprint on fatigue-aware learning to defer (FALCON) is on [arXiv](https://arxiv.org/abs/2604.00904).
- *2026.03*: Two abstracts, "AI-driven MRI Pre-Processing Boosts Deep Learning Accuracy for Alzheimer's Disease Staging" and "UK public attitudes to medical AI emerging from the PecMan AI mammography project", were accepted by **ECR 2026**.
- *2026.01*: Our paper on coverage-constrained human-AI cooperation (CL2DC) was accepted by **AAAI 2026**.
- *2025.05*: Our abstract, ["Multi-Contrast MR Imaging Acceleration: Transform 2D Low-Resolution into High-Resolution 3D Images with Auxiliary Contrast in 3D Acquisition"](https://archive.ismrm.org/2025/2638.html), was accepted by **ISMRM 2025**.
- *2024.12*: Our abstract, ["3D MR Image Super Resolution using Auxiliary 3D MR Image with Distinct Contrast Weighting"](https://subtlemedical.com/rsna-2024/), was accepted as an oral at **RSNA 2024**.
- *2024.09*: Our paper on learning to complement and to defer to multiple users (LECODU) was accepted by **ECCV 2024**.
- *2024.05*: Our abstract, "Synthesized 7T MPRAGE and TOF from 3T MRI with Multi-contrast Complementary Deep Learning", was accepted by **ASNR 2024**.
- *2023.07*: I started my PhD at the University of Surrey.

</details>

# Publications
{: #publications}

<sup>\*</sup> denotes equal contribution. A full list is on [Google Scholar]({{ site.author.googlescholar }}).

## Human-AI Cooperation

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2026</div><img src='images/cl2dc.png' alt="Overview of the CL2DC method" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Coverage-Constrained Human-AI Cooperation with Multiple Experts](https://ojs.aaai.org/index.php/AAAI/article/download/38866/42828)

**Zheng Zhang**, Cuong Nguyen, Kevin Wells, Thanh-Toan Do, David Rosewarne, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2411.11976) \| [**Code**](https://github.com/zhengzhang37/CL2DC)

- CL2DC lets the AI decide alone, defer to a specific expert, or combine its prediction with that expert's. A coverage constraint controls how often experts are needed.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2024</div><img src='images/lecodu.png' alt="Overview of the LECODU method" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Learning to Complement and to Defer to Multiple Users](https://link.springer.com/chapter/10.1007/978-3-031-72992-8_9)

**Zheng Zhang**, Wenjie Ai, Kevin Wells, David Rosewarne, Thanh-Toan Do, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2407.07003) \| [**Code**](https://github.com/zhengzhang37/LECODU)

- LECODU brings learning to defer and learning to complement into one model, and also estimates how many users should take part in each decision.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Pattern Recognition</div><img src='images/lecomh.png' alt="Overview of the LECOMH method" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Learning to Complement with Multiple Humans](https://doi.org/10.1016/j.patcog.2025.112376)

**Zheng Zhang**, Cuong Nguyen, Kevin Wells, Thanh-Toan Do, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2311.13172)

- LECOMH learns from multiple noisy labels, without clean ones, and decides how many experts should work with the AI on each image.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EJR AI 2026</div><img src='images/mammography.png' alt="Overview of PecMan for mammography" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Fairness-Aware Human-AI Decision Support for Mammography Under Reader Capacity Constraints](https://doi.org/10.1016/j.ejrai.2026.100140)

David M. Rosewarne<sup>\*</sup>, **Zheng Zhang**<sup>\*</sup>, Milad Masroor<sup>\*</sup>, Catherine M. Jones, Patrick Brennan, Mark Halling-Brown, Cuong Nguyen, Tahir Hassan, Kevin Wells, Helen Frazer, Thanh-Toan Do, Gustavo Carneiro

*European Journal of Radiology Artificial Intelligence*

- We apply PecMan to more than 200,000 screening mammograms and study how AI and readers can share cases fairly when reader time is limited.

</div>
</div>

## Preprints

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/ma-pop.png' alt="Overview of the posterior pooling approach" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Multi-agent Decision Making: A Blackwell's Informativeness Approach](https://arxiv.org/abs/2605.06028)

**Zheng Zhang**, Cuong C. Nguyen, Kevin Wells, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2605.06028)

- We use Blackwell's informativeness framework to compare ways of combining several LLMs, and pool their posteriors to reach a joint answer.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/falcon.png' alt="Overview of the FALCON workflow" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Fatigue-Aware Learning to Defer via Constrained Optimisation](https://arxiv.org/abs/2604.00904)

**Zheng Zhang**, Cuong C. Nguyen, David Rosewarne, Kevin Wells, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2604.00904) \| [**Code**](https://github.com/zhengzhang37/FALCON)

- FALCON takes human fatigue into account when deciding whether to defer. It treats deferral as a constrained Markov decision process that tracks workload over time.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/pecman.png' alt="Overview of the PecMan framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[People-Centred Medical Image Analysis via Fairness-Aware Human-AI Cooperation](https://arxiv.org/abs/2604.26991)

**Zheng Zhang**, Milad Masroor, Cuong Nguyen, Tahir Hassan, Yuanhong Chen, David Rosewarne, Kevin Wells, Thanh-Toan Do, Gustavo Carneiro

[**arXiv**](https://arxiv.org/abs/2604.26991)

- PecMan brings fairness into human-AI cooperation. It chooses between subgroup-specific models and clinicians for each case, and does not need patient attributes at test time.

</div>
</div>

## Medical Imaging

- [Deep Learning-Based Enhancement of Already Diagnostic-Quality MRI for Alzheimer's Disease Classification: Effects on Model Performance and Training Data Requirements](https://doi.org/10.1002/jmri.70507), **Zheng Zhang**, Zechen Zhou, Lei Xiang, Ajit Shankaranarayanan, Enhao Gong, Greg Zaharchuk, **Journal of Magnetic Resonance Imaging 2026**
- [DRIFT: Dual-Distillation Reference-Free One-Step Image Flow for Brain MRI Through-Plane Super-Resolution](https://papers.miccai.org/miccai-2026-sat/SASHIMI_004.html), **Zheng Zhang**, Zechen Zhou, **SASHIMI 2026 (MICCAI Workshop)**
- [2D to 3D MR Image Super-Resolution Using Cross-Contrast Guidance](https://doi.org/10.1007/978-3-032-05573-6_3), **Zheng Zhang**, Zechen Zhou, Lei Xiang, Xinyu Song, Yuehua Li, **SASHIMI 2025 (MICCAI Workshop)**
- [7T-Like T1-Weighted and TOF MRI Synthesis from 3T MRI with Multi-contrast Complementary Deep Learning](https://doi.org/10.1007/978-3-031-73284-3_20), **Zheng Zhang**, Zechen Zhou, Lei Xiang, Kelei He, Zhiqing Zhu, Xingang Wang, Zhiming Zeng, Hongqin Liang, Chen Liu, **MLMI 2024 (MICCAI Workshop)**

## Weather and Remote Sensing

- [A Multiscale Dual Attention Network for the Automatic Classification of Polar Sea Ice and Open Water Based on Sentinel-1 SAR Images](https://doi.org/10.1109/JSTARS.2024.3354912), **Zheng Zhang**, Guangbo Deng, Chuyao Luo, Xutao Li, Yunming Ye, Di Xian, **IEEE JSTARS 2024** \| [Dataset](https://zenodo.org/records/7260842)
- [A Practical Online Incremental Learning Framework for Precipitation Nowcasting](https://doi.org/10.1109/TGRS.2023.3330303), Chuyao Luo, **Zheng Zhang**, Huiwei Lin, Baoquan Zhang, Xutao Li, Tingting Zhang, Yunming Ye, **IEEE TGRS 2024**
- [Multi-task Framework of Precipitation Nowcasting](https://doi.org/10.1049/cit2.12184), **Zheng Zhang**, Chuyao Luo, Baoquan Zhang, Hao Jiang, Bowen Zhang, **CAAI Transactions on Intelligence Technology 2023**
- [RAP-Net: Region Attention Predictive Network for Precipitation Nowcasting](https://doi.org/10.5194/gmd-15-5407-2022), **Zheng Zhang**<sup>\*</sup>, Chuyao Luo<sup>\*</sup>, Shanshan Feng, Rui Ye, Yunming Ye, Xutao Li, **Geoscientific Model Development 2022**

# Education
{: #education}

- *2023.07 - present*, PhD, CVSSP, University of Surrey, UK
- *2020.09 - 2023.01*, Master in Computer Science, Harbin Institute of Technology, Shenzhen, China
- *2016.09 - 2020.06*, Bachelor in Computer Science, Jilin University, Changchun, China

# Experience
{: #experience}

- *2023.01 - present*, Research Intern, [Subtle Medical Inc.](https://subtlemedical.com), USA. I work on deep learning for MRI enhancement and Alzheimer's disease classification.

# Awards
{: #awards}

- *2023 - 2027*, FEPS PhD Scholarship, University of Surrey
- *2020 - 2022*, Second-class Scholarship, Harbin Institute of Technology
- *2020*, Academic Technology Award, Jilin University

# Teaching and Service
{: #teaching-and-service}

**Teaching assistant**, University of Surrey

- EEEM066 Fundamentals of Machine Learning, 2024 - 2025
- EEEM071 Advanced Topics in Computer Vision and Deep Learning, 2024 and 2026

**Reviewer**

- Conferences: NeurIPS, ICML, CVPR, AAAI, KDD, MICCAI, ICASSP
- Journal: Artificial Intelligence Review, Pattern Recognition
