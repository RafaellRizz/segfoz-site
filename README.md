<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>SegFoz – Muralha Inteligente (Facial & Placas)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="SegFoz – Sistema de monitoramento inteligente com reconhecimento facial e leitura de placas veiculares em Foz do Iguaçu.">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    body {
      background: #0b1020;
      color: #f4f4f4;
      line-height: 1.6;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 999;
      background: rgba(5, 8, 20, 0.96);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid #20263d;
    }

    .nav-container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0.8rem 1.5rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .logo {
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-size: 0.9rem;
    }

    .logo span {
      color: #4de2b4;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 1.2rem;
      font-size: 0.9rem;
    }

    nav li a {
      opacity: 0.8;
    }

    nav li a:hover {
      opacity: 1;
    }

    .btn-nav {
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      border: 1px solid #4de2b4;
      font-size: 0.85rem;
    }

    main {
      max-width: 1100px;
      margin: 0 auto;
      padding: 1.5rem;
    }

    .hero {
      display: grid;
      grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
      gap: 2rem;
      align-items: center;
      padding: 2rem 0 3rem;
    }

    .hero-title {
      font-size: clamp(1.9rem, 3vw, 2.4rem);
      margin-bottom: 1rem;
    }

    .hero-title span {
      color: #4de2b4;
    }

    .hero-subtitle {
      font-size: 0.98rem;
      max-width: 34rem;
      opacity: 0.85;
      margin-bottom: 1.3rem;
    }

    .hero-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 0.6rem;
      margin-bottom: 1.2rem;
      font-size: 0.8rem;
    }

    .badge {
      border-radius: 999px;
      border: 1px solid #20263d;
      padding: 0.2rem 0.7rem;
      opacity: 0.85;
    }

    .hero-cta {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      margin-bottom: 1rem;
    }

    .btn-primary {
      background: #4de2b4;
      color: #050814;
      border-radius: 999px;
      padding: 0.7rem 1.4rem;
      font-size: 0.9rem;
      border: none;
      cursor: pointer;
      font-weight: 600;
    }

    .btn-secondary {
      border-radius: 999px;
      padding: 0.7rem 1.4rem;
      font-size: 0.9rem;
      border: 1px solid #4de2b4;
      background: transparent;
      cursor: pointer;
      font-weight: 500;
    }

    .hero-footnote {
      font-size: 0.75rem;
      opacity: 0.7;
    }

    .hero-panel {
      border-radius: 1.2rem;
      border: 1px solid #20263d;
      background: radial-gradient(circle at top, #1a2740 0, #050814 55%);
      padding: 1.4rem 1.4rem 1.2rem;
      font-size: 0.82rem;
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      margin-bottom: 0.9rem;
    }

    .status-dot {
      width: 9px;
      height: 9px;
      border-radius: 999px;
      background: #4de2b4;
      box-shadow: 0 0 12px rgba(77,226,180,0.7);
    }

    .panel-title {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.09em;
      opacity: 0.75;
    }

    .alert-list {
      border-radius: 0.8rem;
      border: 1px solid #20263d;
      padding: 0.7rem;
      margin-bottom: 0.9rem;
      background: rgba(5, 8, 20, 0.7);
      max-height: 210px;
      overflow: auto;
    }

    .alert-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.35rem 0.1rem;
      border-bottom: 1px dashed rgba(255,255,255,0.04);
      font-size: 0.78rem;
    }

    .alert-item:last-child {
      border-bottom: none;
    }

    .alert-tag {
      font-size: 0.7rem;
      padding: 0.2rem 0.5rem;
      border-radius: 999px;
      background: rgba(255, 99, 132, 0.18);
      border: 1px solid rgba(255, 99, 132, 0.7);
    }

    .alert-tag.green {
      background: rgba(77, 226, 180, 0.1);
      border-color: rgba(77, 226, 180, 0.8);
    }

    .alert-meta {
      font-size: 0.7rem;
      opacity: 0.7;
    }

    .panel-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.75rem;
      opacity: 0.8;
    }

    section {
      margin-bottom: 3rem;
    }

    h2.section-title {
      font-size: 1.2rem;
      margin-bottom: 0.8rem;
    }

    .section-subtitle {
      font-size: 0.9rem;
      opacity: 0.8;
      margin-bottom: 1.3rem;
      max-width: 32rem;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 1.3rem;
    }

    .grid-card {
      border-radius: 0.9rem;
      border: 1px solid #20263d;
      padding: 1rem;
      font-size: 0.86rem;
      background: rgba(7, 11, 30, 0.9);
    }

    .grid-card h3 {
      font-size: 0.96rem;
      margin-bottom: 0.4rem;
    }

    .muted {
      opacity: 0.75;
      font-size: 0.83rem;
    }

    .tagline {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.18em;
      opacity: 0.7;
      margin-bottom: 0.35rem;
    }

    .stack {
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    ul.checklist {
      list-style: none;
      padding-left: 0;
      font-size: 0.86rem;
    }

    ul.checklist li::before {
      content: "✓";
      margin-right: 0.4rem;
      color: #4de2b4;
    }

    .contact-box {
      border-radius: 0.9rem;
      border: 1px solid #20263d;
      padding: 1.2rem;
      font-size: 0.88rem;
      background: rgba(7, 11, 30, 0.9);
      display: grid;
      grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr);
      gap: 1.3rem;
    }

    .contact-box input,
    .contact-box textarea {
      width: 100%;
      padding: 0.6rem 0.7rem;
      border-radius: 0.6rem;
      border: 1px solid #303955;
      background: #050814;
      color: #f4f4f4;
      font-size: 0.85rem;
      margin-bottom: 0.65rem;
    }

    .contact-box textarea {
      min-height: 95px;
      resize: vertical;
    }

    .contact-box label {
      font-size: 0.78rem;
      opacity: 0.8;
      display: block;
      margin-bottom: 0.2rem;
    }

    footer {
      border-top: 1px solid #20263d;
      padding: 1.3rem 1.5rem 1.4rem;
      font-size: 0.78rem;
      max-width: 1100px;
      margin: 0 auto;
      opacity: 0.7;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    @media (max-width: 880px) {
      .hero {
        grid-template-columns: minmax(0, 1fr);
      }

      .hero-panel {
        order: -1;
      }

      nav ul {
        display: none;
      }

      .contact-box {
        grid-template-columns: minmax(0, 1fr);
      }

      .grid-3 {
        grid-template-columns: minmax(0, 1fr);
      }
    }
  </style>
</head>
<body>

<header>
  <div class="nav-container">
    <div class="logo">
      SEG<span>FOZ</span>
    </div>
    <nav>
      <ul>
        <li><a href="#projeto">Projeto</a></li>
        <li><a href="#tecnologia">Tecnologia</a></li>
        <li><a href="#funcionalidades">Funcionalidades</a></li>
        <li><a href="#contato" class="btn-nav">Contato</a></li>
      </ul>
    </nav>
  </div>
</header>

<main>
  <!-- HERO -->
  <section class="hero" id="topo">
    <div>
      <div class="tagline">Foz do Iguaçu • PR</div>
      <h1 class="hero-title">
        Muralha Inteligente<br>
        <span>Reconhecimento Facial & Leitura de Placas</span>
      </h1>
      <p class="hero-subtitle">
        Plataforma de monitoramento inteligente da <strong>SegFoz</strong>, focada em
        reconhecimento facial e leitura automática de placas para apoiar as forças de segurança
        na identificação de pessoas e veículos em situação de alerta.
      </p>

      <div class="hero-badges">
        <span class="badge">Alertas em tempo real</span>
        <span class="badge">IA aplicada à segurança</span>
        <span class="badge">Baseado em câmeras IP</span>
      </div>

      <div class="hero-cta">
        <a href="#contato"><button class="btn-primary">Quero apresentar este projeto</button></a>
        <a href="#projeto"><button class="btn-secondary">Ver detalhes técnicos</button></a>
      </div>

      <p class="hero-footnote">
        Ideal para prefeituras, guardas municipais, condomínios e centrais de monitoramento.
      </p>
    </div>

    <!-- Painel lateral simulando alertas -->
    <aside class="hero-panel" aria-label="Painel de alertas de exemplo">
      <div class="panel-header">
        <div>
          <div class="panel-title">Central de Alertas – Demo</div>
          <div class="alert-meta">Reconhecimento Facial & Placas</div>
        </div>
        <div class="status-dot"></div>
      </div>

      <div class="alert-list">
        <div class="alert-item">
          <div>
            <div>Face suspeita identificada</div>
            <div class="alert-meta">Câmera 03 • Terminal Turístico</div>
          </div>
          <span class="alert-tag">ALERTA</span>
        </div>

        <div class="alert-item">
          <div>
            <div>Placa em lista de roubo</div>
            <div class="alert-meta">ABC-1D23 • Câmera 07 • Acesso BR</div>
          </div>
          <span class="alert-tag">CRÍTICO</span>
        </div>

        <div class="alert-item">
          <div>
            <div>Face em monitoramento</div>
            <div class="alert-meta">Câmera 02 • Centro</div>
          </div>
          <span class="alert-tag green">EM ANÁLISE</span>
        </div>

        <div class="alert-item">
          <div>
            <div>Passagem de veículo autorizado</div>
            <div class="alert-meta">Câmera 01 • Portaria</div>
          </div>
          <span class="alert-tag green">OK</span>
        </div>
      </div>

      <div class="panel-footer">
        <span>Latência média: &lt; 7s</span>
        <span>Online 24/7</span>
      </div>
    </aside>
  </section>

  <!-- SOBRE O PROJETO -->
  <section id="projeto">
    <h2 class="section-title">Sobre o projeto “Muralha Inteligente”</h2>
    <p class="section-subtitle">
      Projeto inspirado em referências como Muralha Digital e Smart Sampa, adaptado para a
      realidade de Foz do Iguaçu e de cidades que precisam de uma solução moderna de
      videomonitoramento com foco em <strong>reconhecimento facial</strong> e
      <strong>leitura automática de placas</strong>.
    </p>

    <div class="grid-3">
      <div class="grid-card">
        <h3>Reconhecimento facial</h3>
        <p class="muted">
          Identificação de pessoas de interesse a partir de câmeras IP, com base em cadastros
          autorizados. Geração de alertas em tempo quase real para operadores treinados.
        </p>
      </div>

      <div class="grid-card">
        <h3>Leitura automática de placas</h3>
        <p class="muted">
          Captura de placas em vias, portarias e acessos. Consulta em listas de veículos roubados,
          furtados ou bloqueados, com histórico de passagens por câmera e horário.
        </p>
      </div>

      <div class="grid-card">
        <h3>Painel web de alertas</h3>
        <p class="muted">
          Dashboard seguro para acompanhar alertas, buscar ocorrências passadas, gerar relatórios
          e apoiar a tomada de decisão pelas equipes de segurança.
        </p>
      </div>
    </div>
  </section>

  <!-- TECNOLOGIA -->
  <section id="tecnologia">
    <h2 class="section-title">Tecnologia e arquitetura</h2>
    <p class="section-subtitle">
      A solução foi desenhada para ser modular, escalável e alinhada à LGPD, utilizando uma
      arquitetura moderna baseada em IA e serviços web.
    </p>

    <div class="grid-3">
      <div class="grid-card">
        <h3>Camadas principais</h3>
        <ul class="checklist">
          <li>Câmeras IP com protocolo RTSP/ONVIF</li>
          <li>Serviço de visão computacional em Python</li>
          <li>Banco de dados relacional (PostgreSQL)</li>
          <li>API segura para o painel web</li>
        </ul>
      </div>

      <div class="grid-card">
        <h3>IA aplicada à segurança</h3>
        <ul class="checklist">
          <li>Detecção e reconhecimento de faces</li>
          <li>Leitura de placas via OCR (LPR/ANPR)</li>
          <li>Geração automática de eventos e alertas</li>
          <li>Ajuste de limiares para reduzir falsos positivos</li>
        </ul>
      </div>

      <div class="grid-card">
        <h3>Segurança da informação</h3>
        <ul class="checklist">
          <li>Acesso autenticado ao painel</li>
          <li>Registro de logs e auditoria</li>
          <li>Boas práticas alinhadas à LGPD</li>
          <li>Possibilidade de operação 24/7</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- FUNCIONALIDADES -->
  <section id="funcionalidades">
    <h2 class="section-title">Principais funcionalidades</h2>
    <p class="section-subtitle">
      Tudo o que é essencial para uma central de monitoramento eficiente, sem excesso de
      complexidade para o operador.
    </p>

    <div class="grid-3">
      <div class="grid-card">
        <h3>Alertas em tempo real</h3>
        <p class="muted">
          Notificações visuais no painel e possibilidade de integrações com outros canais
          (e-mail, mensageria, webhooks) conforme a necessidade do cliente.
        </p>
      </div>

      <div class="grid-card">
        <h3>Histórico e relatórios</h3>
        <p class="muted">
          Busca por data, câmera, placa ou pessoa; geração de relatórios para análise de
          ocorrências e apoio à tomada de decisão estratégica.
        </p>
      </div>

      <div class="grid-card">
        <h3>Perfis de acesso</h3>
        <p class="muted">
          Diferentes níveis de permissão para administradores, operadores e perfis de consulta,
          garantindo maior segurança e rastreabilidade.
        </p>
      </div>
    </div>
  </section>

  <!-- CONTATO -->
  <section id="contato">
    <h2 class="section-title">Apresente este projeto na sua cidade</h2>
    <p class="section-subtitle">
      Preencha os dados abaixo para que a equipe da SegFoz possa adaptar a proposta
      para a sua realidade (prefeitura, guarda municipal, condomínio ou empresa).
    </p>

    <div class="contact-box">
      <div>
        <div class="stack">
          <p class="muted">
            <strong>SegFoz – Segurança Inteligente</strong><br>
            Foz do Iguaçu • Paraná • Brasil
          </p>
          <p class="muted">
            <strong>E-mail:</strong> contato@segfoz.com.br<br>
            <strong>WhatsApp:</strong> (45) 9 9999-9999
          </p>
          <p class="muted">
            Ajuste os dados de contato direto no código desta página para refletir seus
            telefones, e-mails e redes sociais reais.
          </p>
        </div>
      </div>

      <form>
        <div>
          <label for="nome">Nome completo</label>
          <input id="nome" type="text" placeholder="Seu nome ou da instituição">

          <label for="email">E-mail</label>
          <input id="email" type="email" placeholder="seuemail@exemplo.com">

          <label for="mensagem">Mensagem</label>
          <textarea id="mensagem" placeholder="Conte um pouco sobre a sua necessidade de monitoramento e o tipo de local (prefeitura, condomínio, empresa, etc.)"></textarea>

          <button type="submit" class="btn-primary">Simular envio (formulário ilustrativo)</button>
        </div>
      </form>
    </div>
  </section>
</main>

<footer>
  <span>© SegFoz – Segurança Inteligente. Projeto demonstrativo de Muralha Inteligente (Facial & Placas).</span>
  <span>Desenvolvido como conceito de projeto baseado em IA e videomonitoramento.</span>
</footer>

</body>
</html>
