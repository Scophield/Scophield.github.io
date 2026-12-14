---
layout: home
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% assign author = site.author %}
{% assign hcst = site.data.papers | where: 'id', 'jjap-2024' | first %}
{% assign ssdm = site.data.papers | where: 'id', 'ssdm-2023' | first %}

<section id="about-me" class="intro" aria-labelledby="focus">
  <div class="lead">
    <h1 id="focus"><span>Compute-in-memory</span> for analog neural networks</h1>
    <p>I study how ReRAM crossbars and analog neuron circuits can pass signals between layers without digital conversion. I use hardware-conscious software training (HCST) to compensate for amplifier offsets.</p>
    <div class="links">
      <a href="https://doi.org/{{ hcst.doi }}" aria-label="JJAP 2024 journal article on hardware-conscious training" target="_blank" rel="noopener">JJAP 2024 <span aria-hidden="true">↗</span></a>
      <a href="https://doi.org/{{ ssdm.doi }}" aria-label="SSDM 2023 conference abstract on hardware-conscious training" target="_blank" rel="noopener">SSDM 2023 <span aria-hidden="true">↗</span></a>
      <a href="{{ hcst.code }}" target="_blank" rel="noopener">HCST code <span aria-hidden="true">↗</span></a>
    </div>
  </div>
  {% if page.author_profile %}
  <aside class="profile" aria-label="Author" itemscope itemtype="https://schema.org/Person">
    <img itemprop="image" src="{{ author.avatar | relative_url }}" alt="" width="434" height="641">
    <div>
      <p class="name" itemprop="name">{{ author.name | escape }}</p>
      <p class="school" itemprop="affiliation">{{ author.bio | escape }}</p>
      <p class="department">Graduate School of Information, Production and Systems</p>
      <p class="location">{{ author.location | escape }}</p>
    </div>
    <div class="links">
      <a href="mailto:{{ author.email }}">Email</a>
      <a href="https://github.com/{{ author.github }}" target="_blank" rel="noopener">GitHub</a>
      <a href="{{ author.googlescholar }}" target="_blank" rel="noopener">Google Scholar</a>
    </div>
  </aside>
  {% endif %}
</section>

<section id="-publications" aria-labelledby="selected">
  <div class="section-top">
    <h2 id="selected">Selected publications</h2>
    <a href="#more-publications">Other publications &amp; talks</a>
  </div>
  {% include paper.html paper=hcst %}
  {% include paper.html paper=ssdm %}
</section>

<section id="code" aria-labelledby="code-title">
  <h2 id="code-title">Research code</h2>
  <dl class="rows">
    <dt><a href="{{ hcst.code }}" target="_blank" rel="noopener">HCST <span aria-hidden="true">↗</span></a></dt>
    <dd>Model differential ReRAM crossbars, finite gain and fixed amplifier offsets. The CPU demo uses synthetic data to illustrate the training workflow. <a href="{{ '/images/projects/fully-analog-reram-network-to-chip.png' | relative_url }}" target="_blank" rel="noopener">View the circuit diagram</a></dd>
    <dt><a href="https://github.com/Scophield/snn-structural-evolution" target="_blank" rel="noopener">SNN structural evolution <span aria-hidden="true">↗</span></a></dt>
    <dd>Step through the transition from a conventional neural network to an event-driven spiking neural network (SNN) with PyTorch examples.</dd>
    <dt><a href="https://github.com/Scophield/event-camera-snn" target="_blank" rel="noopener">Event-camera SNN <span aria-hidden="true">↗</span></a></dt>
    <dd>Compare how gesture recognition changes when the same number of events disappear at random or in one continuous gap.</dd>
    <dt><a href="https://github.com/Scophield/drosophila-fault-injection" target="_blank" rel="noopener">Drosophila fault injection <span aria-hidden="true">↗</span></a></dt>
    <dd>Explore how losing connections changes behavior in a closed-loop simulation based on the fruit fly connectome.</dd>
  </dl>
