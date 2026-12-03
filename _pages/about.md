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

<div class="lang-en" markdown="1">

I am an undergraduate student at Shantou University, majoring in Data Science and Big Data Technology.

</div>

<div class="lang-zh" markdown="1">

我是汕头大学数据科学与大数据技术专业的本科生。

</div>

<span class='anchor' id='research-interests'></span>

<div class="lang-en" markdown="1">

# Research Interests

Embodied AI; VLA Models; Robot Data; Multimodal Learning

</div>

<div class="lang-zh" markdown="1">

# 研究兴趣

具身智能；VLA 模型；机器人数据；多模态学习

</div>

<span class='anchor' id='education'></span>

<div class="lang-en" markdown="1">

# Education & Work Experience

**Shantou University**, Shantou, China | Sep 2023 - Present

- Bachelor of Science in Data Science and Big Data Technology
- Cumulative GPA: 89.50/100
- Selected Courses: Machine Learning; Statistical Learning Method; Multi-source Information Fusion; Linear Algebra; Probability and Statistics; Advanced Calculus; Python Programming Practice, etc.

**University of Cambridge**, Cambridge, UK | 21 Jul 2024 - 3 Aug 2024

- Deep Learning Summer Programme
- Cumulative GPA: 3.9/4.00

**SLAI & HKUST** | 10 Jul 2026 — Present

- Research Assistant (RA), Advisor: Prof. Ziqi Wang

</div>

<div class="lang-zh" markdown="1">

# 教育与工作经历

**汕头大学**，中国汕头 | 2023 年 9 月 - 至今

- 理学学士，数据科学与大数据技术专业
- 累计 GPA：89.50/100
- 部分修读课程：机器学习；统计学习方法；多源信息融合；线性代数；概率与统计；高等数学；Python 程序设计实践 等

**剑桥大学**，英国剑桥 | 2024 年 7 月 21 日 - 8 月 3 日

- 深度学习暑期项目
- GPA：3.9/4.00

**深圳河套学院（SLAI）& 香港科技大学（HKUST）** | 2026 年 7 月 10 日 - 至今

- 研究助理（RA），导师：Ziqi Wang 教授

</div>

<span class='anchor' id='research-experience'></span>

<div class="lang-en" markdown="1">

# Research Experience

### RoboSift: An Open Data Processing Pipeline for Raw Robot Data | SLAI & HKUST

*Mentor: Prof. Ziqi Wang* | Jul 2026 - March 2027

- Developed an automated robot-data processing pipeline for long-horizon task analysis and VLA data curation, integrating success assessment, temporal subtask segmentation, and retry discovery.
- Built an action-quality assessment pipeline for identifying and filtering low-quality data; incorporated quality- and retry-based weighting into downstream VLA training.
- Used subtask labels and success assessments in a **System 2 framework** to guide downstream VLA execution, connecting process-level annotations to action-policy supervision and task progression.
- Evaluated downstream VLA performance in **RoboCasa365 simulation** and on the **Galaxea R1Pro robot**; observed improvements in both simulated and real-world settings.

### HorizonBridge: Fusing Frozen VLA Policies in Action Space with Cross-Horizon Context | SLAI

*Independent Research Project* | Oct 2026 - Jan 2027

- Developed a lightweight module that fuses heterogeneous frozen VLA policies in a shared executable action space; introduced context from the non-overlapping tail of longer-horizon predictions to guide current action fusion.
- Evaluated policy pairs spanning flow matching, diffusion, direct regression, and autoregressive generation on **LIBERO** and **RoboCasa365**; achieved higher success rates than evaluated policy-combination baselines at lower fusion-training cost.
- Conducted representation probing, condition-matched context interventions, and recorded-action replay to examine which contextual signals influence fusion and how they affect execution.

### DynCo: Multi-Model Collaboration via Dynamic Communication Protocols | Shantou University

*Mentor: Zhen Wang* | Nov 2025 - Present

- Designed a dynamic communication protocol that alternates optimization of protocol and member-model parameters, allowing the interaction mechanism to adapt during collaborative training.
- Evaluated the framework across robotic VLA tasks, constitutive modeling, and medical imaging, including SmolVLA–VLA-Adapter collaboration on **LIBERO**; improved collaborative outputs and individual members relative to their independently trained baselines.

