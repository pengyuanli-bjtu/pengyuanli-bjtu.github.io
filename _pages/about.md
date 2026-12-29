---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Ph.D. student at the College of Computer and Information Technology, <a href='https://www.bjtu.edu.cn/'>Beijing Jiaotong University (BJTU)</a>. I am supervised by Prof. <a href='https://faculty.bjtu.edu.cn/8516/'>Dongxia Chang</a> in the Center for Digital Media Information Processing Lab (Mepro). I have published several papers in SCI/CCF conferences and journals, including ICLR, ACM MM, TKDE, TMM, TCSVT, and PR. (Resume: <a href='images/english.pdf'>EN</a>/<a href="images/chinese.pdf">中文</a>)

My research interests include multi-view/multi-modal representation learning, deep clustering, self-supervised learning, and continual learning. In particular, I focus on:
- 🔍 **Contrastive Multi-view Clustering**
- 🧠 **Incremental Multi-view/Multi-Modal Representation Learning**
- 🌐 **Self-supervised Multi-view/Multi-Modal Representation Learning**


# 🔥 News
- *2026.12*: &nbsp;🎉🎉 One paper has been accepted by ICLR 2027.
- *2026.10*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on Multimedia. Congratulations, Brother Bo❗️
- *2026.07*: &nbsp;🎉🎉 One paper has been accepted by Neural Networks. Congratulations, Brother Bo❗️
- *2026.06*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on CSVT. Congratulations, Brother Kaixuan❗️
- *2026.05*: &nbsp;🎉🎉 One paper has been accepted by Pattern Recognition. Congratulations, Brother Shaohan❗️
- *2026.05*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on CSVT. Congratulations, Brother Linhua❗️
- *2026.03*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on Multimedia. Congratulations, Brother Zisen❗️
- *2026.03*: &nbsp;🎉🎉 One paper has been accepted by ICME 2026. Congratulations, Brother Zechang❗️
- *2026.02*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on Knowledge and Data Engineering. Congratulations, Brother Zisen❗️
- *2026.01*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on Knowledge and Data Engineering. 
- *2025.12*: &nbsp;🎉🎉 One paper has been accepted by the Journal of Dental Research. Congratulations, Brother Aobo❗️
- *2025.10*: &nbsp;🎉🎉 One paper has been accepted by Neurocomputing. Congratulations, Brother Zisen❗️ 
- *2025.09*: &nbsp;🎉🎉 One paper has been accepted by Neurocomputing. Congratulations, Brother Teng❗️  
- *2025.07*: &nbsp;🎉🎉 One paper has been accepted by IEEE Transactions on Multimedia. 
- *2025.07*: &nbsp;🎉🎉 One paper has been accepted by ACM MM 2025. 
- *2025.03*: &nbsp;🎉🎉 One paper has been accepted by Neurocomputing. 

# 📝 Publications 
<span style=" display: flex; align-items: center; font-size: 14px; color: #1565C0; background-color: #E3F2FD; padding: 6px 14px; border-radius: 6px; margin: 0 0 20px 4px; line-height: 1.6; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif; border: 1px solid #BBDEFB;">
  <span style="background-color:#2196F3; color:#ffffff; width:22px; height:22px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-weight:500; margin-right:10px; flex-shrink:0; font-size:13px;">i</span>
  <span>† means equal contribution (Co-First Author)</span>
</span>


## 🎓 First-author Publications