</section>

<section id="current-research-and-projects" aria-labelledby="research-title">
  <h2 id="research-title">Current research</h2>
  <div id="research-vision" class="vision">
    <div>
      <p class="eyebrow">Research vision</p>
      <h3>Toward Ultra-Energy-Efficient Hardware for Superintelligence</h3>
      <p><strong>More Intelligence. Less Energy.</strong> Can the energy saved in one analog operation carry through an entire neural network without compromising its decisions?</p>
    </div>
    <img src="{{ '/images/research-vision-perception.png' | relative_url }}" alt="Concept illustration of an analog accelerator flagging a pedestrian in a crosswalk on a limited energy budget." width="1752" height="897" loading="lazy">
  </div>
  <dl class="rows">
    <dt>Analog AI hardware</dt>
    <dd>I study activation, decision and interlayer circuits for fully analog deep and convolutional neural networks. I also explore calibration, warm starts and on-chip adaptation to device variation.</dd>
    <dt>Memory circuits</dt>
    <dd>I investigate wire resistance in ReRAM arrays, parallel reads in standard 6T SRAM for binary neural networks, and sensing and low-energy logic in MRAM.</dd>
    <dt>Neuromorphic computing</dt>
    <dd>I study how spiking networks respond to missing inputs from event cameras and to changes in connectivity in closed-loop models.</dd>
    <dt>Simulation and surveys</dt>
    <dd>My work includes circuit-to-network simulation with FANNS, a survey of where analog accelerators convert signals back to digital form, and benchmarking across neuromorphic and conventional platforms.</dd>
  </dl>
</section>

<section id="more-publications" aria-labelledby="other-title">
  <h2 id="other-title">Other publications &amp; talks</h2>
  {% for paper in site.data.papers %}
    {% unless paper.id == hcst.id or paper.id == ssdm.id %}
      {% include paper.html paper=paper %}
    {% endunless %}
  {% endfor %}
  <h3 class="talks-title">Earlier presentations</h3>
  <p class="byline"><strong>Shuchao Gao</strong> and Takashi Ohsawa</p>
  <dl class="rows talks">
    <dt>ISIPS 2023</dt>
    <dd>Hardware-conscious Training for Deep Neural Network Inference Accelerators to Restore Accuracy Degradation due to Hardware Imperfection</dd>
    <dt>ISIPS 2019</dt>
    <dd>Single Crossbar Array Architecture for High Density and Low Power Artificial Neural Network</dd>
    <dt>IEICE 2019</dt>
    <dd>Training ReRAM Crossbar Array in Deep Neural Network</dd>
  </dl>
</section>

<section id="background" aria-labelledby="background-title">
  <div class="section-top">
    <h2 id="background-title">Background</h2>
    <div class="links">
      <a href="#-educations">Education</a>
      <a href="#-internships">Internships</a>
      <a href="#-honors-and-awards">Awards</a>
    </div>
  </div>
  <div class="history">
    <div>
      <h3 id="-educations">Education</h3>
      <p><strong>M.Eng.</strong> Emerging Memory Systems Laboratory, Waseda University</p>
      <p><strong>B.Eng.</strong> University of Electronic Science and Technology of China</p>
      <h3 id="-internships">Internships</h3>
      <p><strong>DATATOM</strong> &middot; Distributed Cloud Storage System Development</p>
    </div>
    <div>
      <h3 id="-honors-and-awards">Honors and awards</h3>
      <ul>
        <li><span>Sep 2021 – Sep 2023</span> China Scholarship Council (CSC) Ph.D. Scholarship</li>
        <li><span>Jan 2021</span> Young Researcher Scholarship, Waseda University</li>
        <li><span>Sep 2020 – Mar 2021</span> MEXT Monbukagakusho Honors Scholarship, Japan</li>
        <li><span>Oct 2018 – Mar 2019</span> MEXT Monbukagakusho Honors Scholarship, Japan</li>
      </ul>
    </div>
  </div>
</section>
