---
title: EGOTHOR v4
lang: zh
description: EGOTHOR v4 是一个以可复用 Java 搜索内核为基础的全文搜索平台。
wide: true
page_class: project-detail project-egothor-v4
---

<section class="project-hero shell">
  <div>
    <p class="eyebrow"><span></span> 全文搜索 · 公开代码仓库</p>
    <div class="project-title-row"><img src="/assets/images/egothor-v4-mark.svg" alt="" width="86" height="86"><h1>EGOTHOR v4</h1></div>
    <p class="page-lede">EGOTHOR v4 是一个以可复用 Java 搜索内核为基础的全文搜索平台。应用程序可直接嵌入搜索内核。平台也可部署在受监管环境中，对索引查询和原始文档读取分别实施访问控制。</p>
    <div class="hero-actions"><a class="button button--primary" href="https://www.egothor.org/v4/">项目文档 ↗</a><a class="button button--quiet" href="https://github.com/Egothor/v4">GitHub 代码仓库 ↗</a></div>
  </div>
  <div class="metric-panel">
    <div><strong>Java 25</strong><span>可嵌入的搜索内核</span><small>直接在 Java 应用程序中建立索引并执行搜索。</small></div>
    <div><strong>Top-K</strong><span>可复现的排序</span><small>内核基于固定的索引快照对结果进行排序。</small></div>
    <div><strong>访问控制</strong><span>按索引配置策略</span><small>服务器检查已认证的会话及索引的访问策略。</small></div>
    <div><strong>Web 客户端</strong><span>搜索与管理</span><small>可在浏览器中搜索和管理索引。</small></div>
  </div>
</section>

## 平台组件

<div class="feature-grid feature-grid--three">
  <article><h3>搜索内核</h3><p>Java 库使用称为 barrel 的不可变分段构建持久化索引，支持布尔查询、短语查询和邻近查询。</p></article>
  <article><h3>分析与提取</h3><p>从 HTML、Markdown 和 PDF 等格式中提取并分析文本。可提取的内容取决于源文件格式。</p></article>
  <article><h3>文档存储</h3><p>保存原始文档及其版本。读取原始文档时，文档服务器执行独立的访问策略。</p></article>
  <article><h3>搜索服务器</h3><p>通过 HTTP 提供搜索、内容摄取和索引管理，并执行索引访问控制。</p></article>
  <article><h3>Web 客户端</h3><p>可在浏览器中查询已授权的搜索目标，并管理索引和内容摄取管道。</p></article>
  <article><h3>集成工具</h3><p>本地索引工具可建立由应用程序管理的索引，也可将原始文档提交到托管索引。</p></article>
</div>

## 索引与原始文档的访问控制

搜索服务器在执行操作前检查会话是否有权操作目标索引。根据配置，服务器会评估会话的许可级别、索引的保密级别、隔离域、完整性标签、冲突规则和访问权限。请求原始文档时，文档服务器会独立作出访问决定。

<div class="figure-gallery">
  <figure class="figure-card">
    <img src="/assets/images/project-egothor-v4-team.png" alt="团队讨论搜索与访问控制的示意图。">
    <figcaption>直接嵌入搜索内核的应用程序需要自行实施访问控制。</figcaption>
  </figure>
</div>

## 入门指南

<div class="resource-grid resource-grid--three">
  <a href="https://www.egothor.org/v4/kernel/first-index/"><strong>创建第一个索引 ↗</strong><span>按 Java 教程创建并重新打开持久化索引。</span></a>
  <a href="https://www.egothor.org/v4/search-server/deployment/"><strong>部署搜索服务器 ↗</strong><span>了解独立部署和配合文档服务器部署的方式。</span></a>
  <a href="https://www.egothor.org/v4/web-client/user-guide/"><strong>使用 Web 客户端 ↗</strong><span>选择搜索目标并解读结果。</span></a>
  <a href="https://www.egothor.org/v4/search-server/security-model/"><strong>了解安全模型 ↗</strong><span>查看服务器如何决定是否允许索引操作。</span></a>
  <a href="https://www.egothor.org/v4/status/"><strong>核对部署范围 ↗</strong><span>查看支持的配置和部署检查项。</span></a>
  <a href="/zh/heritage/"><strong>了解 Egothor 的发展历程 →</strong><span>追溯到最初的 Egothor 搜索引擎。</span></a>
</div>
