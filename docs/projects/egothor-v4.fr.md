---
title: EGOTHOR v4
lang: fr
description: EGOTHOR v4 est une plateforme de recherche plein texte construite autour d’un noyau Java réutilisable.
wide: true
page_class: project-detail project-egothor-v4
---

<section class="project-hero shell">
  <div>
    <p class="eyebrow"><span></span> Recherche plein texte · Dépôt public</p>
    <div class="project-title-row"><img src="/assets/images/egothor-v4-mark.svg" alt="" width="86" height="86"><h1>EGOTHOR v4</h1></div>
    <p class="page-lede">EGOTHOR v4 est une plateforme de recherche plein texte construite autour d’un noyau Java réutilisable. Le noyau peut être intégré à une application. Pour les environnements réglementés, la plateforme peut être déployée avec des politiques d’accès distinctes pour interroger les index et consulter les documents originaux.</p>
    <div class="hero-actions"><a class="button button--primary" href="https://www.egothor.org/v4/">Documentation du projet ↗</a><a class="button button--quiet" href="https://github.com/Egothor/v4">Dépôt GitHub ↗</a></div>
  </div>
  <div class="metric-panel">
    <div><strong>Java 25</strong><span>noyau de recherche intégrable</span><small>Indexation et recherche depuis une application Java.</small></div>
    <div><strong>Top-K</strong><span>classement reproductible</span><small>Le noyau classe les résultats à partir d’une version fixe de l’index.</small></div>
    <div><strong>Accès</strong><span>politique par index</span><small>Le serveur vérifie la session authentifiée et la politique de l’index.</small></div>
    <div><strong>Client web</strong><span>recherche et administration</span><small>Recherche et gestion des index depuis le navigateur.</small></div>
  </div>
</section>

## Composants de la plateforme

<div class="feature-grid feature-grid--three">
  <article><h3>Noyau de recherche</h3><p>La bibliothèque Java construit des index persistants à partir de segments immuables appelés barrels. Elle prend en charge les requêtes booléennes, par expression et par proximité.</p></article>
  <article><h3>Analyse et extraction</h3><p>Extrait et analyse le texte de formats comme HTML, Markdown et PDF. La couverture de l’extraction dépend du format source.</p></article>
  <article><h3>Stockage documentaire</h3><p>Conserve les documents originaux et leurs versions. Le serveur de documents applique sa propre politique d’accès lors de la consultation.</p></article>
  <article><h3>Serveur de recherche</h3><p>Expose la recherche, l’ingestion et l’administration des index via HTTP et contrôle les accès aux index.</p></article>
  <article><h3>Client web</h3><p>Permet d’interroger les cibles autorisées et de gérer les index et les chaînes d’ingestion depuis le navigateur.</p></article>
  <article><h3>Intégrations</h3><p>L’outil d’indexation locale peut créer un index propre à l’application ou soumettre des documents originaux à un index géré.</p></article>
</div>

## Accès aux index et aux documents originaux

Le serveur de recherche vérifie les droits sur l’index cible avant d’exécuter une opération. Selon la configuration, il tient compte de l’habilitation de la session, de la classification de l’index, des compartiments, des labels d’intégrité, des règles de conflit et des droits d’accès. Lorsqu’un document original est demandé, le serveur de documents prend une décision d’accès indépendante.

<div class="figure-gallery">
  <figure class="figure-card">
    <img src="/assets/images/project-egothor-v4-team.png" alt="Illustration d’une équipe qui examine la recherche et le contrôle d’accès.">
    <figcaption>Les applications qui intègrent directement le noyau de recherche mettent en œuvre leurs propres contrôles d’accès.</figcaption>
  </figure>
</div>

## Premiers pas

<div class="resource-grid resource-grid--three">
  <a href="https://www.egothor.org/v4/kernel/first-index/"><strong>Créer un premier index ↗</strong><span>Suivez le tutoriel Java pour créer et rouvrir un index persistant.</span></a>
  <a href="https://www.egothor.org/v4/search-server/deployment/"><strong>Déployer le serveur de recherche ↗</strong><span>Consultez les options de déploiement autonome ou avec le serveur de documents.</span></a>
  <a href="https://www.egothor.org/v4/web-client/user-guide/"><strong>Utiliser le client web ↗</strong><span>Choisissez une cible de recherche et interprétez les résultats.</span></a>
  <a href="https://www.egothor.org/v4/search-server/security-model/"><strong>Consulter le modèle de sécurité ↗</strong><span>Découvrez comment le serveur autorise les opérations sur les index.</span></a>
  <a href="https://www.egothor.org/v4/status/"><strong>Vérifier le périmètre du déploiement ↗</strong><span>Consultez les configurations prises en charge et les vérifications de déploiement.</span></a>
  <a href="/fr/heritage/"><strong>Explorer la lignée Egothor →</strong><span>Remontez jusqu’au moteur de recherche d’origine.</span></a>
</div>
