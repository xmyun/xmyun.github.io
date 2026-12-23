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

<!-- We have multiple openings for PhD and Master's students! -->

<span class='anchor' id='about-me'></span>

<span style="color: red; font-size: 24px; font-weight: bold;">NEWS:</span> 
<span style="color: red; font-weight: bold;">We have multiple openings for PhD and Master's students! Please feel free to reach out via email at xuemeng@sdu.edu.cn or xuem.yun@gmail.com.</span>

<span style="color: red; font-weight: bold;">课题组招收2027年秋季入学博士研究生，2027年秋季硕士研究生，欢迎本科生提前进组学习！</span>

Welcome! I am currently a tenure-track professor in the School of Computer Science and Technology at <a href='https://www.en.sdu.edu.cn/'>Shandong University</a>, working with <a href='https://scholar.google.com/citations?user=O1yGhH0AAAAJ&hl=en'>Prof. Xiuzhen Cheng</a>. Prior to SDU, I was a Post-doctoral Fellow at <a href='https://hkust.edu.hk/'>the Hong Kong University of Science and Technology (HKUST)</a>, under the guidance of <a href='https://scholar.google.com/citations?user=XTlaQMkAAAAJ&hl=zh-CN'>Prof. Qian Zhang</a>. Prior to HKUST, I received my Ph.D. in Computer Science from <a href='https://www.whu.edu.cn/'>Wuhan University (WHU)</a> in 2022, under the supervision of <a href='https://scholar.google.com/citations?user=ax6CbMgAAAAJ'>Prof. Yanjiao Chen</a>. I also obtained my master's degree from WHU. Additionally, I spent my senior year as a visiting student at the <a href='https://usslab.org/'> USSLAb</a> of <a href='https://www.zju.edu.cn/'>Zhejiang University (ZJU)</a>. 

My research focuses on AI for healthcare and ubiquitous computing. I develop computational methods and intelligent systems for early screening, clinical decision support, and long-term care, with an emphasis on patient privacy and model robustness.

薛梦，山东大学计算机科学与技术学院研究员，齐鲁青年学者，辅助生殖与生育健康教育部重点实验室成员。主要研究方向为智能健康计算与医疗人工智能，致力于开发支持疾病早期筛查、辅助诊断与长期健康管理的计算方法和智能系统。发表CCF A 类论文 16 篇，获得国家发明专利授权2项。主持山东省自然科学基金重大基础研究项目课题和青年项目。现任中国计算机学会普适计算专委会执行委员，担任WWW‘26会议程序委员会委员，以及UbiComp/IMWUT’25，UbiComp/IMWUT’24、ACM Health、TMC、TDSC、TIFS、Neural Networks、IST、Network等知名会议/期刊的审稿人。

# 🔥 News 
- *2026.12*: &nbsp; Serving as a Guest Editor for the Special Issue “Wearable and Wireless Sensing for Physiological and Health Monitoring” in Biosensors.
- *2026.11*: &nbsp; 🎉🎉 One paper is accepted by ACM MobiCom 2027 (CCF A)! 
- *2026.09*: &nbsp; 🎉🎉 One paper is accepted by UbiComp/IMWUT 2027 (CCF A)! 
- *2026.08*: &nbsp; Invited to serve on the TPC for IEEE PIC 2026. 
- *2026.08*: &nbsp;🎉🎉 One paper is accepted by EMNLP 2026 (CCF B, main conference)! 
- *2026.08*: &nbsp;🎉🎉 One paper is accepted by IEEE TMC 2026 (CCF A)! 
- *2026.07*: &nbsp; Major Basic Research Program granted by Shandong Natural Science Foundation
- *2026.07*: &nbsp; Youth Fund (Category C) granted by Shandong Natural Science Foundation 
- *2026.06*: &nbsp;🎉🎉 One paper is accepted by ACM MobiCom 2026 (CCF A)! 
- *2026.01*: &nbsp; Made it to Qingdao! Officially starting at SDU! 
- *2025.11*: &nbsp; Invited to serve on the TPC for ACM WWW 2026. 
- *2025.09*: &nbsp;🎉🎉 One paper is accepted by IEEE TDSC 2025 (CCF A)! 
- *2025.09*: &nbsp;🎉🎉 Starting January 2026, I will be joining the School of Computer Science and Technology at Shandong University as a Tenure-Track Professor.
- *2025.08*: &nbsp;🎉🎉 ACM MobiCom 2025 has accepted two of our papers! 
- *2025.03*: &nbsp;🎉🎉 One paper is accepted by ACM Ubicomp/IMWUT 2025 (CCF A)! 
- *2024.09*: &nbsp;🎉🎉 One paper is accepted by IEEE TDSC 2024 (CCF A)! 
- *2023.10*: &nbsp;🎉🎉 One paper is accepted by ACM Ubicomp 2024 (CCF A)! 