### Multi-level Context-aware Reasoning and Multimodality for Visual Emotion Analysis | Shantou University

*First Author, Mentor: Rui Li* | Apr 2025 - Jan 2026

- Designed a multi-level context-aware framework that generates sentiment-stimuli descriptions with a VLM and fuses textual and visual representations using RoBERTa and ViT.
- Incorporated knowledge from affective science and psychology into textual representations to capture dispersed emotional cues; analyzed dataset bias and compared fusion strategies under a unified evaluation protocol.
- Achieved state-of-the-art performance on multiple evaluated datasets and led manuscript preparation, experimental analysis, and result visualization.

### Multistage Physics Constrained Neural Constitutive Modeling via Thermodynamic Law Reformulation | Shantou University

*Third Author, Mentor: Zhen Wang* | Jul 2024 - Sep 2025

- Translated the first and second laws of thermodynamics into data, architectural, and output constraints for a GRU–MLP constitutive model, targeting physically consistent prediction of history-dependent material responses.
- Implemented MLP, RNN, and PINN baselines and ablation studies; contributed to the Method and Experiments sections of the manuscript.

</div>

<div class="lang-zh" markdown="1">

# 研究经历

### RoboSift: An Open Data Processing Pipeline for Raw Robot Data | SLAI & HKUST

*导师：Ziqi Wang 教授* | 2026 年 7 月 - 2027 年 3 月

- 机器人的训练数据质量，往往是机器人策略好坏的重要决定标准。如何搭建一套 0 人工参与、全自动化、可 scale up 的数据处理 pipeline，成为了一个重要命题。
- 设计和搭建了两条数据处理管线：a. 数据标注管线，包括 success judgement、subtask segmentation 和 retry discovery；b. 数据质量检测管线，包括动作质量检测与坏数据的过滤。
- 为了探究该处理管线对下游 VLA 的实际作用，完成了仿真（RoboCasa365）以及真机（Galaxea R1Pro）两个主要实验：用降权训练，把数据质量低的数据降权学习，以及 retry 段的降权学习；同时用 System 2，将数据标注的 subtask 和 success judgement 用于指导下游 VLA 执行。该方法在真机和仿真中取得一定提升。

### HorizonBridge: Fusing Frozen VLA Policies in Action Space with Cross-Horizon Context | SLAI

*独立研究项目* | 2026 年 10 月 - 2027 年 1 月

- 不同的机器人策略可能具有互补能力，如果重新联合训练，有很大的处理模型结构、算力等成本。如何以一种轻量且有效的方式来联合这些模型，并最大化模型之间的互补能力，成为了一个重要命题。
- 设计了一个轻量化模块，仅在 action space 上对不同模型进行快速融合，并且可以有效利用较长 horizon 的模型表达的信息，实现模型之间的高效融合。
- 在 flow-based、diffusion-based、direct-regression、auto-regression 等不同 generation mode 的 VLA policy 上都进行了应用，并都相较于独立模型的预测有提升。
- 还结合表征探测、条件匹配的上下文干预与历史动作回放，分析了 Cross-Horizon Context 对于模型融合的引导作用，分析了该信息究竟在哪些方面作用、作用的机制是什么。

### DynCo: Multi-Model Collaboration via Dynamic Communication Protocols | Shantou University

*导师：Zhen Wang* | 2025 年 11 月 - 至今

- 当前大模型堆算力已经达到一个瓶颈，而现有的小模型策略能力特点异构。能否设计一个有效且能高效利用每个小模型特长的交流协议，成为了一个有效节约算力资源的方案与模型未来的新发展范式。
- 受到人类语言与交流的启发，设计了一种"动态交流协议"，交替优化通信协议与模型参数，让交互机制本身参与学习。
- 在本构建模、医学影像与机器人 VLA 这三个领域内验证了该框架。在 VLA 领域，用 SmolVLA 和 VLA-Adapter 这两个异构模型在 LIBERO 上完成实验。实验表明，协作输出优于各成员独立训练的结果，同时参与协作的成员模型也相对各自的独立训练基线获得性能提升。

