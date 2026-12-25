---
layout: page
title: OpenMeasure
subtitle: Validation toolkit for applied research.
description: An open-source validation toolkit for research data, measures, models, and programs.
---
<style>
  .om-page {
    --om-navy: #142c43;
    --om-teal: #277f80;
    --om-slate: #526575;
    --om-pale: #f4f7f7;
    --om-border: #d2dde0;
  }

  .om-page .om-hero {
    background: var(--om-navy);
    color: #fff;
    padding: clamp(22px, 4vw, 36px);
    border-radius: 10px;
    margin: 16px 0 32px;
  }

  .om-page .om-hero h2 {
    margin: 0 0 16px;
    color: #fff;
    font-size: 1.65em;
    line-height: 1.25;
  }

  .om-page .om-hero p {
    color: #e2eeee;
    margin: 0 0 20px;
    line-height: 1.6;
  }

  .om-page .om-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
  }

  .om-page .om-button {
    display: inline-block;
    border: 1px solid transparent;
    background: var(--om-teal);
    color: #fff !important;
    padding: 10px 16px;
    border-radius: 5px;
    font: inherit;
    font-weight: 600;
    text-decoration: none !important;
    cursor: pointer;
  }

  .om-page .om-hero .om-secondary {
    background: transparent;
    border-color: #a9d9d3;
    color: #fff !important;
  }

  .om-page .om-button:hover {
    background: #1f696a;
    color: #fff !important;
  }

  .om-page .om-button:focus-visible,
  .om-page a:focus-visible {
    outline: 3px solid #b28535;
    outline-offset: 3px;
  }

  .om-page .om-demo {
    border: 1px solid var(--om-border);
    border-radius: 8px;
    overflow: hidden;
    margin: 20px 0 32px;
  }

  .om-page .om-demo-bar {
    padding: 16px 20px;
    background: var(--om-pale);
    color: var(--om-navy);
    border-bottom: 1px solid var(--om-border);
  }

  .om-page .om-demo-bar p {
    margin: 0 0 12px;
  }

  .om-page .om-frame {
    display: block;
    width: 100%;
    height: min(900px, 82vh);
    min-height: 560px;
    border: 0;
    background: #fff;
  }

  .om-page [hidden] {
    display: none !important;
  }

  .om-page .om-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 230px), 1fr));
    gap: 20px 28px;
    margin: 20px 0 32px;
  }

  .om-page .om-item {
    border-top: 3px solid var(--om-teal);
    padding-top: 12px;
  }

  .om-page .om-item h3 {
    margin: 0 0 8px;
    font-size: 1.15em;
    line-height: 1.3;
  }

  .om-page .om-item p {
    margin: 0;
    line-height: 1.55;
  }

  .om-page .om-curriculum {
    background: var(--om-pale);
    color: var(--om-navy);
    border-left: 4px solid var(--om-teal);
    padding: 22px;
    margin: 20px 0 32px;
  }

  .om-page .om-curriculum h3 {
    margin-top: 0;
  }

  .om-page .om-note {
    color: var(--om-slate);
    font-size: 0.92em;
    margin-top: 10px;
  }

  .om-page .om-section {
    margin-top: 32px;
  }

  @media (max-width: 600px) {
    .om-page .om-frame {
      height: 75vh;
      min-height: 480px;
    }
  }
