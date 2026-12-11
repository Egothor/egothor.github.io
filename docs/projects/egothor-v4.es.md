---
title: EGOTHOR v4
lang: es
description: EGOTHOR v4 es una plataforma de búsqueda de texto completo con un núcleo reutilizable en Java.
wide: true
page_class: project-detail project-egothor-v4
---

<section class="project-hero shell">
  <div>
    <p class="eyebrow"><span></span> Búsqueda de texto completo · Repositorio público</p>
    <div class="project-title-row"><img src="/assets/images/egothor-v4-mark.svg" alt="" width="86" height="86"><h1>EGOTHOR v4</h1></div>
    <p class="page-lede">EGOTHOR v4 es una plataforma de búsqueda de texto completo con un núcleo reutilizable en Java. El núcleo se puede integrar en una aplicación. Para entornos regulados, la plataforma ofrece un servicio con políticas de acceso independientes para consultar índices y leer documentos originales.</p>
    <div class="hero-actions"><a class="button button--primary" href="https://www.egothor.org/v4/">Documentación del proyecto ↗</a><a class="button button--quiet" href="https://github.com/Egothor/v4">Repositorio en GitHub ↗</a></div>
  </div>
  <div class="metric-panel">
    <div><strong>Java 25</strong><span>núcleo de búsqueda integrable</span><small>Indexación y búsqueda desde una aplicación Java.</small></div>
    <div><strong>Top-K</strong><span>orden reproducible</span><small>El núcleo ordena los resultados a partir de una versión fija del índice.</small></div>
    <div><strong>Acceso</strong><span>política por índice</span><small>El servidor evalúa la sesión autenticada y la política del índice.</small></div>
    <div><strong>Cliente web</strong><span>búsqueda y administración</span><small>Permite buscar y administrar índices desde el navegador.</small></div>
  </div>
</section>

## Componentes de la plataforma

<div class="feature-grid feature-grid--three">
  <article><h3>Núcleo de búsqueda</h3><p>La biblioteca Java construye índices persistentes a partir de segmentos inmutables llamados barrels. Admite consultas booleanas, de frase y de proximidad.</p></article>
  <article><h3>Análisis y extracción</h3><p>Extrae y analiza texto de formatos como HTML, Markdown y PDF. La cobertura de la extracción depende del formato de origen.</p></article>
  <article><h3>Almacén de documentos</h3><p>Conserva y versiona documentos originales. El servidor de documentos aplica su propia política de acceso al servirlos.</p></article>
  <article><h3>Servidor de búsqueda</h3><p>Ofrece búsqueda, ingesta y administración de índices por HTTP y controla el acceso a los índices.</p></article>
  <article><h3>Cliente web</h3><p>Permite buscar en los destinos autorizados y administrar índices y flujos de ingesta desde el navegador.</p></article>
  <article><h3>Integraciones</h3><p>El indexador local puede crear un índice propio de la aplicación o enviar documentos originales a un índice administrado.</p></article>
</div>

## Acceso a índices y documentos originales

El servidor de búsqueda comprueba los permisos sobre el índice de destino antes de ejecutar una operación. Según la configuración, tiene en cuenta el nivel de habilitación de la sesión, la clasificación del índice, los compartimentos, las etiquetas de integridad, las reglas de conflicto y los permisos de acceso. Cuando se solicita un documento original, el servidor de documentos toma una decisión de acceso independiente.

<div class="figure-gallery">
  <figure class="figure-card">
    <img src="/assets/images/project-egothor-v4-team.png" alt="Ilustración de un equipo que analiza la búsqueda y el control de acceso.">
    <figcaption>Las aplicaciones que integran directamente el núcleo de búsqueda implementan sus propios controles de acceso.</figcaption>
  </figure>
</div>

## Primeros pasos

<div class="resource-grid resource-grid--three">
  <a href="https://www.egothor.org/v4/kernel/first-index/"><strong>Crear el primer índice ↗</strong><span>Tutorial de Java para crear y volver a abrir un índice persistente.</span></a>
  <a href="https://www.egothor.org/v4/search-server/deployment/"><strong>Desplegar el servidor de búsqueda ↗</strong><span>Consulta las opciones de despliegue autónomo y con servidor de documentos.</span></a>
  <a href="https://www.egothor.org/v4/web-client/user-guide/"><strong>Usar el cliente web ↗</strong><span>Elige un destino de búsqueda e interpreta los resultados.</span></a>
  <a href="https://www.egothor.org/v4/search-server/security-model/"><strong>Consultar el modelo de seguridad ↗</strong><span>Descubre cómo decide el servidor si autoriza una operación sobre un índice.</span></a>
  <a href="https://www.egothor.org/v4/status/"><strong>Revisar el alcance del despliegue ↗</strong><span>Consulta las configuraciones admitidas y las comprobaciones de despliegue.</span></a>
  <a href="/es/heritage/"><strong>Explorar la trayectoria de Egothor →</strong><span>Recorre la historia del proyecto desde el motor de búsqueda original.</span></a>
</div>
