---
title: "Aaron Gabayoyo's Homepage"
description: "Aaron Gabayoyo's homepage: updates, about me, publications, experience, projects, education and misc."
layout: home
permalink: /
---

<section class="section" id="about" aria-labelledby="about-title">
  <div class="section-head">
    <h2 id="about-title">About me</h2>
  </div>

  <div class="section-body">
    <p>Hey, my name’s Aaron and I’m a final-year Master in Informatics student at the University of Edinburgh. Most of my work is in anything compilers, ranging from surrounding tooling to direct optimisation, especially within the LLVM/MLIR ecosystem. I especially love engineering compilers in such a way to maximise the performance potential from hardware and software. Essentially, big number go down.</p>
    <p class="about-more"><a href="#more-on">More on me <span aria-hidden="true">↓</span></a></p>
  </div>
</section>

<section class="section" id="updates" aria-labelledby="updates-title">
  <div class="section-head">
    <h2 id="updates-title">Updates</h2>
  </div>

  <div class="section-body">
    <article class="update">
      <time class="update__date" datetime="2026-12-12">12 Dec 2026</time>
      <p class="update__body">MLIR-MRacle has been accepted into ICSE 2027's Tool Demonstration and Data Showcase track!</p>
    </article>

    <article class="update">
      <time class="update__date" datetime="2026-11-29">29 Nov 2026</time>
      <p class="update__body">MLIR-MRacle is now <a href="https://arxiv.org/abs/2611.24804">a preprint on arXiv</a>. It's a metamorphic testing approach for concurrent MLIR whose transformations are concurrency-aware and gated by the target memory model, so it can generate valid concurrent programs. This avoids many of the issues with current MLIR testing methods, most of which aren't suited for concurrency. I built it during my research internship with MLSystems CDT under Prof. Ajitha Rajan, Aidan Dakhama, and Eymen Unay. After some preliminary runs, it was able to find missing OpenMP verification logic for nested <code>omp.critical</code> ops that has since been <a href="https://github.com/llvm/llvm-project/pull/217357">fixed upstream</a>. Click <a href="https://github.com/dakaidan/MLIR-MRacle-Tool">here</a> for the Github.</p>
    </article>
  </div>
</section>




<section class="section" id="publications" aria-labelledby="publications-title">
  <div class="section-head">
    <h2 id="publications-title">Publications</h2>
  </div>

  <div class="section-body">
    <p class="citation">Gabayoyo, A., Dakhama, A., &amp; Rajan, A. (2026). <em>MLIR-MRacle: Memory-Model-Aware Metamorphic Fuzzing of Concurrent MLIR</em>. <a href="https://arxiv.org/abs/2611.24804">arXiv:2611.24804</a>. Accepted at the ICSE 2027 Tool Demonstration and Data Showcase track.</p>
  </div>
</section>

<section class="section" id="experience" aria-labelledby="experience-title">
  <div class="section-head">
    <h2 id="experience-title">Experience</h2>
  </div>

  <div class="section-body">
    <ul class="cv-list">
      <li class="cv-item">
        <p class="cv-item__line"><span class="cv-item__title">Research Intern</span></p>
        <time class="cv-item__date" datetime="2026-07">Jul – Aug 2026</time>
        <p class="cv-item__orgline"><span class="cv-item__org">MLSystems CDT</span> <span class="cv-item__sep" aria-hidden="true">·</span> <span class="cv-item__org">University of Edinburgh</span></p>
      </li>
      <li class="cv-item">
        <p class="cv-item__line"><span class="cv-item__title">Undergraduate Researcher</span></p>
        <time class="cv-item__date" datetime="2025-11">Nov 2025 – Present</time>
        <p class="cv-item__orgline"><span class="cv-item__org">ScaIR Compiler Framework</span></p>
      </li>
      <li class="cv-item">
        <p class="cv-item__line"><span class="cv-item__title">Makerspace Technician</span></p>
        <time class="cv-item__date" datetime="2026-01">Jan – Apr 2026</time>
        <p class="cv-item__orgline"><span class="cv-item__org">University of Edinburgh</span></p>
      </li>
      <li class="cv-item">
        <p class="cv-item__line"><span class="cv-item__title">Makerspace Technician</span></p>
        <time class="cv-item__date" datetime="2027-01">Jan – Apr 2027</time>
        <p class="cv-item__orgline"><span class="cv-item__org">University of Edinburgh</span></p>
      </li>
    </ul>
  </div>
</section>

<section class="section" id="projects" aria-labelledby="projects-title">
  <div class="section-head">
    <h2 id="projects-title">Projects</h2>
  </div>

  <div class="section-body">
    <ul class="cv-list">
      <li class="cv-item cv-item--undated">
        <p class="cv-item__line"><a class="cv-item__title" href="https://github.com/Gabayoyo/mlir-match">mlir-match</a></p>
        <p class="cv-item__note">An MLIR dialect lowering functional patterns to Maranget-style decision trees.</p>
      </li>
      <li class="cv-item cv-item--undated">
        <p class="cv-item__line"><a class="cv-item__title" href="https://github.com/Gabayoyo/RISC-E">RISC-E</a></p>
        <p class="cv-item__note">A harness for prototyping and comparing RV32I microarchitectures.</p>
      </li>
      <li class="cv-item cv-item--undated">
        <p class="cv-item__line"><a class="cv-item__title" href="https://github.com/Gabayoyo/BiggerBrotherWebApp">BiggerBrother</a></p>
        <p class="cv-item__note">Computer-vision form analysis with personalised load-velocity curves.</p>
      </li>
      <li class="cv-item cv-item--undated">
        <p class="cv-item__line"><a class="cv-item__title" href="https://github.com/Gabayoyo/MiniatureElevator">Miniature Elevator</a></p>
        <p class="cv-item__note">A miniature multi-car elevator with LOOK scheduling and a 3D-printed frame.</p>
      </li>
      <li class="cv-item cv-item--undated">
        <p class="cv-item__line"><a class="cv-item__title" href="https://github.com/Gabayoyo/repetition">Computer Vision Robot Arm</a></p>
        <p class="cv-item__note">Computer vision controlled px100 robot arm, focused on replicating realistic human arm movement.</p>
      </li>
    </ul>
  </div>