### Multi-level Context-aware Reasoning and Multimodality for Visual Emotion Analysis | Shantou University

*第一作者，导师：Rui Li* | 2025 年 4 月 - 2026 年 1 月

- 图像中的情感线索分散，图文语义对齐不足，限制了模型对情感及其成因的理解。
- 设计多层上下文推理与图文融合框架，结合情感科学和心理学知识，利用 VLM 生成情感线索描述，并通过 RoBERTa 与 ViT 融合文本和视觉信息。
- 在多个公开视觉情感数据集上开展基线比较与融合策略评估，取得 SOTA 表现。

### Multistage Physics Constrained Neural Constitutive Modeling via Thermodynamic Law Reformulation | Shantou University

*第三作者，导师：Zhen Wang* | 2024 年 7 月 - 2025 年 9 月

- 数据驱动本构模型难以兼顾预测精度与物理一致性，需要将热力学定律转化为适合神经网络学习的约束。
- 构建基于 GRU–MLP 的多阶段物理约束框架，将热力学第一、第二定律融入数据筛选、网络结构和输出损失，学习具有历史依赖的材料响应。
- 搭建 MLP、RNN 和 PINN 基线，通过对比与消融实验，验证多阶段约束对预测精度、稳定性及热力学一致性的改善。

</div>

<span class='anchor' id='works'></span>

<div class="lang-en" markdown="1">

# Works

<div class='paper-box'>
  <div class='paper-box-image'>
    <div class="paper-box-gallery">
      <div class="badge">AI Learning System</div>
      <a href="https://github.com/Raymond-Mak/Black_Dog/">
        <img src='images/black-dog-framework.en.png' alt="Black Dog workflow: course materials, expert mental models, guided study, and adaptive practice with answer history" width="100%">
      </a>
      <a href="https://github.com/Raymond-Mak/Black_Dog/">
        <img src='images/black-dog-modes.en.png' alt="Black Dog learning modes: Expert Mental Models and Final Exam, with a shared study, practice, and review loop" width="100%" loading="lazy">
      </a>
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Black Dog: Expert Mental Models × AI-Powered Learning Loops](https://github.com/Raymond-Mak/Black_Dog/)

**Zonghui Mai**

*Personal Project / AI Learning System*

- Developed an AI learning system inspired by an account of an MIT student's 48-hour study method. Black Dog extracts expert mental models from course materials to explain how experts frame problems, identify relevant variables, and reason through solutions, helping learners understand the underlying principles.
- Automated the generation of illustrated learning sessions organized around these models. Each session progresses from foundational concepts to worked examples and applications, without manual content authoring or lesson sequencing.
- Implemented an adaptive learning loop covering question generation, learner responses, grading, and answer history. The system uses past performance to identify gaps in understanding and generate targeted follow-up practice.
- Integrated Top-K retrieval to ground Black Dog Assistant, learning sessions, and practice questions in relevant passages from user-provided materials, reducing the risk of hallucinations.
- Designed Final Exam mode for university students. It generates an exam outline from the topics supplied by the learner, then uses that outline to guide mental models, learning sessions, practice questions, and tutor responses.

I used Black Dog to review *Algorithm Design and Analysis* in five days and scored 95/100 on the final exam.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Survey / Notes</div><img src='images/3methods.jpg' alt="Visual Emotion Analysis Survey" width="100%"></div></div>

<div class='paper-box-text' markdown="1">

[Visual Emotion Analysis: Notes, Bottlenecks, and Future Directions](files/VEA_survey.pdf)

**Zonghui Mai**

*Personal Survey / Research Notes* - Unpublished (2026)

- A self-driven survey and research note that summarizes how Visual Emotion Analysis (VEA) has evolved from visual-only methods to language-assisted and VLM-assisted paradigms.
- Organizes the field from a practitioner's perspective, with emphasis on why language helps, how prompts and multimodal fusion affect performance, and where current methods still fail.
- Distills key open challenges (e.g., label ambiguity, limited supervision semantics, reasoning quality) and motivates future directions toward richer context-aware sentiment-stimuli reasoning.

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">Course Project</div>
      <img src='images/ai_agent.png' alt="Multi-Agent Ultrasound Diagnostic Assistant Pipeline" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Multi-Agent Ultrasound AI Assistant](files/demo_video.mp4)

