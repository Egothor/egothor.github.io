---
title: EGOTHOR v4
lang: de
description: EGOTHOR v4 ist eine Plattform für die Volltextsuche mit einem wiederverwendbaren Java-Suchkern.
wide: true
page_class: project-detail project-egothor-v4
---

<section class="project-hero shell">
  <div>
    <p class="eyebrow"><span></span> Volltextsuche · Öffentliches Repository</p>
    <div class="project-title-row"><img src="/assets/images/egothor-v4-mark.svg" alt="" width="86" height="86"><h1>EGOTHOR v4</h1></div>
    <p class="page-lede">EGOTHOR v4 ist eine Plattform für die Volltextsuche mit einem wiederverwendbaren Java-Suchkern. Der Kern lässt sich in Anwendungen einbetten. Für regulierte Umgebungen steht ein Suchdienst mit getrennten Zugriffsrichtlinien für Suchindizes und Originaldokumente bereit.</p>
    <div class="hero-actions"><a class="button button--primary" href="https://www.egothor.org/v4/">Projektdokumentation ↗</a><a class="button button--quiet" href="https://github.com/Egothor/v4">GitHub-Repository ↗</a></div>
  </div>
  <div class="metric-panel">
    <div><strong>Java 25</strong><span>einbettbarer Suchkern</span><small>Direkt aus einer Java-Anwendung indexieren und suchen.</small></div>
    <div><strong>Top-K</strong><span>reproduzierbare Rangfolge</span><small>Der Kern bestimmt die Rangfolge anhand eines festen Indexstands.</small></div>
    <div><strong>Zugriff</strong><span>Richtlinien pro Index</span><small>Der Server prüft die authentifizierte Sitzung und die Richtlinien des Index.</small></div>
    <div><strong>Webclient</strong><span>Suche und Verwaltung</span><small>Im Browser lassen sich Indizes durchsuchen und verwalten.</small></div>
  </div>
</section>

## Komponenten der Plattform

<div class="feature-grid feature-grid--three">
  <article><h3>Suchkern</h3><p>Die Java-Bibliothek erstellt persistente Indizes aus unveränderlichen Segmenten, den sogenannten Barrels. Sie unterstützt boolesche Abfragen, Phrasen- und Abstandssuche.</p></article>
  <article><h3>Analyse und Extraktion</h3><p>Extrahiert und analysiert Text aus Formaten wie HTML, Markdown und PDF. Welche Inhalte erfasst werden, hängt vom Quellformat ab.</p></article>
  <article><h3>Dokumentspeicher</h3><p>Speichert und versioniert Originaldokumente. Der Dokumentserver wendet beim Abruf eigene Zugriffsrichtlinien an.</p></article>
  <article><h3>Suchserver</h3><p>Stellt Suche, Aufnahme von Inhalten und Indexverwaltung über HTTP bereit und kontrolliert den Zugriff auf Indizes.</p></article>
  <article><h3>Webclient</h3><p>Bietet im Browser Zugriff auf freigegebene Suchziele und Funktionen zur Verwaltung von Indizes und Aufnahmepipelines.</p></article>
  <article><h3>Integrationen</h3><p>Das lokale Indexierungswerkzeug kann einen anwendungseigenen Index erstellen oder Originaldokumente an einen verwalteten Index übermitteln.</p></article>
</div>

## Zugriff auf Indizes und Originaldokumente

Der Suchserver prüft vor jeder Operation die Berechtigung für den Zielindex. Je nach Konfiguration berücksichtigt er die Freigabestufe der Sitzung, die Klassifizierung des Index, Kompartimente und Integritätsstufen sowie Konfliktregeln und Zugriffsrechte. Beim Abruf eines Originaldokuments entscheidet der Dokumentserver separat über den Zugriff.

<div class="figure-gallery">
  <figure class="figure-card">
    <img src="/assets/images/project-egothor-v4-team.png" alt="Illustration eines Teams bei der Besprechung von Suche und Zugriffskontrolle.">
    <figcaption>Anwendungen, die den Suchkern direkt einbetten, implementieren ihre eigene Zugriffskontrolle.</figcaption>
  </figure>
</div>

## Erste Schritte

<div class="resource-grid resource-grid--three">
  <a href="https://www.egothor.org/v4/kernel/first-index/"><strong>Ersten Index erstellen ↗</strong><span>Das Java-Tutorial zeigt, wie ein persistenter Index erstellt und erneut geöffnet wird.</span></a>
  <a href="https://www.egothor.org/v4/search-server/deployment/"><strong>Suchserver bereitstellen ↗</strong><span>Bereitstellung als eigenständiger Dienst oder zusammen mit dem Dokumentserver.</span></a>
  <a href="https://www.egothor.org/v4/web-client/user-guide/"><strong>Webclient verwenden ↗</strong><span>Suchziel auswählen und Ergebnisse einordnen.</span></a>
  <a href="https://www.egothor.org/v4/search-server/security-model/"><strong>Sicherheitsmodell lesen ↗</strong><span>Nachlesen, wie der Server den Zugriff auf einen Index prüft.</span></a>
  <a href="https://www.egothor.org/v4/status/"><strong>Bereitstellung prüfen ↗</strong><span>Unterstützte Konfigurationen und Prüfschritte nachlesen.</span></a>
  <a href="/de/heritage/"><strong>Egothor-Entwicklungslinie erkunden →</strong><span>Die Entwicklung bis zur ursprünglichen Suchmaschine zurückverfolgen.</span></a>
</div>
