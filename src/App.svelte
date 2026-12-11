
<script>
  import Exoplanet from './Exoplanet.svelte'
  import TransitCurve from './TransitCurve.svelte'
  document.title = "Abrar Amin";
</script>

<div class="backdrop"></div>

<div class="page">
  <div class="content">
    <header>
      <h2>Abrar Amin</h2>
    </header>

    <main>
        <p>
        </p>
    </main>
  </div>

  <section class="hero">
    <div class="planet">
      <Exoplanet />
    </div>
    <div class="transit">
      <TransitCurve />
    </div>
  </section>
</div>

<style>

  :global(body) {
    margin: 0;
    padding: 0;
    display: block !important;
    font-family: 'Geist Mono', ui-monospace, Menlo, monospace;
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }

  :global(#app) {
    max-width: none !important;
    margin: 0 !important;
    padding: 0 !important;
    width: 100%;
  }

  .backdrop {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: 0;
    background: #000000;
  }

  /* Exactly one screen tall: the planet takes whatever height the text and curve leave */
  .page {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    height: 100vh;
    height: 100dvh;
  }

  /* Planet section below the text; part of the normal page flow */
  .hero {
    position: relative;
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }

  .planet {
    position: relative;
    flex: 1;
    min-height: 0;
    overflow: hidden;
  }

  /* Light curve sits in the empty right half, beside the planet */
  .transit {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translateY(-50%);
    pointer-events: none;
    font-size: 14px;
  }

  .content {
    width: 100%;
    max-width: 65ch;
    margin: 0 auto;
    padding: 3rem 2rem 6rem;
    box-sizing: border-box;
  }

  header {
    margin-bottom: 2rem;
    padding-top: 1rem;
  }

  h1 {
    font-size: 4rem;
    font-weight: 700;
    margin: 0;
    color: #fff;
    letter-spacing: -0.02em;
  }

  main {
    width: 100%;
  }

  .category {
    margin-bottom: 3rem;
    padding-bottom: 2rem;
    border-bottom: 1px solid rgba(255, 179, 128, 0.1);
  }

  .category:last-child {
    border-bottom: none;
  }

  h2 {
    font-size: 1.75rem;
    font-weight: 600;
    margin: 0 0 1rem 0;
    color: #fff;
    position: relative;
    display: inline-block;
  }


  p {
    font-size: 1.1rem;
    font-weight: 600;
    line-height: 1.8;
    color: #fff;
    margin: 0;
  }

  .project-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin-top: 1rem;
  }

  .project-card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 179, 128, 0.15);
    border-radius: 12px;
    padding: 1.25rem;
    transition: all 0.3s ease;
    text-decoration: none;
    display: block;
  }

  .project-card:hover {
    background: rgba(255, 179, 128, 0.08);
    border-color: rgba(255, 179, 128, 0.3);
    transform: translateY(-2px);
  }

  .project-card h3 {
    font-size: 1.1rem;
    font-weight: 600;
    margin: 0 0 0.5rem 0;
    color: #FFB380;
  }

  .project-card p {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.7);
    margin: 0;
    line-height: 1.5;
  }

  .skills-container {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1rem;
  }

  .skill-tag {
    background: rgba(255, 179, 128, 0.1);
    border: 1px solid rgba(255, 179, 128, 0.2);
    color: rgba(255, 255, 255, 0.9);
    padding: 0.5rem 1rem;
    border-radius: 20px;
    font-size: 0.9rem;
    transition: all 0.3s ease;
  }

  .skill-tag:hover {
    background: rgba(255, 179, 128, 0.18);
    border-color: rgba(255, 179, 128, 0.4);
  }

  .contact-links {
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
  }

  .contact-link {
    background: transparent;
    border: 1px solid rgba(255, 179, 128, 0.3);
    color: #FFB380;
    padding: 0.6rem 1.5rem;
    border-radius: 8px;
    font-size: 0.95rem;
    text-decoration: none;
    transition: all 0.3s ease;
    font-weight: 500;
  }

  .contact-link:hover {
    background: rgba(255, 179, 128, 0.15);
    border-color: #FFB380;
  }

  @media (max-width: 768px) {
    /* Phones: planet is centered, so the curve goes underneath it.
       60 braille cells wide, each ~0.6em. */
    .transit {
      position: static;
      transform: none;
      padding: 1rem 1.5rem 1.5rem;
      font-size: min(14px, calc((100vw - 3rem) / 60 / 0.6));
    }

    .content {
      padding: 2rem 1.5rem 1rem;
    }

    header {
      margin-bottom: 1.5rem;
    }

    nav {
      flex-wrap: wrap;
      gap: 1rem;
    }

    h1 {
      font-size: 2.5rem;
    }

    h2 {
      font-size: 1.4rem;
    }

    p {
      font-size: 1rem;
    }

    .project-grid {
      grid-template-columns: 1fr;
    }

    .contact-links {
      flex-wrap: wrap;
    }
  }
</style>