**Team Project** | *Software Design Course, Shantou University*

*Course Project / Full-Stack AI System Prototype* - 2025

- Built an end-to-end ultrasound case interpretation system covering **case creation → image upload → AI analysis → result saving → report generation → PDF export**.
- Designed a **5-agent collaborative pipeline** (**Result Parser / Feature Extractor / Diagnosis Analyzer / Report Generator / Report Refiner**) to transform model outputs into structured clinical-style reports.
- Implemented a **classification-segmentation-agent-report** framework: a classifier predicts organ/category cues, a segmentation model extracts lesion regions and quantitative features, and the agent layer generates standardized diagnostic reports.
- Integrated the AI pipeline with a full-stack application (frontend + backend + API service) for interactive analysis, result visualization, and report management.

<div style="margin-top: 10px; display: flex; gap: 10px; flex-wrap: wrap;">
  <a href="files/demo_video.mp4" target="_blank" rel="noopener"
     style="display:inline-block; padding:8px 14px; border-radius:8px; background:#2563eb; color:#fff; text-decoration:none; font-weight:600;">
    ▶ Watch Demo Video
  </a>
</div>

  </div>
</div>

</div>

<div class="lang-zh" markdown="1">

# 成果与作品

<div class='paper-box'>
  <div class='paper-box-image'>
    <div class="paper-box-gallery">
      <div class="badge">AI 学习系统</div>
      <a href="https://github.com/Raymond-Mak/Black_Dog/">
        <img src='images/black-dog-framework.en.png' alt="黑狗学习流程：课程材料、专家思维模型、引导式学习，以及结合答题历史的自适应练习" width="100%">
      </a>
      <a href="https://github.com/Raymond-Mak/Black_Dog/">
        <img src='images/black-dog-modes.en.png' alt="黑狗的专家思维模型与期末考试两种模式，共用学习、练习和复习闭环" width="100%" loading="lazy">
      </a>
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Black Dog（黑狗）：专家思维模型与 AI 学习闭环](https://github.com/Raymond-Mak/Black_Dog/)

**Zonghui Mai**

*个人项目 / AI 学习系统*

- 受到“MIT 48 小时学习法”故事的启发，开发了以专家思维模型为基础的 AI 学习系统。黑狗从课程材料中提取专家分析问题的方法，解释如何识别关键变量并推导解决方案，帮助学习者理解知识背后的原理。
- 基于思维模型自动生成图文并茂的学习课程（Learning Sessions），从基础概念逐步过渡到例题讲解与实际应用，课程内容与学习顺序均无需人工编排。
- 实现自适应练习闭环，支持出题、作答、批改和答题历史记录。系统根据历史表现识别薄弱知识点，并据此生成后续练习。
- 使用 Top-K 检索，从用户上传的材料中召回相关片段，为黑狗助教、学习课程和习题生成提供依据，降低模型幻觉风险。
- 面向大学生备考设计期末考试模式，根据用户输入的考试范围生成大纲，后续思维模型、学习课程、习题和助教回答均以大纲为依据。

我曾用黑狗在 5 天内复习《算法设计与分析》，并在期末考试中取得 95 分。

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">综述 / 笔记</div><img src='images/3methods.jpg' alt="视觉情感分析综述" width="100%"></div></div>

<div class='paper-box-text' markdown="1">

[Visual Emotion Analysis: Notes, Bottlenecks, and Future Directions](files/VEA_survey.pdf)

**Zonghui Mai**

*个人综述 / 研究笔记* — 未发表（2026）

- 一份自主完成的综述与研究笔记，系统梳理了视觉情感分析（VEA）从纯视觉方法到语言辅助、VLM 辅助范式的演进过程。
- 从实践者视角组织该领域，重点讨论语言模态为何有效、提示词设计与多模态融合如何影响性能，以及现有方法的局限所在。
- 提炼了该领域的关键开放挑战（如标签歧义、监督语义有限、推理质量不足等），并展望了面向更丰富的上下文感知情感刺激推理的未来方向。

</div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div>
      <div class="badge">课程项目</div>
      <img src='images/ai_agent.png' alt="多智能体超声诊断助手管线" width="100%">
    </div>
  </div>

  <div class='paper-box-text' markdown="1">

[Multi-Agent Ultrasound AI Assistant](files/demo_video.mp4)

**团队项目** | *汕头大学软件设计课程*

*课程项目 / 全栈 AI 系统原型* — 2025

- 搭建了端到端超声病例解读系统，覆盖 **病例创建 → 图像上传 → AI 分析 → 结果保存 → 报告生成 → PDF 导出** 全流程。
- 设计了**由 5 个智能体组成的协作流水线**（**结果解析 / 特征提取 / 诊断分析 / 报告生成 / 报告润色**），将模型输出转化为结构化的临床风格报告。
- 实现了 **分类-分割-智能体-报告** 框架：分类器预测器官/类别线索，分割模型提取病灶区域与定量特征，智能体层生成标准化诊断报告。
- 将 AI 流水线与全栈应用（前端 + 后端 + API 服务）集成，支持交互式分析、结果可视化与报告管理。

<div style="margin-top: 10px; display: flex; gap: 10px; flex-wrap: wrap;">
  <a href="files/demo_video.mp4" target="_blank" rel="noopener"
     style="display:inline-block; padding:8px 14px; border-radius:8px; background:#2563eb; color:#fff; text-decoration:none; font-weight:600;">
    ▶ 观看演示视频
  </a>
</div>

  </div>
</div>

</div>

<span class='anchor' id='english-test--additional-skills'></span>

<div class="lang-en" markdown="1">

# Skills

- **Robot:** Galaxea R1Pro
- **VLA Benchmark:** RoboCasa365, RoboTwin2.0, RoboDojo, LIBERO
- **VLA:** π0.5 (real & sim), π-FAST (sim), Diffusion Policy (DP) (real & sim), SmolVLA (sim), VLA-Adapter (sim)

</div>

<div class="lang-zh" markdown="1">

# 技能

- **机器人：** Galaxea R1Pro
- **VLA 基准测试：** RoboCasa365、RoboTwin2.0、RoboDojo、LIBERO
- **VLA：** π0.5（真机与仿真）、π-FAST（仿真）、Diffusion Policy (DP)（真机与仿真）、SmolVLA（仿真）、VLA-Adapter（仿真）

</div>

<span class='anchor' id='references'></span>

<div class="lang-en" markdown="1">

# References

**Zhen Wang**

*Lecturer, Department of Civil Engineering and Smart Cities, Shantou University, Shantou, China*

- E-mail: wzhen@stu.edu.cn
- [Shantou University - Personal Page](https://eng.stu.edu.cn/info/1085/2064.htm)

**Rui Li**

*Lecturer, Department of Computer Science and Technology, Shantou University, Shantou, China*

- E-mail: ruili@stu.edu.cn
- [Shantou University - Personal Page](https://www.stu.edu.cn/cmac/info/1451/5301.htm) \| [Google Scholar](https://scholar.google.com/citations?user=V9oO4oMAAAAJ&hl=en)

**Ziqi Wang**

*Assistant Professor, Division of Integrative Systems and Design, HKUST*

- E-mail: ziqiw@ust.hk
- [Personal Website](https://kiki007.github.io/)

</div>

<div class="lang-zh" markdown="1">

# 推荐人

**Zhen Wang**

*汕头大学土木工程与智慧城市系 讲师*

- 邮箱：wzhen@stu.edu.cn
- [汕头大学 - 个人主页](https://eng.stu.edu.cn/info/1085/2064.htm)

**Rui Li**

*汕头大学计算机科学与技术系 讲师*

- 邮箱：ruili@stu.edu.cn
- [汕头大学 - 个人主页](https://www.stu.edu.cn/cmac/info/1451/5301.htm) \| [Google Scholar](https://scholar.google.com/citations?user=V9oO4oMAAAAJ&hl=en)

**Ziqi Wang**

*香港科技大学 综合系统与设计学部 助理教授*

- 邮箱：ziqiw@ust.hk
- [个人主页](https://kiki007.github.io/)

</div>
