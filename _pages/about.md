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


<div class="collaboration-banner">
  <div class="collaboration-banner__header">
    <div class="collaboration-banner__badge">Open for Collaboration</div>
    <a class="collaboration-banner__details" target="_self" href="{{ '/compute/' | relative_url }}" aria-label="More details about compute resources">More details <span aria-hidden="true">&rarr;</span></a>
  </div>
  <p class="collaboration-banner__lead">The Institute of Science Tokyo provides access to up to <span class="collaboration-banner__highlight">128 NVIDIA H100 GPUs</span> through TSUBAME4.0, with compute credits allocated by our lab for open-ended research and collaboration.</p>
  <p class="collaboration-banner__text">I am actively seeking close collaborations with both academia and industry. If this aligns with your interests, please feel free to reach out.</p>
</div>
Hi, I'm Xuhan Sheng (盛 栩涵), an AI Ph.D. student at the [Institute of Science Tokyo](https://www.isct.ac.jp/en/) (formerly Tokyo Institute of Technology), advised by Prof. [Rio Yokota](https://www.rio.gsic.titech.ac.jp/). I received my Master's degree from [Peking University](https://www.pku.edu.cn/), advised by Prof. [Jian ZHANG](https://jianzhang.tech/), and my Bachelor's degree in Artificial Intelligence from [Dalian University of Technology](https://en.dlut.edu.cn/), advised by Prof. [Xu JIA](https://stephenjia.github.io/).

My research background includes diffusion models, memory-efficient training and inference, vision-language models, and video data pipelines. My previous research includes **OmniSSR (ECCV 2024 Oral, co-first author)** and panoramic image-to-video generation. I am currently a **World Model Research Intern at Xiaomi Auto (Shanghai team)**.

I am exploring future research directions in **video generation, AI agents, and large language models**, and am seeking **long-term research internships** in these areas. I am available for on-site internships in China and Tokyo, Japan, and will also consider opportunities in the United States. Start date is flexible; working hours depend on local requirements and company policy. [View my CV](/resume/).

I am always open to academic and industry collaborations. Feel free to reach out.

<span class='anchor' id='news'></span>
# 🔥 News
- *2026.12*: 🎉 **First-author**: 1 paper ("PanoForcing") accepted at ICLR 2027. Three years later, my second first-author paper is finally in. Sadly, the peer review community is falling apart...
- *2026.10*: 🎓 Started my Ph.D. in AI at Institute of Science Tokyo, advised by Prof. Rio Yokota.
- *2026.08*: 💼 Joined Xiaomi Auto as a research intern, developing video super-resolution for **World Model 2.0**.
- *2026.03*: 💼 Started my internship at Tencent IEG (Game AI Engine Department).
- *2025.09*: 🎉 **Collaboration**: 1 paper accepted in PRCV 2025.
- *2025.08*: 🎉 **Collaboration**: 1 paper accepted in IJCV 2025.
- *2025.06*: 🎉 **Collaboration**: 1 paper accepted in ICME 2025 for <font color=Red>oral presentation</font>.
- *2025.05*: 💼 Started my internship at OPPO Research Institute (AI Talent Program).
- *2024.09*: 🎉 **First-author**: 1 paper ("OmniSSR") accepted in ECCV 2024 for <font color=Red>oral presentation</font>.
- *2023.06*: 🏆 **Collaboration**: 1 work won the "NTIRE 2023 Challenge on 360deg Omnidirectional Image Super-Resolution track" championship.

<span class='anchor' id='experience'></span>
# 💼 Industry Experience

<div class="experience-box">
    <div class="experience-box-logo">
        <div class="experience-logo-card">
            <img src="/images/logo/xiaomi_logo.webp" alt="Xiaomi Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong>Xiaomi Auto</strong>, Shanghai Team</p>
        <p class="experience-meta"><strong>2026.08 - Present</strong> · World Model Research Intern</p>
        <ul class="experience-bullets">
            <li>Contributing to <a href="https://arxiv.org/abs/2611.01677"><strong>Xiaomi Auto World Model 2.0</strong></a>, with primary responsibility for <strong>video super-resolution</strong>.</li>
        </ul>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo">
        <div class="experience-logo-card">
            <img src="/images/logo/tencent_logo.png" alt="Tencent Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong>Tencent, IEG</strong>, Game AI Engine Department</p>
        <p class="experience-meta"><strong>2026.03 - 2026.06</strong> · Algorithm Intern</p>
        <ul class="experience-bullets">
            <li><strong>Qwen-Image-based image enhancement</strong> for game content and production-level visual assets.</li>
            <li>Built <strong>data-pipeline operators for video generative models</strong>; developed a <strong>streaming shot-segmentation operator</strong> that splits long videos into single-shot clips.</li>
        </ul>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo experience-box-logo--wide">
        <div class="experience-logo-card">
            <img src="/images/logo/oppo_logo.png" alt="OPPO Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong>OPPO Research Institute</strong></p>
        <p class="experience-meta"><strong>2025.05 - 2025.09</strong> · Imaging Algorithm Engineer Intern</p>
        <p>Worked on <strong>vision-language models</strong> for assisting <strong>AI-based image enhancement</strong>. Advisor: Prof. <a href="https://www4.comp.polyu.edu.hk/~cslzhang/">Lei Zhang</a>.</p>
    </div>
</div>

<span class='anchor' id='research-interests'></span>
# 🔬 Research Interests

- **Interactive Long-Video Generation**: Post-training and distillation for controllable video world models with long-horizon consistency.
- **3D Spatial Memory for World Models**: Explicit, updatable scene memory to preserve object identity, scene geometry, and occlusion consistency across camera motion and interactions.
- **World Models for Visual Reasoning**: Modeling physical and causal dynamics to predict future states and evaluate action outcomes.

<span class='anchor' id='projects'></span>
# 🚀 Projects

{% include publication-list.html data=site.data.projects %}

<span class='anchor' id='publications'></span>
# 📑 Publications

(*: indicates equal contribution; #: indicates corresponding author)

{% include publication-list.html %}

<span class='anchor' id='educations'></span>
# 🎓 Educations

<div class="experience-box">
    <div class="experience-box-logo">
        <div class="experience-logo-card">
            <img src="/images/logo/science_tokyo_logo.png" alt="Institute of Science Tokyo Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong><a href="https://www.isct.ac.jp/en/">Institute of Science Tokyo</a></strong>, Department of Computer Science</p>
        <p class="experience-meta"><strong>2026.10 - Present</strong> · Ph.D. Student</p>
        <p>Advisor: Prof. <a href="https://www.rio.gsic.titech.ac.jp/">Rio Yokota</a></p>
    </div>
</div>
<div class="experience-box">
    <div class="experience-box-logo">
        <div class="experience-logo-card">
            <img src="/images/logo/pku_logo.png" alt="Peking University Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong><a href="https://english.pku.edu.cn/">Peking University</a></strong>, <a href="https://villa.jianzhang.tech/">VILLA Lab</a></p>
        <p class="experience-meta"><strong>2023.09 - 2026.06</strong> · Master Student</p>
        <p>Advisor: Prof. <a href="https://jianzhang.tech/">Jian ZHANG</a>; GPA: 3.87/4.00</p>
    </div>
</div>

<div class="experience-box">
    <div class="experience-box-logo">
        <div class="experience-logo-card">
            <img src="/images/logo/dut_logo.png" alt="DUT Logo">
        </div>
    </div>
    <div class="experience-box-text">
        <p class="experience-title"><strong><a href="https://en.dlut.edu.cn/">Dalian University of Technology</a></strong></p>
        <p class="experience-meta"><strong>2019.09 - 2023.06</strong> · Bachelor Student</p>
        <p>Advisor: Prof. <a href="https://stephenjia.github.io/">Xu JIA</a>; GPA: 4.17/5.00</p>
    </div>
</div>

<span class='anchor' id='awards'></span>
# 🏅 Honors and Awards

- *2026* · [Science Tokyo SPRING (Doctoral Support Program)](https://www.spring-boost.i.isct.ac.jp/topics/141984/) · Institute of Science Tokyo
- *2026* · JASSO Scholarship · Japan Student Services Organization
- *2024* · Academic Excellence Award · Peking University
- *2023* · University-level Outstanding Graduate · Dalian University of Technology
- *2022* · First-class Academic Excellence Scholarship · Dalian University of Technology
- *2021* · Second-class Academic Excellence Scholarship · Dalian University of Technology
- *2020* · First-class Academic Excellence Scholarship · Dalian University of Technology

<span class='anchor' id='hobbies'></span>
# 😊 Hobbies

<p style="margin: 0.2rem 0 0.8rem; font-size: 0.9rem; opacity: 0.8;"><em>Click image to zoom.</em></p>

I love playing flutes (Irish flute, Boehm flute, Shakuhachi). I love Hatsune Miku. I am learning Cantonese.

<div class="hobbies-gallery">
    <figure>
        <a href="/images/hobbies/kyuudou.jpg" aria-label="Open Kyudo image">
        <img src="/images/hobbies/kyuudou.jpg" alt="Kyudo beginner certificate" loading="lazy" decoding="async">
        </a>
        <figcaption>Kyudo beginner certificate</figcaption>
    </figure>
    <figure>
        <a href="/images/hobbies/miku.jpg" aria-label="Open Hatsune Miku image">
        <img src="/images/hobbies/miku.jpg" alt="Hatsune Miku" loading="lazy" decoding="async">
        </a>
        <figcaption>39 for supporting Miku!</figcaption>
    </figure>
    <figure>
        <a href="/images/hobbies/piccolo.jpg" aria-label="Open Piccolo image">
        <img src="/images/hobbies/piccolo.jpg" alt="Piccolo" loading="lazy" decoding="async">
        </a>
        <figcaption>Piccolo</figcaption>
    </figure>
    <figure>
        <a href="/images/hobbies/YFL-411.jpg" aria-label="Open Yamaha YFL-411 image">
        <img src="/images/hobbies/YFL-411.jpg" alt="YFL-411" loading="lazy" decoding="async">
        </a>
        <figcaption>Yamaha YFL-411</figcaption>
    </figure>
</div>
