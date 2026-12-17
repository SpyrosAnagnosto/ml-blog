---
layout: default
title: Chem Blog
---
<style>
.home-profile {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 32px;
}

.home-profile-text {
  flex: 1;
}

.home-avatar {
  width: 140px;
  height: 140px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #e5e7eb;
  box-shadow: 0 4px 16px rgba(0,0,0,0.08);
  transition: transform 0.2s;
}

.home-avatar:hover {
  transform: scale(1.05);
}

@media (max-width: 600px) {
  .home-profile {
    flex-direction: column-reverse;
    align-items: flex-start;
  }
}


  .home-hero {
    padding: 20px 0 45px;
    border-bottom: 1px solid #e5e7eb;
  }

  .home-tag {
    font: 700 12px Arial, sans-serif;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: #477a92;
  }

  .home-hero h1 {
    font-size: clamp(36px, 6vw, 52px);
    letter-spacing: -1.5px;
    margin: 15px 0;
  }

  .home-intro {
    color: #666;
    font-size: 18px;
    line-height: 1.7;
    max-width: 620px;
  }

  .home-section {
    margin-top: 48px;
  }

  .home-section h2 {
    font-size: 25px;
    margin-bottom: 24px;
  }

  .home-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 18px;
  }

  .home-card {
    display: block;
    padding: 25px;
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    background: #fafafa;
    color: #242424;
    text-decoration: none;
    transition: transform 0.2s, border-color 0.2s;
  }

  .home-card:hover {
    transform: translateY(-3px);
    border-color: #477a92;
    text-decoration: none;
  }

  .home-card h3 {
    font-size: 21px;
    margin: 14px 0 10px;
  }

  .home-card p {
    color: #666;
    font-size: 15px;
    line-height: 1.6;
    margin: 0;
  }

  .home-link {
    display: inline-block;
    margin-top: 20px;
    font: 600 14px Arial, sans-serif;
    color: #256c91;
  }
</style>


<section class="home-hero">
  <div class="home-profile">

    <div class="home-profile-text">
      <span class="home-tag">
        Machine Learning · Cheminformatics
      </span>

      <h1>
        Exploring Machine Learning Through Chemistry.
      </h1>

      <p class="home-intro">
        A collection of technical notes, experiments,
        and tutorials exploring molecular data,
        chemical representations, and machine learning.
      </p>
    </div>

    <a href="https://github.com/SpyrosAnagnosto"
       target="_blank"
       rel="noopener noreferrer">
      <img
        class="home-avatar"
        src="{{ '/assets/images/profile.jpg' | relative_url }}"
        alt="GitHub profile photo"
      >
    </a>

  </div>
</section>


<section class="home-section">
  <h2>Articles</h2>

  <div class="home-grid">

    <a class="home-card"
       href="{{ '/chemformer.html' | relative_url }}">
      <span class="home-tag">Pretrained Models</span>
      <h3>Understanding Chemformer: From SMILES to Molecular Embeddings</h3>
      <p>
        Follow chlorobenzene from a SMILES string to a solubility
        prediction, then compare Chemformer Base and Large on ESOL.
        Includes a Python example.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/esol-results.html' | relative_url }}">
      <span class="home-tag">Benchmark Results</span>
      <h3>Do Molecular Embeddings Outperform Morgan Fingerprints on ESOL?</h3>
      <p>
        We compare solubility predictions for 1,115 molecules,
        test which improvements are statistically significant,
        and report a separate evaluation of CheMeleon.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/benchmark-methods.html' | relative_url }}">
      <span class="home-tag">Benchmark Methods</span>
      <h3>Benchmarking Molecular Embeddings</h3>
      <p>
        How we compare frozen embeddings with Morgan fingerprints
        across 19 datasets, from splitting molecules to testing
        whether performance differences are significant.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/uspto-reactions.html' | relative_url }}">
      <span class="home-tag">Reaction Data</span>
      <h3>From Chemical Patents to Reaction Data</h3>
      <p>
        Understanding Pistachio and the open USPTO dataset, with Python
        examples, real outputs, coverage charts, and practical limitations.
      </p>
      <span class="home-link">Read article →</span>
    </a>


    <a class="home-card"
       href="{{ '/coconut-guide.html' | relative_url }}">
      <span class="home-tag">Natural Product Data</span>
      <h3>Understanding COCONUT</h3>
      <p>
        A guide to the natural-product database: its molecules,
        biological sources, practical uses, and limitations.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/clamp.html' | relative_url }}">
      <span class="home-tag">Pretrained Models</span>
      <h3>CLAMP: Scoring Molecules with Natural Language</h3>
      <p>
        A practical notebook walkthrough of molecule–description scores,
        four input shapes, and pretrained molecular and text embeddings.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/moleculenet-guide.html' | relative_url }}">
      <span class="home-tag">Molecular ML</span>
      <h3>Understanding MoleculeNet</h3>
      <p>
        An introduction to MoleculeNet, its benchmark
        datasets, and molecular property prediction.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/esol-audit.html' | relative_url }}">
      <span class="home-tag">Data Exploration</span>
      <h3>Inside ESOL: Exploring Molecular Solubility</h3>
      <p>
        Exploring the Delaney dataset, molecular solubility
        measurements, and the machine learning target.
      </p>
      <span class="home-link">Read article →</span>
    </a>

    <a class="home-card"
       href="{{ '/molecular-representations.html' | relative_url }}">
      <span class="home-tag">Molecular Representations</span>
      <h3>Morgan Fingerprints and ChemBERTa</h3>
      <p>
        Turning molecular structures into numerical representations,
        from circular fingerprints to pretrained transformer embeddings.
      </p>
      <span class="home-link">Read article →</span>
    </a>

  </div>
</section>
