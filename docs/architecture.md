---
layout: maatha
title: System Architecture
permalink: /architecture/
---

<link rel="stylesheet" href="{{ '/assets/css/architecture.css' | relative_url }}">

<div class="arc-page" id="top">
  <aside class="arc-sidebar" aria-label="Architecture page sections">
    <a class="arc-back" href="{{ '/' | relative_url }}">← MaathaCare</a>
    <p class="arc-sidebar-label">ON THIS PAGE</p>
    <nav>
      <a href="#overview">Overview</a>
      <a href="#diagram">Architecture diagram</a>
      <a href="#layers">System components</a>
      <a href="#request-flow">Request flow</a>
      <a href="#database">Data and storage</a>
      <a href="#security">Authentication and security</a>
      <a href="#notifications">Notifications</a>
      <a href="#deployment">Deployment</a>
    </nav>
    <div class="arc-sidebar-more">
      <p class="arc-sidebar-label">RELATED PAGES</p>
      <a href="{{ '/developer/' | relative_url }}">Developer guide ↗</a>
      <a href="{{ '/features/' | relative_url }}">Features ↗</a>
      <a href="{{ '/testing/' | relative_url }}">Testing &amp; results ↗</a>
    </div>
  </aside>

  <main class="arc-main">
    <header class="arc-hero" id="overview">
      <p class="arc-eyebrow">MAATHACARE / PLATFORM DESIGN</p>
      <h1>System architecture<span>.</span></h1>
      <p class="arc-lead">One shared backend connects the Mother and Public Health Midwife mobile experiences with the administrative web portal, keeping application data and server-side services in a central system.</p>
      <div class="arc-meta"><span>Three-tier architecture</span><span>REST APIs</span><span>Role-specific interfaces</span></div>
    </header>

    <section class="arc-section" id="diagram">
      <div class="arc-heading"><p class="arc-eyebrow">01 / SYSTEM OVERVIEW</p><h2>How the platform connects.</h2><p>The diagram below summarizes the components documented on the existing Architecture page. Connections represent logical communication, not a network topology or a claim about separate microservices.</p></div>

      <figure class="arc-diagram">
        <div class="arc-diagram-heading"><strong>Application interfaces</strong><span>Client layer</span></div>
        <div class="arc-client-grid">
          <div class="arc-node arc-client"><span class="arc-node-icon" aria-hidden="true">◯</span><small>ANDROID APPLICATION</small><h3>Mother app</h3><p>Pregnancy information, appointments, and personal records</p><span class="arc-node-tech">React Native</span></div>
          <div class="arc-node arc-client"><span class="arc-node-icon" aria-hidden="true">◯</span><small>ANDROID APPLICATION</small><h3>PHM app</h3><p>Clinic scheduling, maternal records, and follow-up workflows</p><span class="arc-node-tech">React Native</span></div>
          <div class="arc-node arc-client"><span class="arc-node-icon" aria-hidden="true">▣</span><small>WEB APPLICATION</small><h3>Admin portal</h3><p>Administrative information and authorized management functions</p><span class="arc-node-tech">React.js · Vercel</span></div>
        </div>
        <div class="arc-connector"><span class="arc-line"></span><span class="arc-line-label">HTTPS / REST API requests and responses</span><span class="arc-connector-arrow">↓</span></div>
        <div class="arc-node arc-api"><div class="arc-node-row"><div><small>APPLICATION LAYER</small><h3>Spring Boot REST API</h3><p>Request handling, business logic, authorization and database access</p></div><span class="arc-pill">Java · Railway</span></div><div class="arc-api-details"><span>JWT-authenticated requests</span><span>Role-dependent access</span><span>Backend services</span></div></div>
        <div class="arc-bottom-connectors"><span>↕ Data operations</span><span>→ Configured reminder workflows</span></div>
        <div class="arc-services">
          <div class="arc-node arc-service"><small>DATA LAYER</small><h3>PostgreSQL</h3><p>Maternal records, clinic appointments, symptoms and related application data</p><span class="arc-node-tech">Supabase</span></div>
          <div class="arc-node arc-service"><small>SUPPORTING INTEGRATIONS</small><h3>Notifications</h3><p>Push and SMS mechanisms associated with supported reminder workflows</p><span class="arc-node-tech">Configuration-dependent</span></div>
        </div>
        <figcaption>Conceptual architecture derived from the existing project documentation. Notification-provider details and exact integrations should be checked against the current deployment and Developer Guide.</figcaption>
      </figure>
    </section>

    <section class="arc-section" id="layers">
      <div class="arc-heading"><p class="arc-eyebrow">02 / COMPONENTS</p><h2>Three layers. Clear responsibilities.</h2><p>The system separates user-facing functionality from server-side processing and persistent data storage.</p></div>
      <div class="arc-layer-list">
        <article><div class="arc-layer-no">01</div><div><p class="arc-kicker">PRESENTATION LAYER</p><h3>Mobile apps and web portal</h3><p>The Mother and PHM interfaces are developed using React Native. The administrative portal uses React.js. Each presents features suited to its role and communicates with the backend through API requests.</p><div class="arc-tags"><span>Mother</span><span>PHM</span><span>Administrator</span></div></div></article>
        <article><div class="arc-layer-no">02</div><div><p class="arc-kicker">APPLICATION LAYER</p><h3>Java Spring Boot backend</h3><p>The REST API is the shared entry point for frontend requests. The backend processes application logic, evaluates access permissions and performs the required data operations. It is hosted on Railway.</p><div class="arc-tags"><span>REST endpoints</span><span>JWT</span><span>Business logic</span></div></div></article>
        <article><div class="arc-layer-no">03</div><div><p class="arc-kicker">PERSISTENCE LAYER</p><h3>Supabase PostgreSQL</h3><p>The database stores the records used by the application, including maternal information, appointments, symptom records and related healthcare data. The backend reads and writes records as needed.</p><div class="arc-tags"><span>PostgreSQL</span><span>Persistent records</span></div></div></article>
      </div>
    </section>

    <section class="arc-section" id="request-flow">
      <div class="arc-heading"><p class="arc-eyebrow">03 / REQUEST LIFECYCLE</p><h2>What happens when a user takes an action?</h2><p>A typical authenticated operation follows the same high-level sequence, regardless of whether it starts in the mobile application or web portal.</p></div>
      <ol class="arc-steps">
        <li><strong>Interaction</strong><p>An authenticated user selects an action in a role-specific interface.</p></li>
        <li><strong>API request</strong><p>The client sends a request to a backend REST endpoint over HTTPS.</p></li>
        <li><strong>Validation and authorization</strong><p>The backend checks the request and the user's access permissions.</p></li>
        <li><strong>Processing</strong><p>Backend logic runs and reads or updates PostgreSQL records where required.</p></li>
        <li><strong>API response</strong><p>The server returns the result to the requesting client.</p></li>
        <li><strong>Interface update</strong><p>The frontend displays the returned data or outcome to the user.</p></li>
      </ol>
    </section>

    <section class="arc-section" id="database">
      <div class="arc-heading"><p class="arc-eyebrow">04 / DATA</p><h2>One persistent data layer.</h2><p>PostgreSQL, hosted through Supabase, provides central storage for application records.</p></div>
      <div class="arc-data-grid">
        <div><strong>Maternal information</strong><p>Personal and pregnancy-related information used by authorized features.</p></div>
        <div><strong>Clinic appointments</strong><p>Scheduled visits and appointment details used by Mother and PHM workflows.</p></div>
        <div><strong>Symptom records</strong><p>Saved records supporting symptom history and tracking.</p></div>
        <div><strong>Other healthcare data</strong><p>Additional records required by implemented maternal healthcare functions.</p></div>
      </div>
      <div class="arc-note"><strong>Database diagram</strong><p>The existing Architecture page mentions an entity-relationship diagram as a possible documentation aid, but does not publish a verified schema diagram. This page therefore avoids inventing tables or relationships.</p></div>
    </section>

    <section class="arc-section" id="security">
      <div class="arc-heading"><p class="arc-eyebrow">05 / ACCESS CONTROL</p><h2>Authentication belongs at the API boundary.</h2><p>The documented design uses JWT-based authentication and role-specific authorization for protected requests.</p></div>
      <div class="arc-security"><div class="arc-security-symbol" aria-hidden="true">✳</div><div><h3>Protected requests</h3><p>Following authentication, protected requests include the credentials required by the backend. Server-side checks determine whether a user may access or change the requested resources.</p><div class="arc-tags"><span>Authentication</span><span>JWT access</span><span>Authorization</span><span>Role restrictions</span></div></div></div>
      <p class="arc-muted">This describes the documented security architecture, not the results of an independent security audit. See Testing &amp; Results for recorded role-access tests.</p>
    </section>

    <section class="arc-section" id="notifications">
      <div class="arc-heading"><p class="arc-eyebrow">06 / REMINDERS</p><h2>Notifications extend the core workflow.</h2><p>MaathaCare's architecture includes notification mechanisms for supported healthcare reminders.</p></div>
      <div class="arc-notif-list"><div><span>01</span><div><h3>Appointment notifications</h3><p>Reminder workflows associated with scheduled clinic appointments.</p></div></div><div><span>02</span><div><h3>Supplement reminders</h3><p>Notifications associated with configured supplement schedules.</p></div></div><div><span>03</span><div><h3>Push and SMS mechanisms</h3><p>The existing Architecture page identifies Firebase Cloud Messaging and SMS as possible or configured mechanisms. Their precise active delivery paths depend on the deployed implementation.</p></div></div></div>
      <div class="arc-note"><strong>Implementation note</strong><p>Do not interpret this as confirmation that both FCM and SMS are actively delivering every reminder. Refer to the Developer Guide and live configuration when documenting provider-specific behavior.</p></div>
    </section>

    <section class="arc-section" id="deployment">
      <div class="arc-heading"><p class="arc-eyebrow">07 / DEPLOYMENT</p><h2>Where each component runs.</h2><p>The project uses separate hosting environments for its interfaces, API, database, and documentation website.</p></div>
      <div class="arc-deploy-list" role="table" aria-label="Deployment platforms"><div class="arc-deploy-row arc-deploy-head" role="row"><span role="columnheader">Component</span><span role="columnheader">Platform</span></div><div class="arc-deploy-row" role="row"><span role="cell">Mother application</span><strong role="cell">Android</strong></div><div class="arc-deploy-row" role="row"><span role="cell">PHM application</span><strong role="cell">Android</strong></div><div class="arc-deploy-row" role="row"><span role="cell">Administrative portal</span><strong role="cell">Vercel</strong></div><div class="arc-deploy-row" role="row"><span role="cell">Spring Boot API</span><strong role="cell">Railway</strong></div><div class="arc-deploy-row" role="row"><span role="cell">PostgreSQL database</span><strong role="cell">Supabase</strong></div><div class="arc-deploy-row" role="row"><span role="cell">Project website</span><strong role="cell">GitHub Pages</strong></div></div>
    </section>

    <footer class="arc-footer"><p class="arc-eyebrow">EXPLORE FURTHER</p><h2>From architecture to implementation.</h2><div class="arc-footer-links"><a href="{{ '/developer/' | relative_url }}">Developer documentation <span>↗</span></a><a href="{{ '/features/' | relative_url }}">Platform features <span>↗</span></a><a href="{{ '/testing/' | relative_url }}">Testing &amp; results <span>↗</span></a></div></footer>
  </main>
</div>
