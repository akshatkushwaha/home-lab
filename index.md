---
layout: default
title: "Madcow"
description: "Private Family & Friends Services"
---

<style>
  :root {
    --mc-bg: #f6f8fa;
    --mc-card: #ffffff;
    --mc-border: #d8dee4;
    --mc-text: #1f2328;
    --mc-muted: #59636e;
    --mc-accent: #0969da;
    --mc-accent-hover: #0550ae;
    --mc-notice-bg: #eef5ff;
    --mc-notice-border: #b6d4fe;
    color-scheme: light dark;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --mc-bg: #0d1117;
      --mc-card: #161b22;
      --mc-border: #30363d;
      --mc-text: #e6edf3;
      --mc-muted: #8b949e;
      --mc-accent: #2f81f7;
      --mc-accent-hover: #58a6ff;
      --mc-notice-bg: #122036;
      --mc-notice-border: #1f4b82;
    }
  }
  body {
    background: var(--mc-bg) !important;
    color: var(--mc-text) !important;
  }
  .container-lg > h1:first-child {
    display: none;
  }
  .mc-portal {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    color: var(--mc-text);
    max-width: 960px;
    margin: 0 auto;
    padding: 0.5rem 0 2rem;
  }
  .mc-header {
    margin-bottom: 1.5rem;
  }
  .mc-header h1 {
    margin: 0 0 0.35rem;
    font-size: 2rem;
    font-weight: 700;
    letter-spacing: -0.02em;
    border-bottom: none;
    padding-bottom: 0;
  }
  .mc-subtitle {
    margin: 0;
    color: var(--mc-muted);
    font-size: 1rem;
  }
  .mc-notice {
    display: flex;
    align-items: flex-start;
    gap: 0.75rem;
    padding: 0.9rem 1.1rem;
    margin: 1.25rem 0 1.75rem;
    background: var(--mc-notice-bg);
    border: 1px solid var(--mc-notice-border);
    border-radius: 10px;
    font-size: 0.92rem;
    line-height: 1.5;
  }
  .mc-notice strong {
    font-weight: 600;
  }
  .mc-section-title {
    margin: 0 0 1rem;
    font-size: 0.85rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--mc-muted);
    border-bottom: none;
    padding-bottom: 0;
  }
  .mc-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.1rem;
  }
  .mc-card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    background: var(--mc-card);
    border: 1px solid var(--mc-border);
    border-radius: 12px;
    padding: 1.25rem;
    text-decoration: none !important;
    color: inherit !important;
    transition: transform 0.15s ease, border-color 0.15s ease, box-shadow 0.15s ease;
  }
  .mc-card:hover {
    transform: translateY(-2px);
    border-color: var(--mc-accent);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
    text-decoration: none !important;
  }
  .mc-card-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    margin-bottom: 0.6rem;
  }
  .mc-card-title {
    margin: 0;
    font-size: 1.15rem;
    font-weight: 650;
    color: var(--mc-text);
  }
  .mc-badge {
    font-size: 0.72rem;
    font-weight: 600;
    padding: 0.2rem 0.6rem;
    border-radius: 999px;
    white-space: nowrap;
  }
  .mc-badge-media { background: #fff1e5; color: #bc4c00; }
  .mc-badge-photos { background: #fbefff; color: #6639ba; }
  .mc-badge-security { background: #ddf4ff; color: #0969da; }
  .mc-badge-tools { background: #dafbe1; color: #1a7f37; }
  @media (prefers-color-scheme: dark) {
    .mc-badge-media { background: #3b2313; color: #ffa657; }
    .mc-badge-photos { background: #2e1f47; color: #d2a8ff; }
    .mc-badge-security { background: #122d4f; color: #79c0ff; }
    .mc-badge-tools { background: #123321; color: #7ee787; }
  }
  .mc-card-desc {
    margin: 0 0 1.15rem;
    font-size: 0.9rem;
    line-height: 1.45;
    color: var(--mc-muted);
  }
  .mc-btn {
    display: inline-block;
    text-align: center;
    background: var(--mc-accent);
    color: #ffffff;
    font-size: 0.85rem;
    font-weight: 600;
    padding: 0.55rem 0.95rem;
    border-radius: 8px;
    transition: background 0.15s ease;
  }
  .mc-card:hover .mc-btn {
    background: var(--mc-accent-hover);
  }
  .mc-help {
    margin-top: 2rem;
    padding-top: 1.25rem;
    border-top: 1px solid var(--mc-border);
    color: var(--mc-muted);
    font-size: 0.88rem;
    line-height: 1.6;
  }
  .mc-help summary {
    cursor: pointer;
    font-weight: 600;
    color: var(--mc-text);
  }
  .mc-help ol {
    margin: 0.75rem 0 0;
    padding-left: 1.25rem;
  }
  .mc-help li {
    margin-bottom: 0.35rem;
  }
  .mc-footer {
    margin-top: 1.75rem;
    color: var(--mc-muted);
    font-size: 0.82rem;
    text-align: center;
  }
</style>

<div class="mc-portal">
  <div class="mc-header">
    <h1>Welcome to Madcow</h1>
    <p class="mc-subtitle">Your hub for movies, photos, passwords, and tools.</p>
  </div>
  <div class="mc-notice">
    <span><strong>Before you open a link:</strong> Make sure you are connected to the <strong>NetBird</strong> VPN app (or on home Wi-Fi). These apps are private and won't load otherwise.</span>
  </div>
  <h2 class="mc-section-title">Available Services</h2>
  <div class="mc-grid">
    <a class="mc-card" href="https://jellyfin.madcow.fyi" target="_blank" rel="noopener noreferrer">
      <div>
        <div class="mc-card-top">
          <h3 class="mc-card-title">Jellyfin</h3>
          <span class="mc-badge mc-badge-media">Streaming</span>
        </div>
        <p class="mc-card-desc">Watch movies and TV shows on your phone, laptop, or TV.</p>
      </div>
      <span class="mc-btn">Open Jellyfin &rarr;</span>
    </a>
    <a class="mc-card" href="https://requests.madcow.fyi" target="_blank" rel="noopener noreferrer">
      <div>
        <div class="mc-card-top">
          <h3 class="mc-card-title">Jellyseerr</h3>
          <span class="mc-badge mc-badge-media">Requests</span>
        </div>
        <p class="mc-card-desc">Request a movie or TV show to be added to Jellyfin.</p>
      </div>
      <span class="mc-btn">Request a Title &rarr;</span>
    </a>
    <a class="mc-card" href="https://photos.madcow.fyi" target="_blank" rel="noopener noreferrer">
      <div>
        <div class="mc-card-top">
          <h3 class="mc-card-title">Immich</h3>
          <span class="mc-badge mc-badge-photos">Photos</span>
        </div>
        <p class="mc-card-desc">Back up, browse, and share your photos and videos.</p>
      </div>
      <span class="mc-btn">Open Immich &rarr;</span>
    </a>
    <a class="mc-card" href="https://vault.madcow.fyi" target="_blank" rel="noopener noreferrer">
      <div>
        <div class="mc-card-top">
          <h3 class="mc-card-title">Vaultwarden</h3>
          <span class="mc-badge mc-badge-security">Passwords</span>
        </div>
        <p class="mc-card-desc">Store and autofill passwords securely across your devices.</p>
      </div>
      <span class="mc-btn">Open Vault &rarr;</span>
    </a>
    <a class="mc-card" href="https://pdf.madcow.fyi" target="_blank" rel="noopener noreferrer">
      <div>
        <div class="mc-card-top">
          <h3 class="mc-card-title">Stirling-PDF</h3>
          <span class="mc-badge mc-badge-tools">Tools</span>
        </div>
        <p class="mc-card-desc">Merge, split, compress, convert, and edit PDF files privately.</p>
      </div>
      <span class="mc-btn">Open PDF Tools &rarr;</span>
    </a>
  </div>
  <details class="mc-help">
    <summary>First time here or link not loading?</summary>
    <ol>
      <li>Install the <strong>NetBird</strong> app on your phone or computer and sign in with your invited account.</li>
      <li>Turn NetBird <strong>On</strong> before opening any service above.</li>
      <li>If you use mobile apps (Jellyfin, Immich, or Bitwarden), enter the matching <code>https://*.madcow.fyi</code> address as the server URL.</li>
      <li>Need an invite, password reset, or access? Reach out to Akshat.</li>
    </ol>
  </details>
  <p class="mc-footer">Private access only &middot; madcow.fyi</p>
</div>