</style><div class="om-page">
  <section class="om-hero" aria-labelledby="om-intro-heading">
    <h2 id="om-intro-heading">Exploring scientific validity across disciplines</h2>
    <p>OpenMeasure is a free, open-source platform for guided interdisciplinary learning, research validation, and transparent interpretation of scientific evidence.</p>
    <div class="om-actions">
      <a class="om-button" href="https://victoriamccray.github.io/openmeasure/app.html">Launch OpenMeasure</a>
      <a class="om-button om-secondary" href="https://github.com/victoriamccray/openmeasure">View on GitHub</a>
    </div>
  </section>  <section class="om-section" aria-labelledby="om-demo-heading">
    <h2 id="om-demo-heading">Explore OpenMeasure</h2>
    <p>Try the interactive research journeys, simulations, and validation workflows directly on this page.</p>
    <div class="om-demo">
      <div class="om-demo-bar">
        <p>The application runs in your browser and may take a moment to initialize.</p>
        <div class="om-actions">
          <a id="om-launch-embedded" class="om-button" href="https://victoriamccray.github.io/openmeasure/app.html" aria-controls="om-embedded-app" aria-expanded="false">Load interactive demo</a>
          <a href="https://victoriamccray.github.io/openmeasure/app.html" target="_blank" rel="noopener noreferrer">Open in a new tab</a>
        </div>
        <p id="om-demo-status" class="om-note" role="status" hidden></p>
      </div>
      <iframe id="om-embedded-app"
              class="om-frame"
              title="OpenMeasure interactive research and validation platform"
              data-src="https://victoriamccray.github.io/openmeasure/app.html"
              allow="fullscreen"
              hidden></iframe>
    </div>
  </section>  <section class="om-section" aria-labelledby="om-journeys-heading">
    <h2 id="om-journeys-heading">Research Journeys</h2>
    <p>Explore research questions, data, methods, and the boundaries of scientific interpretation through interactive examples.</p>
    <div class="om-grid">
      <div class="om-item">
        <h3>Neuroimaging</h3>
        <p>Multimodal measurement, acquisition choices, and image quality.</p>
      </div>
      <div class="om-item">
        <h3>Wearable Sensing</h3>
        <p>Physiological signals, reliability, and measurement uncertainty.</p>
      </div>
      <div class="om-item">
        <h3>Neurotechnology</h3>
        <p>Information flow, signal interpretation, privacy, and agency.</p>
      </div>
      <div class="om-item">
        <h3>Clinical and Applied Research</h3>
        <p>Bias, study design, intervention evaluation, and evidence boundaries.</p>
      </div>
    </div>
    <h3>Interactive Learning</h3>
    <p>Guided simulations and visualizations encourage users to investigate how changes in assumptions, data quality, or methodological choices affect the conclusions they can draw.</p>
  </section>  <section class="om-section" aria-labelledby="om-workflows-heading">
    <h2 id="om-workflows-heading">Validation Workflows</h2>
    <p>OpenMeasure supports researchers in choosing checks, interpreting results, and documenting the conditions and limitations of an analysis.</p>
    <div class="om-grid">
      <div class="om-item">
        <h3>Measurement</h3>
        <p>Reliability, consistency, and measurement quality.</p>
      </div>
      <div class="om-item">
        <h3>Data</h3>
        <p>Data integrity, completeness, and signal quality.</p>
      </div>
      <div class="om-item">
        <h3>Models</h3>
        <p>Predictive performance, robustness, fairness, and bias.</p>
      </div>
      <div class="om-item">
        <h3>Programs</h3>
        <p>Study design, intervention evaluation, and interpretation of outcomes.</p>
      </div>
    </div>
  </section>  <section class="om-section" aria-labelledby="om-education-heading">
    <h2 id="om-education-heading">Education and Research</h2>
    <div class="om-curriculum">
      <h3>Interdisciplinary Scientific Validation</h3>
      <p><strong>Smith College Data Science Clinic, Spring 2027</strong></p>
      <p>Students will investigate how validation frameworks transfer across biomedical research domains, conduct reproducible experiments, and develop Decision Records, evidence maps, and accessible visualizations.</p>
      <!-- Once the curriculum page is published, uncomment this link
           and adjust the URL if your curriculum path differs.
      <p><a href="{{ '/curriculum/openmeasure/' | relative_url }}">Explore the capstone curriculum &rarr;</a></p>
      -->
    </div>
  </section>  <section class="om-section" aria-labelledby="om-source-heading">
    <h2 id="om-source-heading">Open-Source Development</h2>
    <p>OpenMeasure emphasizes transparent methods, reproducible analyses, explicit assumptions and limitations, and purpose-specific interpretation. Contributions and interdisciplinary feedback are welcome.</p>
    <p><a href="https://github.com/victoriamccray/openmeasure">Repository and documentation</a> &nbsp;&middot;&nbsp; <a href="https://github.com/victoriamccray/openmeasure/issues">Feedback and contributions</a> &nbsp;&middot;&nbsp; <a href="https://github.com/victoriamccray/openmeasure/blob/main/LICENSE">License</a></p>
  </section>  <hr>  <section aria-labelledby="om-author-heading">
    <h2 id="om-author-heading">Authorship</h2>
    <p>OpenMeasure was created and is maintained by <strong>Victoria McCray</strong>. Portions of the codebase were developed with the assistance of generative AI tools for code drafting, debugging, and documentation. Statistical methods and design decisions are reviewed by the project author. Contributions are welcome.</p>
  </section>
</div><script>
(function () {
  var launch = document.getElementById('om-launch-embedded');
  var frame = document.getElementById('om-embedded-app');
  var status = document.getElementById('om-demo-status');
  if (!launch || !frame || !status) return;

  launch.addEventListener('click', function (event) {
    if (event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
    event.preventDefault();

    if (!frame.hasAttribute('src')) {
      frame.src = frame.getAttribute('data-src');
      frame.hidden = false;
      launch.setAttribute('aria-expanded', 'true');
      launch.textContent = 'Go to interactive demo';
      status.hidden = false;
      status.textContent = 'The interactive demo is initializing. You can also open it in a new tab.';
      frame.addEventListener('load', function () {
        status.textContent = 'If the demo is still initializing or does not display, you can open it in a new tab.';
      }, { once: true });
    } else {
      frame.scrollIntoView({ block: 'nearest' });
    }
  });
}());
</script>