<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/DSMVC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[DSMVC: Disentangled Streaming Multi-View Clustering via Purification and Calibration](#)

![ICLR](https://img.shields.io/badge/ICLR%202027-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)

**Pengyuan Li**, Jiahui Zhang, Dongxia Chang*, Yiming Wang, Bo Zhong, Zisen Kong 

[**Paper**](#) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel Disentangled Streaming Multi-View Clustering that leverages spectral curvature analysis to decouple incoming views into dominant structures and private residuals, enabling reliable knowledge accumulation without revisiting historical raw data.
</div>
</div>


<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">TCSVT 2026</div><img src='images/HAMVC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond One-Layer Decision: Hierarchical Multi-view Clustering with Progressive Cross-Layer Fusion](#)

![TCSVT](https://img.shields.io/badge/IEEE%20Transactions%20on%20CSVT%202026-E6F7FF?style=flat&color=0091FF)
![CCF B](https://img.shields.io/badge/CCF%20B-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 10.8](https://img.shields.io/badge/IF%2010.8-FFEBC2?style=flat&color=FF9800)

Kaixuan Zhou†, **Pengyuan Li†**, Jiahui Zhang, Dongxia Chang*, Yiming Wang, Yao Zhao

[**Paper**](#) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel Hierarchical-Aware Multi-view Clustering framework. Unlike conventional approaches restricted to single-layer semantics, this framework establishes a holistic learning paradigm that transcends the representation bottleneck by simultaneously exploiting intra-view hierarchy and inter-view consensus.
</div>
</div>


<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">TKDE 2026</div><img src='images/DMVCS.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Disentangled Contrastive Multi-view Clustering via Semantic Relevance Invariance](https://ieeexplore.ieee.org/document/11359434)

![IEEE Transactions on Knowledge and Data Engineering](https://img.shields.io/badge/IEEE%20Transactions%20on%20Knowledge%20and%20Data%20Engineering%202026-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 11.6](https://img.shields.io/badge/IF%2011.6-FFEBC2?style=flat&color=FF9800)

**Pengyuan Li**, Dongxia Chang*, Yiming Wang, Zisen Kong, Linhua Kong, Yao Zhao

[**Paper**](https://ieeexplore.ieee.org/document/11359434) | [**Code**](https://github.com/Lummer-Li/DMVCS) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a disentangled contrastive multi-view clustering via semantic relevance invariance, which achieves intra-view and inter-view disentanglement and thus a more discriminative representation. The method not only makes disentangled representations containing different underlying information but also ensures their semantic relevance consistency.
</div>
</div>




<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMM 2026</div><img src='images/MISCC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Multi-view Clustering with Intra-view Similarity and Cross-view Correlation Learning](https://ieeexplore.ieee.org/document/11353460)

![IEEE Transactions on Multimedia](https://img.shields.io/badge/IEEE%20Transactions%20on%20Multimedia%202026-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 9.9](https://img.shields.io/badge/IF%209.9-FFEBC2?style=flat&color=FF9800)

**Pengyuan Li**, Dongxia Chang*, Yiming Wang, Man Liu, Zisen Kong, Linhua Kong, Yao Zhao

[**Paper**](https://ieeexplore.ieee.org/document/11353460) | [**Code**](https://github.com/Lummer-Li/MISCC) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We present a novel deep learning framework that mitigates view bias through joint optimization of intra-view similarity and cross-view correlation. The proposed method enhances fine-grained structures within each view and adaptively balances diverse information across views, ultimately improving clustering performance.
</div>
</div>





<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACM MM 2025</div><img src='images/AEMVC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[AEMVC: Mitigate Imbalanced Embedding Space in Multi-view Clustering](https://dl.acm.org/doi/10.1145/3746027.3754697)

![ACM Multimedia](https://img.shields.io/badge/ACM%20Multimedia%202025-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)

**Pengyuan Li†**, Man Liu†, Dongxia Chang*, Yiming Wang, Zisen Kong, Yao Zhao

[**Paper**](https://dl.acm.org/doi/10.1145/3746027.3754697) | [**Code**](https://github.com/Lummer-Li/AEMVC) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We found that the embedding space learned using the encoder-decoder architecture cannot embrace the efficacy of different feature directions. Therefore, we propose a novel Activate-Then-Eliminate Strategy for Multi-View Clustering to adjust the contribution strength of different feature directions dynamically.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Neurocomputing 2025</div><img src='images/DCMVC.jpg' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[DCMVC: Dual Contrastive Multi-view Clustering](https://www.sciencedirect.com/science/article/abs/pii/S0925231225005612)

![Neurocomputing](https://img.shields.io/badge/Neurocomputing%202025-E6F7FF?style=flat&color=0091FF)
![CCF C](https://img.shields.io/badge/CCF%20C-FFECEC?style=flat&color=FF3333)
![JCR Q2](https://img.shields.io/badge/JCR%20Q2-D1FAE3?style=flat&color=00C853)
![IF 6.7](https://img.shields.io/badge/IF%206.7-FFEBC2?style=flat&color=FF9800)

**Pengyuan Li**, Dongxia Chang*, Zisen Kong, Yiming Wang, Yao Zhao

[**Paper**](https://www.sciencedirect.com/science/article/abs/pii/S0925231225005612) | [**Code**](https://github.com/Lummer-Li/DCMVC) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel deep contrastive multi-view clustering method termed DCMVC. The dual contrastive mechanism can alleviate the constraints of a single positive sample on contrastive learning by incorporating category information to regularize the feature structure and fully explore the consistency of similar samples.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">JDR 2025</div><img src='images/DL4FO.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Deep Learning on Histology Images for Differentiating of Fibro-Osseous](https://journals.sagepub.com/doi/abs/10.1177/00220345261415888)

![Journal of Dental Research](https://img.shields.io/badge/Journal%20of%20Dental%20Research%202025-E6F7FF?style=flat&color=0091FF)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 6.6](https://img.shields.io/badge/IF%206.6-FFEBC2?style=flat&color=FF9800)

Aobo Zhang†, **Pengyuan Li†**, Jiang Xue†, Jianyun Zhang, Zhu You, Shaohua Ge, Zhixiu Xu, Zhipeng Sun, Dongxia Chang*, Lisha Sun, Tiejun Li

[**Paper**](https://journals.sagepub.com/doi/abs/10.1177/00220345261415888) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Our results demonstrate that integrating multi-slide and weakly supervised strategies significantly enhances diagnostic performance for fibro-osseous lesions. Compared to human pathologists, the multi-slide models achieved higher accuracy, whereas weakly supervised models consistently outperformed fully supervised models.
</div>
</div>


## 📑 Other-author Publications
<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">TMM 2026</div><img src='images/ProMA.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[ProMA: Progressive Multi-scale Anchor Learning for Incremental Multi-View Clustering](https://ieeexplore.ieee.org/abstract/document/11793794)

![IEEE Transactions on Multimedia](https://img.shields.io/badge/IEEE%20Transactions%20on%20Multimedia%202026-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 9.9](https://img.shields.io/badge/IF%209.9-FFEBC2?style=flat&color=FF9800)

Bo Zhong, Zisen Kong, **Pengyuan Li**, Dongxia Chang, Yiming Wang, Yao Zhao

[**Paper**](https://ieeexplore.ieee.org/abstract/document/11793794) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel Progressive Multi-scale Anchor learning (ProMA) framework that enables the fusion of sequentially arriving information and facilitates the stable and long-term accumulation of consensus knowledge.
</div>
</div>



<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">NN 2026</div><img src='images/ADIMC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Anchor-based Disentanglement Framework for Incremental Multi-view Clustering](https://www.sciencedirect.com/science/article/pii/S0893608026007872)

![Neural Networks](https://img.shields.io/badge/Neural%20Networks%202026-E6F7FF?style=flat&color=0091FF)
![CCF B](https://img.shields.io/badge/CCF%20B-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 7.2](https://img.shields.io/badge/IF%207.2-FFEBC2?style=flat&color=FF9800)

Bo Zhong, **Pengyuan Li**, Zisen Kong, Dongxia Chang, Yiming Wang, Yao Zhao

[**Paper**](https://www.sciencedirect.com/science/article/pii/S0893608026007872) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel Anchor-based Disentanglement Framework for Incremental Multi-view Clustering (ADIMC), which is a successful attempt to introduce disentangled representation learning into incremental multi-view clustering. Combined with the anchor-based latent knowledge extraction module, ADIMC effectively improves scalability.
</div>
</div>

<div class='paper-box' style="margin-top: -15px;"><div class='paper-box-image'><div><div class="badge">PR 2026</div><img src='images/MDTL.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Multi-Level Decoupled Trend Learning for GNN-Based Multivariate Time Series Prediction](https://www.sciencedirect.com/science/article/pii/S0031320326009611)

![Pattern Recognition](https://img.shields.io/badge/Pattern%20Recognition%202026-E6F7FF?style=flat&color=0091FF)
![CCF B](https://img.shields.io/badge/CCF%20B-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 9.1](https://img.shields.io/badge/IF%209.1-FFEBC2?style=flat&color=FF9800)

Shaohan Li, Zhenfeng Zhu, Youru Li, Yeyu Yan, Shuai Zheng, **Pengyuan Li**, Yan Zhuang, Yao Zhao

[**Paper**](https://www.sciencedirect.com/science/article/pii/S0031320326009611) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a multi-level decoupled trend learning (MDTL) framework for MTS prediction, which decouples the complex MTS signals at trend and spatial-temporal dependency levels and then fuses them in a flexible way.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TCSVT 2026</div><img src='images/RCAlign.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Revisiting Radar Camera Alignment by Contrastive Learning for 3D Object Detection](#)

![TCSVT](https://img.shields.io/badge/IEEE%20Transactions%20on%20CSVT%202026-E6F7FF?style=flat&color=0091FF)
![CCF B](https://img.shields.io/badge/CCF%20B-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 10.8](https://img.shields.io/badge/IF%2010.8-FFEBC2?style=flat&color=FF9800)

Linhua Kong, Dongxia Chang, Lian Liu, Zisen Kong, **Pengyuan Li**, Yao Zhao

[**Paper**](https://ieeexplore.ieee.org/document/11523464) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel radar camera alignment model called RCAlign based on the sparse BEV alignment methods for 3D object detection.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMM 2026</div><img src='images/ATMCA.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[ATMCA: Augmented Tensorized Consensus Learning for Multi-view Clustering with Anchor-Aligned](#)

![IEEE Transactions on Multimedia](https://img.shields.io/badge/IEEE%20Transactions%20on%20Multimedia%202026-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 9.9](https://img.shields.io/badge/IF%209.9-FFEBC2?style=flat&color=FF9800)

Zisen Kong, **Pengyuan Li**, Dongxia Chang, Yiming Wang, Yao Zhao

[**Paper**](#) | [**Code**](#) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We provide an intuitive solution to the Anchor-Unaligned Problem. The method introduces the reordering alignment mechanism and augmented tensorized consensus learning into the joint optimization
framework.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICME 2026</div><img src='images/IIBalance.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Beyond Forced Modality Balance: Intrinsic Information Budgets for Multimodal Learning](#)、

![IEEE International Conference on Multimedia and Expo 2026](https://img.shields.io/badge/IEEE%20International%20Conference%20on%20Multimedia%20and%20Expo%202026-E6F7FF?style=flat&color=0091FF)
![CCF B](https://img.shields.io/badge/CCF%20B-FFECEC?style=flat&color=FF3333)
![Spotlight](https://img.shields.io/badge/Spotlight-D1FAE3?style=flat&color=00C853)

Zechang Xiong, Da Li*,  Kexin Tang, **Pengyuan Li**, Wenkang Kong, Yulan Hu

[**Paper**](http://arxiv.org/abs/2603.17347) | [**Code**](https://github.com/XiongZechang/IIBalance) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We argue that modality balance should be defined by an intrinsic equilibrium determined by the information capacity of each modality, rather than heuristic equalization. Therefore, we propose IIBalance, a multimodal learning framework for balanced learning  under capacity-aware guidance.
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TKDE 2026</div><img src='images/ARIA.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Tensorial Multi-view Clustering via Alternative Rank Minimization and Inter-view Alignment](https://ieeexplore.ieee.org/document/11403957)

![IEEE Transactions on Knowledge and Data Engineering](https://img.shields.io/badge/IEEE%20Transactions%20on%20Knowledge%20and%20Data%20Engineering%202026-E6F7FF?style=flat&color=0091FF)
![CCF A](https://img.shields.io/badge/CCF%20A-FFECEC?style=flat&color=FF3333)
![JCR Q1](https://img.shields.io/badge/JCR%20Q1-D1FAE3?style=flat&color=00C853)
![IF 11.6](https://img.shields.io/badge/IF%2011.6-FFEBC2?style=flat&color=FF9800)

Zisen Kong, Dongxia Chang*, Yiming Wang, **Pengyuan Li**, Yao Zhao

[**Paper**](https://ieeexplore.ieee.org/document/11403957) | [**Code**](https://github.com/zskong/ARIA) 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We propose a novel rank minimization strategy for tighter rank function approximation. The strategy can effectively utilize the low-rank structure and higher-order
correlations embedded in different views, which helps to generate a discriminative consensus representation.
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Neurocomputing 2025</div><img src='images/BCMVC.jpg' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Bipartite Contrastive Multi-view Clustering with Singular Value Modulation](https://www.sciencedirect.com/science/article/abs/pii/S0925231225022003)

![Neurocomputing](https://img.shields.io/badge/Neurocomputing%202025-E6F7FF?style=flat&color=0091FF)
![CCF C](https://img.shields.io/badge/CCF%20C-FFECEC?style=flat&color=FF3333)
![JCR Q2](https://img.shields.io/badge/JCR%20Q2-D1FAE3?style=flat&color=00C853)
![IF 6.7](https://img.shields.io/badge/IF%206.7-FFEBC2?style=flat&color=FF9800)

Teng Zhang, **Pengyuan Li**, Zisen Kong, Dongxia Chang*, Yao Zhao

<a href='https://www.sciencedirect.com/science/article/abs/pii/S0925231225022003' style='color: #224b8d; font-size: 1em; font-weight: bolder; text-decoration: underline;'>Paper</a> | <a href='https://github.com/zhangt-make/BCMVC' style='color: #224b8d; font-size: 1em; font-weight: bolder; text-decoration: underline;'>Code</a> 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We reformulate contrastive learning as a binary classification problem, avoiding the limitation in previous contrastive methods that heavily depend on naturally paired data. By capturing sample-level and category-level consistency relationships among multiple views, the learned representations are further refined.
</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Neurocomputing 2025</div><img src='images/LGEAC.png' alt="sym" style="height: 240px; width: 100%; max-width: 395px;"></div></div>
<div class='paper-box-text' markdown="1">

[Local Geometry-Enhanced Anchor Learning for Multi-view Clustering](https://www.sciencedirect.com/science/article/abs/pii/S0925231225026256)

![Neurocomputing](https://img.shields.io/badge/Neurocomputing%202025-E6F7FF?style=flat&color=0091FF)
![CCF C](https://img.shields.io/badge/CCF%20C-FFECEC?style=flat&color=FF3333)
![JCR Q2](https://img.shields.io/badge/JCR%20Q2-D1FAE3?style=flat&color=00C853)
![IF 6.7](https://img.shields.io/badge/IF%206.7-FFEBC2?style=flat&color=FF9800)

Zisen Kong, Zhiqiang Fu, Dongxia Chang*, Yiming Wang, **Pengyuan Li**, Yao Zhao

<a href='https://www.sciencedirect.com/science/article/abs/pii/S0925231225026256' style='color: #224b8d; font-size: 1em; font-weight: bolder; text-decoration: underline;'>Paper</a> | <a href='#' style='color: #224b8d; font-size: 1em; font-weight: bolder; text-decoration: underline;'>Code</a> 
<strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- We introduce a coarse-grained anchor learning mechanism that maps each view anchor to the consensus space, effectively improving the expressiveness and learning of the framework.
</div>
</div>


# 🎖 Honors and Awards
- *2026.11* Third Prize of Huawei Cup 8th China Graduate AI Innovation Competition (CGAIC).
- *2026.10* National Scholarship for Postgraduates.
- *2026.04* Supported by Fundamental Research Funds for Central Universities.
- *2025.11* First-class Academic Scholarship of Beijing Jiaotong University.
- *2025.11* Special Scholarship of Beijing Jiaotong University - Jiaokong Technology Scholarship.
- *2023.11* First-class Academic Scholarship of Beijing Jiaotong University. 
- *2023.06* Outstanding Undergraduate Graduates, Hebei Province.
- *2022.10* National Bronze Award of the 2022 China University Computer Competition - Team Programming Ladder Competition.
- *2022.10* National Bronze Award of China Computer Design Contest 2022.

# 📌 Services
## Conferences 
- Reviewer: NeurIPS/ICML/ICLR/WWW/CVPR/AAAI/ACM MM

## Journal
- Reviewer: IEEE TPAMI/TIP/TKDE/TCYB/TNNLS/TMM, PR, Neurocomputing 

# 📖 Educations
- *2024.06 - now*, Ph.D. Student @ Beijing Jiaotong University, supervised by Prof. Dongxia Chang.
- *2023.09 - 2024.06*, Master Student @ Beijing Jiaotong University, supervised by Prof. Dongxia Chang.

# 💻 Internships
- *2023.03 - 2023.06*, [PCITC](http://www.pcitc.com/), China.




