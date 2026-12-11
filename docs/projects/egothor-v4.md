---
title: EGOTHOR v4
description: EGOTHOR v4 is a full-text search platform built around a reusable Java kernel.
wide: true
page_class: project-detail project-egothor-v4
---

<section class="project-hero shell">
  <div>
    <p class="eyebrow"><span></span> Full-text search · Public repository</p>
    <div class="project-title-row"><img src="/assets/images/egothor-v4-mark.svg" alt="" width="86" height="86"><h1>EGOTHOR v4</h1></div>
    <p class="page-lede">EGOTHOR v4 is a full-text search platform built around a reusable Java kernel. Embed it in an application or deploy a search service for regulated environments, with separate access policies for searching indexes and reading source documents.</p>
    <div class="hero-actions"><a class="button button--primary" href="https://www.egothor.org/v4/">Project documentation ↗</a><a class="button button--quiet" href="https://github.com/Egothor/v4">GitHub repository ↗</a></div>
  </div>
  <div class="metric-panel">
    <div><strong>Java 25</strong><span>embeddable search kernel</span><small>Index and search directly from a Java application.</small></div>
    <div><strong>Top-K</strong><span>reproducible ranking</span><small>The kernel ranks results against a fixed index snapshot.</small></div>
    <div><strong>Access</strong><span>policy per index</span><small>The server evaluates the authenticated session and the index policy.</small></div>
    <div><strong>Web Client</strong><span>search and administration</span><small>Users search in the browser and administrators manage indexes.</small></div>
  </div>
</section>

## Platform components

<div class="feature-grid feature-grid--three">
  <article><h3>Search Kernel</h3><p>The Java library builds persistent indexes from immutable segments called barrels. It supports Boolean, phrase and proximity queries.</p></article>
  <article><h3>Analysis and Extraction</h3><p>Extracts and analyzes text from formats such as HTML, Markdown and PDF. Extraction coverage depends on the source format.</p></article>
  <article><h3>Document Store</h3><p>Stores and versions original documents. The Document Server applies its own policy when serving source objects.</p></article>
  <article><h3>Search Server</h3><p>Exposes search, ingestion and index administration over HTTP and enforces index authorization.</p></article>
  <article><h3>Web Client</h3><p>Provides browser interfaces for searching authorized targets and managing indexes and ingestion pipelines.</p></article>
  <article><h3>Integrations</h3><p>The local indexer can build an application-owned index or submit source documents to a managed index.</p></article>
</div>

## Access to indexes and source documents

The Search Server authorizes operations on the target index before executing them. Depending on the configured policy, it checks the session’s clearance, the index classification, compartments and integrity labels, along with conflict rules and access grants. When a user requests an original document, the Document Server makes a separate access decision.

<div class="figure-gallery">
  <figure class="figure-card">
    <img src="/assets/images/project-egothor-v4-team.png" alt="Illustration of a team discussing search and access controls.">
    <figcaption>Applications that embed the search kernel directly implement their own access controls.</figcaption>
  </figure>
</div>

## Get started

<div class="resource-grid resource-grid--three">
  <a href="https://www.egothor.org/v4/kernel/first-index/"><strong>Create your first index ↗</strong><span>Follow the Java tutorial for creating and reopening a persistent index.</span></a>
  <a href="https://www.egothor.org/v4/search-server/deployment/"><strong>Deploy the Search Server ↗</strong><span>Review the standalone and source-enabled deployment options.</span></a>
  <a href="https://www.egothor.org/v4/web-client/user-guide/"><strong>Use the Web Client ↗</strong><span>Choose a search target and interpret results.</span></a>
  <a href="https://www.egothor.org/v4/search-server/security-model/"><strong>Read the security model ↗</strong><span>See how the server decides whether to allow an index operation.</span></a>
  <a href="https://www.egothor.org/v4/status/"><strong>Check deployment scope ↗</strong><span>Review supported configurations and deployment checks.</span></a>
  <a href="/heritage/"><strong>Explore the Egothor lineage →</strong><span>Trace the project back to the original search engine.</span></a>
</div>
