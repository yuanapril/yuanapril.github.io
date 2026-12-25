## Selected Publications
{: #research}

Also see [Google Scholar](https://scholar.google.com/citations?user=q4kZ8WMAAAAJ&hl=en) for the complete list.

---

<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/harness_map.svg" width="597" height="632" loading="lazy" alt="Harness-MAP overview: naive search in harness space compared with resolution-adaptive search over a structure-token map">
    <div class="pub-tag">arXiv 2026</div>
  </div>
  <div class="pub-content">
    <h3>Harness-MAP: Budget-Efficient Harness Search via Structure-Token Factorization</h3>
    <div class="keywords"><span class="model">Harness Evolution</span><span class="method">Quality-Diversity Search</span><span class="digital">Spatial Navigation</span></div>
    <p class="pub-authors"><strong>Mei Yuan</strong>, Yingshan Chang, Daniel Fried, Yonatan Bisk</p>
    <div class="pub-links">
      <a href="https://drive.google.com/file/d/1y0b185BGWgLylrryYU_cPm4ZFyRX8sHR/view?usp=sharing" class="pub-link">📄 Paper</a>
      <a href="https://harness-map.github.io/" class="pub-link">🌐 Project</a>
      <a href="https://github.com/Harness-MAP/harness-map" class="pub-link">💻 Code</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A budget-efficient way to search for diverse, high-quality agent harnesses. Harness-MAP factorizes graph-level program structures from token-level implementations, then searches this map with adaptive resolution. With a frozen Qwen3-VL-30B, it lifts task success from 10.7% to 100% on SpatialWorld-3DGames (39 evaluations) and from 10% to 90% on BALROG-MiniHack (41 evaluations).</span>
      </summary>
    </details>
  </div>
</div>

---

<div class="publication-item">
  <div class="pub-image">
    <!-- Demo video. The file has black bars at its sides: the style shows only the 972x720 picture in the middle. -->
    <video src="imgs/o-vad-demo.mp4" poster="imgs/o-vad-demo.jpg" width="972" height="720" style="aspect-ratio: 972 / 720; object-fit: cover;" loop muted playsinline preload="none" aria-label="O-VAD demo video"></video>
    <div class="pub-tag">ECCV 2026</div>
    
  </div>
  <div class="pub-content">
    <h3>O-VAD: Industrial Video Anomaly Detection through Object-Centric State Tracking and Reasoning</h3>
    <div class="keywords"><span class="model">Agentic Reasoning</span><span class="method">Object-Centric Tracking</span><span class="physical">Anomaly Detection</span></div>
    <p class="pub-authors"><strong>Mei Yuan</strong>, Qi Long, Qifeng Wu, Zhenyang Li, Yizhou Zhao, Lei Wang, Yang Liu, Min Xu</p>
    <p class="pub-venue">Published at ECCV 2026</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2607.18142" class="pub-link">📄 Paper</a>
      <a href="https://o-vad.github.io/" class="pub-link">🌐 Project</a>
      <a href="https://eccv.ecva.net/virtual/2026/poster/4659" class="pub-link">🖼️ Poster</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A VLM-based reasoning framework that elevates video anomaly detection from pattern matching to cognitive-level understanding. By simulating human spatial perception and representing scene dynamics via object-centric state tracking, our approach achieves state-of-the-art performance on industrial benchmarks, pioneering explainable anomaly detection for robotic laboratories.</span>
      </summary>
    </details>
  </div>
</div>

---

<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/ojat.png" width="1200" height="623" loading="lazy" alt="O-JAT teaser comparing zero-shot models, existing agents, and object-centric joint agentic training">
    <div class="pub-tag">arXiv 2026</div>
  </div>
  <div class="pub-content">
    <h3>O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding</h3>
    <div class="keywords"><span class="model">Agentic Tool-Use</span><span class="method">Agentic RL</span><span class="physical">Video Understanding</span></div>
    <p class="pub-authors">Qi Long, Ziyi Rong, <strong>Mei Yuan</strong> (project lead), Yizhou Zhao, Lei Wang, Yang Liu, Min Xu</p>
    <div class="pub-links">
      <a href="https://arxiv.org/abs/2612.06478" class="pub-link">📄 Paper</a>
      <a href="https://o-jat.github.io/" class="pub-link">🌐 Project</a>
      <a href="https://github.com/o-jat/O-JAT" class="pub-link">💻 Code</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">An agentic video understanding system that pairs a lightweight Qwen3-VL-8B orchestrator with object-centric visual grounding tools. A three-stage training strategy jointly improves reasoning, action, and tool observation. O-JAT outperforms GPT-4o and recent agentic systems on physics-based anomaly detection (Phys-AD, 0.552 AUROC) and human-object interaction (HanDyVQA, 0.674 accuracy).</span>
      </summary>
    </details>
  </div>
</div>

---

{% comment %} Time-STaR is hidden. Remove this line and the endcomment line below to show it again.
<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/tstar.png" alt="Time-STaR Framework">
    <!-- <div class="pub-tag">ICML 2026</div> -->
    <div class="pub-tag">ongoing</div>
  </div>
  <div class="pub-content">
    <h3>Time-STaR: Self-Taught Reasoners Augmented with Tools for Reliable Time Series Analysis</h3>
    <!-- <p class="pub-venue">Submitted to ICML 2026</p> -->
   <p class="pub-venue">ongoing</p>
    <div class="pub-links">
      <a href="#" class="pub-link">📄 Paper</a>
      <a href="#" class="pub-link">💻 Code</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A reasoning-centric framework that repurposes LLMs for time series forecasting. By curating the Time-STaR-CoTT dataset and implementing GRPO-style reinforcement learning, we enable models to identify causal relationships, detect regime changes, and generate interpretable forecasts—achieving state-of-the-art results across weather, traffic, and finance domains.</span>
      </summary>
    </details>
  </div>
</div>

---
{% endcomment %}

<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/speakout.png" width="993" height="562" loading="lazy" alt="Pronunciation Coaching System">
    <!-- <div class="pub-tag">CHI 2026</div> -->
    <div class="pub-tag">Master's Thesis</div>
  </div>
  <div class="pub-content">
    <h3>Guiding Grasp and Growth: Multi-Modal Detection and Feedback on Accented Mispronunciation</h3>
    <div class="keywords"><span class="model">Multi-Agent Collaboration</span><span class="model">Human-in-the-Loop</span><span class="method">Multimodal Content Generation</span><span class="personal">Pronunciation Coaching</span></div>
    <p class="pub-authors"><strong>Mei Yuan</strong>, Boting Li</p>
    <p class="pub-venue">Brief version of master's thesis</p>
    <div class="pub-links">
      <a href="https://drive.google.com/file/d/1Cld1n7yeURCJH_tsa8Z_pG_sF3j9kN73/view?usp=drive_link" class="pub-link">📄 Paper</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">An interactive text-vision-audio pronunciation coaching system combining LLM-powered assessment, Neural TTS exemplars, and viseme animations. Validated with 82 students showing 90%+ satisfaction, the system was adopted as an intelligent teaching assistant in a graduate-level English course at Peking University.</span>
      </summary>
    </details>
  </div>
</div>

---
<!--
<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/prformer.jpg" alt="PRformer Architecture">
    <div class="pub-tag">IJCNN 2026</div>
  </div>
  <div class="pub-content">
    <h3>PRformer: Prefix Reprogramming Transformers for Long-Term Series Forecasting</h3>
    <p class="pub-authors"><strong>Mei Yuan</strong>, Hongcheng Guo</p>
    <p class="pub-venue">Submitted to IJCNN 2026</p>
    <div class="pub-links">
      <a href="#" class="pub-link">📄 Paper</a>
      <a href="#" class="pub-link">💻 Code</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A novel approach for long-term time-series forecasting through Prefix Reprogramming with noise-based prefixes, FFT-Attention for periodic patterns, and Average Decomposition for seasonal-trend separation—avoiding information bottlenecks common in traditional Transformer architectures.</span>
      </summary>
    </details>
  </div>
</div>
<>
---
-->

<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/vst.png" width="988" height="620" loading="lazy" alt="DiffuVST Visual Storytelling">
    <div class="pub-tag">EMNLP 2023</div>
  </div>
  <div class="pub-content">
    <h3>DiffuVST: Narrating Fictional Scenes with Global-History-Guided Denoising Models</h3>
    <div class="keywords"><span class="model">Diffusion LM</span><span class="method">Non-Autoregressive Generation</span><span class="digital">Visual Storytelling</span></div>
    <p class="pub-authors">Shengguang Wu, <strong>Mei Yuan</strong>, Qi Su</p>
    <p class="pub-venue">Findings of EMNLP 2023</p>
    <div class="pub-links">
      <a href="https://aclanthology.org/2023.findings-emnlp.126/" class="pub-link">📄 Paper</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A non-autoregressive DiffusionLM-based storytelling model that generates coherent narratives around visual sequences. Trained with weighted conditions on global vision-language history, DiffuVST achieves superior performance with 10× faster inference than autoregressive models.</span>
      </summary>
    </details>
  </div>
</div>

---

<div class="publication-item">
  <div class="pub-image">
    <img src="imgs/reid.png" width="1062" height="476" loading="lazy" alt="Person Re-identification">
    <div class="pub-tag">ACM MM 2022</div>
  </div>
  <div class="pub-content">
    <h3>A Person Re-identification Approach Focusing on the Occlusion Problem and Ranking Optimization</h3>
    <div class="keywords"><span class="model">Vision Transformer</span><span class="method">Ranking Optimization</span><span class="physical">Person Re-ID</span></div>
    <p class="pub-authors">Wenkai Zheng, <strong>Mei Yuan</strong></p>
    <p class="pub-venue">ACM Multimedia 2022 (MMSports Workshop)</p>
    <div class="pub-links">
      <a href="https://dl.acm.org/doi/abs/10.1145/3552437.3555692" class="pub-link">📄 Paper</a>
      <a href="#" class="pub-link">🏆 2nd Place</a>
    </div>
    <details class="pub-tldr-collapsible">
      <summary>
        <span class="tldr-label">TL;DR:</span>
        <span class="tldr-text">A robust person re-identification method addressing occlusion challenges through dual-branch Vision Transformer with jigsaw patch modules and innovative ranking optimization. Achieved 98.38% mAP and 99.57% rank-1 accuracy, winning second place in the DeepSportRadar Player REID Challenge.</span>
      </summary>
    </details>
  </div>
</div>

---

<script>
  // Demo videos in the list above play like a GIF, without sound and in a loop. A video is only downloaded and
  // played while it is on screen. Visitors who ask their system for less motion get the still picture with a
  // play button instead, and so does everyone if the browser refuses to start it.
  (function () {
    var videos = [].slice.call(document.querySelectorAll('.pub-image video'));
    if (!videos.length) { return; }
    var still = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (still || !('IntersectionObserver' in window)) {
      videos.forEach(function (v) { v.controls = true; });
      return;
    }
    var watch = new IntersectionObserver(function (entries) {
      entries.forEach(function (e) {
        var v = e.target, started;
        if (!e.isIntersecting) { v.pause(); return; }
        v.muted = true;
        started = v.play();
        if (started && started.catch) {
          started.catch(function (err) { if (err && err.name === 'NotAllowedError') { v.controls = true; } });
        }
      });
    }, { rootMargin: '150px 0px' });
    videos.forEach(function (v) { watch.observe(v); });
  })();
</script>
