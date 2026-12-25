---
layout: default
---

<img class="profile-picture" src="imgs/profile.jpeg">
<!-- <span style="font-family:'KaiTi', 'STKaiti', 'Kaiti SC', serif;">袁 玫</span> -->
<!-- Hi! I'm YUAN Mei (<font face="楷体">袁 玫</font>)!  -->
<!-- I am currently a visiting student at <a href="https://www.cmu.edu">Carnegie Mellon University</a>, working with <a href="https://xulabs.github.io/min-xu/">Prof. XU Min</a> on agentic multimodal systems and embodied AI for automated science and biomedicine.  -->
I am currently a visiting researcher at the **Language Technologies Institute**, **Carnegie Mellon University**, working on embodied agents under the guidance of [Prof. Yonatan Bisk](https://talkingtorobots.com/yonatanbisk.html) and [Prof. Daniel Fried](https://dpfried.github.io/), and on automated science with [Prof. Min Xu](https://xulabs.github.io/min-xu/).

I received my Master's degree in Computational Linguistic Engineering from **Peking University**, where I was fortunate to be supervised by Prof. Boting Li and <a href="https://scholar.google.com.hk/citations?user=9f4JUrUAAAAJ&hl=en">Prof. Qi Su</a>. Before that, I obtained my Bachelor's degree in Information System.


<!-- I have interned at Apple Inc., where I led pilot LLM application projects for the sales sector. Additionally, I co-founded <a href="http://textpanda.cn">TextPanda</a>, an intelligent writing platform featuring our Chinese Spelling Check model '**Zous-1B**'. -->

I have interned at [Apple AI/ML](https://machinelearning.apple.com/), where I led pilot LLM application projects for the sales sector, and at the [PKU-ByteDance Digital Humanities Open Lab](https://pkudh.org/), with a focus on NLP for history and art. Additionally, I co-founded [TextPanda](http://textpanda.cn), an intelligent writing platform featuring our Chinese Spelling Check model '**Zous-1B**'.

My research focuses on **grounding pretrained multimodal models in interactive worlds**, across <span class="env digital">digital</span>, <span class="env physical">physical</span>, and <span class="env personal">personal</span> environments. <button type="button" class="fold-toggle" aria-expanded="false" aria-controls="research-agenda">my research agenda</button>

(A) **Physics-aware representations** ([DiffuVST](https://aclanthology.org/2023.findings-emnlp.126/){: .digital} [Findings of EMNLP 2023], [person Re-ID](https://dl.acm.org/doi/abs/10.1145/3552437.3555692){: .physical} [ACMMM 2022 workshop], and time series forecasting)
{: .direction}

(B) **Agent harness evolution** that captures domain physics ([Harness-MAP](https://harness-map.github.io/){: .digital}, [O-VAD](https://o-vad.github.io/){: .physical} [ECCV 2026], [O-JAT](https://o-jat.github.io/){: .physical}, and [multimodal pronunciation coaching](https://drive.google.com/file/d/1Cld1n7yeURCJH_tsa8Z_pG_sF3j9kN73/view?usp=drive_link){: .personal} [master's thesis])
{: .direction}

<!-- Folded by default. The "Research agenda" button above opens and closes everything in this block. -->
<div id="research-agenda" hidden markdown="1">

<div class="overview-panel" markdown="1">

Representations from generic pretraining are often inconsistent with the physical dynamics of the domain where a model acts. I address this at two complementary levels: (A) internal representations and (B) external harnesses.

<figure>
  <img src="imgs/research_overview.png" alt="Research overview. (A) Unifying vision, language, and physics or sensory signals in a shared world state. (B) Capturing domain physics with agent harnesses in digital, physical, and personal settings. Both ground multimodal models in interactive worlds, linking internal state and external harness.">
  <button type="button" class="zoom-button" title="See the full figure" aria-label="See the full figure"><svg viewBox="0 0 24 24" width="100%" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 3h7v7M21 3l-8 8M10 21H3v-7M3 21l8-8"/></svg></button>
  <dialog class="figure-full"><img src="imgs/research_overview.png" alt="Research overview. (A) Unifying vision, language, and physics or sensory signals in a shared world state. (B) Capturing domain physics with agent harnesses in digital, physical, and personal settings. Both ground multimodal models in interactive worlds, linking internal state and external harness."></dialog>
</figure>

</div>

**(A) Unifying Vision-Language-Physics Representations**<br />
At the internal representation level, I aim to build omnimodal models that align web-scale vision-language priors with continuous sensory signals into a shared latent space.

**(B) Capturing Domain Physics with Agent Harnesses**<br />
At the external harness level, I work on automatically optimizing agent harnesses to capture the domain-specific physics of a given environment from experience, across three settings:

- <span class="env digital">Digital worlds</span> (games, simulators, scientific simulations): framing harness evolution as budget-efficient program search in agentic coding environments (prev: [Harness-MAP](https://harness-map.github.io/){: .digital}).
- <span class="env physical">Physical worlds</span> (robotic and laboratory settings): moving from watching robots to running them, with cognitive harnesses that orchestrate asynchronous processes at multiple time scales, keep a persistent memory of object states, flag unsafe ones in advance, and dynamically allocate a limited compute budget where it matters most (prev: [O-VAD](https://o-vad.github.io/){: .physical} and [O-JAT](https://o-jat.github.io/){: .physical}).
- <span class="env personal">Personal contexts</span> (language learning, daily activities): building persistent, adaptive user models that track evolving human states to provide tailored guidance (prev: [coaching agents](https://drive.google.com/file/d/1Cld1n7yeURCJH_tsa8Z_pG_sF3j9kN73/view?usp=drive_link){: .personal}).

Ultimately, I aim to close the loop between both levels, feeding the domain priors, state abstractions, and failure signals uncovered by external harnesses back into the models' internal representations.

</div>

<script>
  document.querySelector('.fold-toggle').addEventListener('click', function () {
    var agenda = document.getElementById('research-agenda');
    agenda.hidden = !agenda.hidden;
    this.setAttribute('aria-expanded', String(!agenda.hidden));
  });
  // Full figure: opens from the button or the picture, closes with a click anywhere or Esc
  var full = document.querySelector('.figure-full');
  document.querySelectorAll('.zoom-button, .overview-panel figure > img').forEach(function (el) {
    el.addEventListener('click', function () { full.showModal(); });
  });
  full.addEventListener('click', function () { full.close(); });
</script>

<br />

****

<!-- ## Publications

1. Mei Yuan, Boting Li. [Guiding Grasp and Growth: Multi-Modal Detection and Feedback on Accented Mispronunciation](https://drive.google.com/file/d/1Cld1n7yeURCJH_tsa8Z_pG_sF3j9kN73/view?usp=drive_link). Submitted to ACL 2025.

2. Shengguang Wu, Mei Yuan, Qi Su. [DIFFUVST: Narrating Fictional Scenes with Global-History-Guided Denoising Models.](https://arxiv.org/pdf/2312.07066v1). Published at Findings of EMNLP 2023.

3. Wenkai Zheng, Mei Yuan. [A Person Re-identification Approach Focusing on the Occlusion Problem and Ranking Optimization.](https://dl.acm.org/doi/abs/10.1145/3552437.3555692). Published at ACMMM 2022 MMSports.


### Also see [Google Scholar](https://scholar.google.com/citations?user=q4kZ8WMAAAAJ&hl=en) :)  


&nbsp; -->

<!-- ****

## Teaching
At PKU:
1. TA for *International Joint Summer Workshop on Digital Humanities’2022* co-hosted by Peking University and Harvard University.
2. TA for *Advanced English for Graduate Students of Information Technology'2024* taught by Prof. LI Boting.


<br /> -->