</section>

<section class="section" id="education" aria-labelledby="education-title">
  <div class="section-head">
    <h2 id="education-title">Education</h2>
  </div>

  <div class="section-body">
    <ul class="cv-list">
      <li class="cv-item">
        <p class="cv-item__line"><span class="cv-item__title">Master of Informatics</span></p>
        <time class="cv-item__date" datetime="2022">2022–2027</time>
        <p class="cv-item__orgline"><span class="cv-item__org">University of Edinburgh</span></p>
      </li>
    </ul>
  </div>
</section>

<section class="section" id="misc" aria-labelledby="misc-title">
  <div class="section-head">
    <h2 id="misc-title">Misc</h2>
  </div>

  <div class="section-body">
    <div class="subsections">
      <section class="subsection" aria-labelledby="computa-interests-title">
        <h3 id="computa-interests-title">Computa Interests</h3>
        <ul>
          <li>Compilers (if you couldnt tell)</li>
          <li>FPGA/Hardware Synthesis</li>
          <li>Interpretation & Software Tooling</li>
        </ul>
      </section>
      <section class="subsection" aria-labelledby="gaming-title">
        <h3 id="gaming-title">Gaming</h3>
        <ul>
          <li>Currently Playing: GTA 6 (ofc)</li>
          <li>In terms of favs, i've played and consumed way too much Pokemon media. For online play, it's prob For Honor</li>
          <li>Other favs include: UT/DR, DBD, Overwatch, God of War, AC: Origins</li>
        </ul>
      </section>
      <section class="subsection" aria-labelledby="other-interests-title">
        <h3 id="other-interests-title">Other Interests</h3>
        <ul>
          <li>Animanga (read Kagurabachi)</li>
          <li>Chess</li>
          <li>Gym + Exercise Science</li>
        </ul>
      </section>
    </div>
  </div>
</section>

<section class="section" id="more-on" aria-labelledby="more-on-title">
  <div class="section-head">
    <h2 id="more-on-title">More on me</h2>
  </div>

  <div class="section-body" markdown="1">
In my fourth year, i worked on my honours project: [an extensible IR interpreter](https://github.com/edin-dal/scair/blob/main/interpreter/README.md) for the ScaIR compiler framework. By constructing an MLIR-compatible interpreter, developers are able to prototype their dialects by specifying high-level operation implementations without needing to worry about lowering details or the interpretation specifics. Crucially, the ScaIR interpreter was able to achieve a 12-18x speedup over xDSL's IR interpreter while needing less LoC on average.

This year, I'll be researching another honours project, this time on implementing the Chisel hardware synthesis pipeline using ScaIR to remove the CIRCT C++/MLIR dependency and investigating the potential benefits that come with that.

During my research internship with MLSystems CDT, supervised by Prof. Ajitha Rajan, I built [mlir-mracle](https://github.com/dakaidan/MLIR-MRacle-Tool), a metamorphic testing harness for the MLIR OpenMP dialect. It has two key novelties: concurrency-safe fuzzing and memory-model-aware transformations, with both enabling methods of testing previously unapplicable for concurrent programs in MLIR. That combination led to the discovery of missing OpenMP verification logic for nested `omp.critical` ops, which was [amended and merged into MLIR upstream](https://github.com/llvm/llvm-project/pull/217357). You can read the paper [here](https://arxiv.org/abs/2611.24804).

Recently, i've developed an MLIR dialect, [mlir-match](https://github.com/Gabayoyo/mlir-match), dedicated to representing functional pattern constructs as MLIR operations. This, in turn, allows for the application of Luc Maranget's algorithm, converting flat pattern match structures into decision trees and reducing the number of comparisons by 4-15x and runtime by up to 3.04x on average.

I don't just work on compilers either:
- I built [BiggerBrother](https://github.com/Gabayoyo/BiggerBrotherWebApp), a computer vision form analysis software that derives helpful metrics from recorded sets, including the world's first proximity to failure estimator from fitting a personalised load-velocity curve. It also comes with a rigorous CI pipeline: 121 tests across unit, integration and end-to-end tiers, with ruff linting, mypy type-checking and pytest running every push.
- I implemented [RISC-E](https://github.com/Gabayoyo/RISC-E), a C++ harness for prototyping RV32I hardware. Using its own RISC-V ELF loader and interpreter as a base, hardware components and logic can easily be defined and redefined at the C++ level instead of using a HDL. More importantly, RISC-E allows for simultaneous comparison of components through simulated cost models, letting developers gauge possible performance differences at a cheap cost.

Feel free to contact me @ aarongaba05@gmail.com if you wanna talk compilers or anything else. :)
  </div>
</section>