# 📝 Publications 
<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">UbiComp/IMWUT 2027</div><img src='images/EEG-LLaVA.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[EEG-LLaVA: A Low-Cost Wearable SSVEP-EEG System with LLM-Driven Interpretable Glaucoma Screening](https://dl.acm.org/doi/abs/10.1145/3795866.3844160)

**Meng Xue**, Abdulla Sawut, Pengfei Hu, Yizhen Zhang, Yanni Yang, Changzheng Chen, Qian Zhang, Xiuzhen Cheng
- [**Teaser video**](https://www.youtube.com/watch?v=TDs3lccerdM)  [**Dataset**](https://zenodo.org/records/19689189) [**Code**]( https://github.com/eeg-llava/EEG-LLaVA) 
- In this work, We present EEG-LLaVA, a multimodal system that combines this wearable front-end with EEG encoders, MLP projectors and a Qwen3-0.6B decoder, for glaucoma screening.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">MobiCom 2026</div><img src='images/TulipTender.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[TulipTender: A Mobile 3D Parkinson’s Disease Assessment System Using a Single Camera](https://dl.acm.org/doi/abs/10.1145/3795866.3844160)

**Meng Xue**, Yizhen Zhang, HY Wong, Yanni Yang,GHF Chan, YF Cheung, Nancy Y Ip, and Qian Zhang
- [**Teaser video**](https://youtu.be/NZRGu1sd-us)  [**Dataset**](https://zenodo.org/records/17964593) 
- In this work, we present TulipTender, a mobile 3D Parkinson’s Disease assessment system using a single camera.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">TDSC 2025</div><img src='images/Megatron.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Megatron: Evasive Clean-Label Backdoor Attacks against Vision Transformer](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11154976&casa_token=1bFQJa-SR6wAAAAA:l2_oObjJ3FV3yjAqaYQxetVQpZTB-j0Xd_eZZsAl22D_oiEpF-41BcOKbc_WMrn-vE-WSNPiW04&tag=1)

Xueluan Gong, Bowei Tian, **Meng Xue^**(Corresponding), Shuaike Li, Yanjiao Chen, Qian Wang
- In this work, we propose MEGATRON, an evasive clean-label backdoor attack against vision transformers, where the attacker injects the backdoor without manipulating the data-labeling process.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">MobiCom 2025</div><img src='images/Blinic.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Home-based Dry Eye Assessment via Blink Kinematics Using mmWave and Clinical Knowledge Distillation](https://dl.acm.org/doi/abs/10.1145/3680207.3765268)

**Meng Xue**, Wentao Xie, Zuohuizi Yi, Zhilong Zhang, Shumao Wu, Yinan Zhu, Qian Zhang, Changzheng Chen
- In this work, we present Blinic, a contactless system leveraging commercial millimeter-wave (mmWave) radar to predict precise TBUT values and assess DED severity grades at home.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">MobiCom 2025</div><img src='images/VLM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DD-LIVM: Pioneering Cross-Domain Photovoltaic Defect Detection Using Large Infrared-Visible Model
](https://dl.acm.org/doi/abs/10.1145/3680207.3765266)

Yinan Zhu, **Meng Xue**, Haiyan Hu, Cong Zhang, Xiaoyi Fan, Qian Zhang
- In this work, we present the first large infrared-visible model DD-LIVM to enable cross-domain defect detection.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">Ubicomp/IMWUT 2025</div><img src='images/MobHAR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MobHAR: Source-free Knowledge Transfer for Human Activity Recognition on Mobile Devices](https://www.ubicomp.org/ubicomp-iswc-2025/)

**Meng Xue**, Yinan Zhu, Wentao Xie, Zhixian Wang, Yanjiao Chen, Kui Jiang, and Qian Zhang
- [**Code**](https://github.com/xmyun/Phar) 
- In this work, we present a novel source-free domain adaptation framework for HAR that effectively handles substantial domain discrepancies across different datasets. Our approach introduces two key innovations: (1) a Discriminative Information Gramian (DIG) method that quantifies the relationship between target-domain samples and the source domain without requiring access to source data, and (2) an unsupervised domain generalization technique that ensures consistent feature extraction across augmented data samples, enhancing the model’s effectiveness in the target domain. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ubicomp 2024</div><img src='images/SDE-img.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SDE: Early Screening for Dry Eye Disease with Wireless Signals](https://programs.sigchi.org/ubicomp-iswc/2024/program/content/174703/)

**Meng Xue**, Yuyang Zeng, Shengkang Gu, Qian Zhang, Bowei Tian, and Changzheng Chen 
- [**Demo**](https://dl.acm.org/doi/abs/10.1145/3631438) 

- In this paper, we propose SDE, a contactless, convenient, and ubiquitous DED screening system based on RF signals. By constructing frame chirps variance, we extract fine-grained spontaneous blinking action from RF signals.
</div>
</div>

<div class='paper-box'><div class='paper-box-image' style="text-align: center;"><div><div class="badge">TDSC 2024</div><img src='images/Artemis.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">

[ARTEMIS: Defending against Backdoor Attacks via Distribution Shift](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10702439)

**Meng Xue**, Zhixian Wang, Qian Zhang, Xueluan Gong, Zhihang Liu, and Yanjiao Chen 
- [**Code**](https://github.com/xmyun/Artemis) 
- In this work, we propose a novel backdoor defense approach called ARTEMIS, which utilizes distribution shifts to eliminate the discrepancy between poisoned and benign samples in the feature space. Additionally, ARTEMIS learns from domain-invariant features after the shift. 
</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ubicomp 2023</div><img src='images/Echo.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Echo: Reverberation-based Fast Black-Box Adversarial Attacks on Intelligent Audio Systems](https://dl.acm.org/doi/pdf/10.1145/3534599)

**Meng Xue**, Peng Kuang, Xueluan Gong, Qian ZHANG, and Yanjiao Chen
- [**Projects**](https://echodisplay.github.io/)
- In this paper, we propose a physical adversarial attack that exploits reverberation, a natural indoor acoustic effect, to realize imperceptible, fast, and targeted black-box attacks. Moreover, we generate reverberation-alike perturbations that blend naturally with the original voice sample. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ubicomp 2022</div><img src='images/WetRa.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Wet-Ra: Monitoring Diapers Wetness with Wireless Signals](https://dl.acm.org/doi/pdf/10.1145/3534599)

**Meng Xue**, Yanjiao Chen, Xueluan Gong, Jian Zhang, and Chunkai Fan
- [**Presentaion**](https://www.youtube.com/watch?v=_HmM2UIYrUI) 
- Diaper wetness monitoring is essential in various situations (e.g., babies and patients) to guarantee hygiene and avoid embarrassment. In this paper, we introduce Wet-Ra, a contactless, ubiquitous, and user-friendly diaper wetness monitoring system based on RF signals. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Ubicomp 2021</div><img src='images/ChestLive.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ChestLive: Fortifying Voice-based Authentication with Chest Motion Biometric on Smart Devices](https://dl.acm.org/doi/abs/10.1145/3494962)

Yanjiao Chen, **Meng Xue**, Jian Zhang, Qianyun Guan, Zhiyuan Wang, Qian Zhang, and Wei Wang
- In this paper, we propose to leverage the distinctive chest motions during speaking to establish a secure multi-factor authentication system, named ChestLive. We use acoustic sensing to monitor chest motions with a built-in speaker and microphone on smartphones.  
</div>
</div>


[Meta-Learning for Human-Centered Wireless Sensing: Architecture, Applications, and Challenges](https://ieeexplore.ieee.org/abstract/document/9846941/). **Xue, Meng**, Yanjiao Chen, Xueluan Gong, Houze Cao, Jian Zhang, and Qian Zhang. *IEEE Network*, 2022.

[DetectDUI: An In-Car Detection System for Drink Driving and BACs](https://ieeexplore.ieee.org/abstract/document/9626572). Yanjiao Chen, **Meng Xue**, Jian Zhang, Runmin Ou, Qian Zhang, Peng Kuang. *IEEE/ACM TON*, 2021.

[D-DAE: Defense-Penetrating Model Extraction Attacks](https://ieeexplore.ieee.org/abstract/document/10179406). Yanjiao Chen, Rui Guan, Xueluan Gong, Jianshuo Dong, **Meng Xue**. *IEEE Symposium on Security and Privacy*, 2023.

[Kaleidoscope: Physical Backdoor Attacks against Deep Neural Networks with RGB Filters](https://ieeexplore.ieee.org/abstract/document/10024758). Xueluan Gong, Ziyao Wang, Yanjiao Chen, **Meng Xue**, Qian Wang, Yuzhe Gu. *IEEE TDSC*, 2023.

# Grants
- PI, NSF of Shandong, Youth Fund (Category C), 2026
- Co-PI, NSF of Shandong (山东省重大基础研究), 2026

# Teaching
Course Instructor
- Computer Networks, 2026, Fall
  
Teaching Assistant
- Operating Systems, at Zhejiang University.
- Computer Networks, at Wuhan University, 2019.09 - 2020.01

# 🎖 Honors and Awards
- *2025.12* HKUST Research Travel Grant, HKUST. 
- *2024.09* HKUST Research Travel Grant, HKUST. 
- *2022.10* Academic Innovation Scholarship, WuHan University. 

# 📖 Educations
- *2022.09 - now*, Hong Kong University of Science and Technology.
- *2021.05 - 2022.04*, Zhejiang university (Visiting).
- *2017.09 - 2022.06*, Wuhan University. 

# 💬 Services
- Technical Program Committee: ACM WWW 2026.
- Technical Program Committee: IEEE PIC 2026.
- Reviewer of IMWUT/Ubicomp.
- Reviewer of ACM Transactions on Computing for Healthcare.
- Reviewer of IEEE Transactions on Mobile Computing.
- Reviewer of IEEE Transactions on Information Forensics and Security.
- Reviewer of IEEE Transactions on Dependable and Secure.
- Reviewer of Information and Software Technology, IST.
- Reviewer of Neural Networks.
- Reviewer of Journal of Information Security and Applications. 
- Reviewer of IEEE network.
# 💻 Internships
- *2018.06 - 2018.09*, [Huawei](https://github.com/), China.

<a href="https://info.flagcounter.com/sgpY"><img src="https://s01.flagcounter.com/count2/sgpY/bg_FFFFFF/txt_000000/border_CCCCCC/columns_2/maxflags_10/viewers_0/labels_0/pageviews_0/flags_0/percent_0/" alt="Flag Counter" border="0"></a>


