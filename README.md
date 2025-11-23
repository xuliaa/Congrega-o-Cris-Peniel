<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>Congregação Cristã Peniel</title>

    <!-- Google Font (substitua se quiser) -->
    <link
      href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700&display=swap"
      rel="stylesheet"
    />

    <style>
      /* ====== Variables ====== */
      :root {
        --bg: #f6f7fb;
        --card: #ffffff;
        --primary: #2b6cb0; /* azul */
        --accent: #f6b042; /* dourado */
        --muted: #6b7280;
        --radius: 12px;
        --max-width: 1100px;
        --gutter: 1.25rem;
        --glass: rgba(255, 255, 255, 0.6);
      }

      /* ====== Reset-ish ====== */
      * {
        box-sizing: border-box;
      }
      html,
      body {
        height: 100%;
      }
      body {
        margin: 0;
        font-family: "Montserrat", system-ui, -apple-system, "Segoe UI", Roboto,
          "Helvetica Neue", Arial;
        background: linear-gradient(180deg, var(--bg), #ffffff);
        color: #111827;
        -webkit-font-smoothing: antialiased;
        -moz-osx-font-smoothing: grayscale;
        line-height: 1.45;
        padding: 2rem 1rem;
        display: flex;
        justify-content: center;
      }

      .container {
        width: 100%;
        max-width: var(--max-width);
      }

      /* ====== Header ====== */
      header.site-header {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
        padding: 1rem;
        border-radius: var(--radius);
        background: linear-gradient(
          90deg,
          rgba(255, 255, 255, 0.7),
          rgba(255, 255, 255, 0.5)
        );
        box-shadow: 0 6px 18px rgba(16, 24, 40, 0.06);
        position: sticky;
        top: 1rem;
        z-index: 50;
        backdrop-filter: blur(6px);
      }

      .brand {
        display: flex;
        gap: 0.9rem;
        align-items: center;
        text-decoration: none;
        color: inherit;
      }

      .brand .logo {
        width: 56px;
        height: 56px;
        border-radius: 10px;
        background: linear-gradient(135deg, var(--primary), #4c9bd6);
        display: flex;
        align-items: center;
        justify-content: center;
        color: white;
        font-weight: 700;
        font-size: 1.1rem;
        box-shadow: 0 6px 14px rgba(43, 108, 176, 0.18);
      }

      .brand h1 {
        margin: 0;
        font-size: 1.05rem;
        letter-spacing: -0.02em;
      }
      .brand p {
        margin: 0;
        font-size: 0.82rem;
        color: var(--muted);
      }

      nav.main-nav {
        display: flex;
        gap: 0.5rem;
        align-items: center;
      }

      nav.main-nav a {
        text-decoration: none;
        color: var(--muted);
        padding: 0.45rem 0.7rem;
        border-radius: 8px;
        font-weight: 600;
        font-size: 0.92rem;
      }

      nav.main-nav a.cta {
        background: var(--primary);
        color: white;
        box-shadow: 0 6px 18px rgba(43, 108, 176, 0.12);
      }

      /* mobile nav toggle */
      .menu-btn {
        display: none;
        background: transparent;
        border: 1px solid rgba(0, 0, 0, 0.06);
        padding: 0.5rem;
        border-radius: 8px;
      }

      /* ====== Hero ====== */
      .hero {
        margin-top: 1.25rem;
        display: grid;
        grid-template-columns: 1fr 420px;
        gap: 1.5rem;
        align-items: center;
      }

      .hero-card {
        background: linear-gradient(
          180deg,
          rgba(255, 255, 255, 0.9),
          rgba(255, 255, 255, 0.85)
        );
        padding: 2rem;
        border-radius: var(--radius);
        box-shadow: 0 14px 30px rgba(2, 6, 23, 0.06);
      }

      .eyebrow {
        font-weight: 700;
        font-size: 0.85rem;
        color: var(--accent);
        letter-spacing: 0.06em;
        text-transform: uppercase;
        display: inline-block;
        margin-bottom: 0.6rem;
      }

      .hero-card h2 {
        margin: 0 0 0.6rem 0;
        font-size: 1.6rem;
      }
      .hero-card p {
        margin: 0 0 1.15rem 0;
        color: var(--muted);
      }

      .actions {
        display: flex;
        gap: 0.6rem;
      }
      .btn {
        display: inline-block;
        text-decoration: none;
        padding: 0.7rem 1rem;
        border-radius: 10px;
        font-weight: 700;
        font-size: 0.95rem;
      }
      .btn.primary {
        background: var(--primary);
        color: white;
      }
      .btn.ghost {
        background: transparent;
        border: 1px solid rgba(16, 24, 40, 0.06);
        color: var(--muted);
      }

      /* right column: image/quote */
      .hero-media {
        border-radius: var(--radius);
        overflow: hidden;
        background: linear-gradient(180deg, #eef6ff, #ffffff);
        padding: 0;
        box-shadow: 0 10px 30px rgba(10, 20, 40, 0.04);
        min-height: 260px;
        display: flex;
        flex-direction: column;
        justify-content: flex-end;
        position: relative;
      }

      .hero-media img {
        width: 100%;
        height: 260px;
        object-fit: cover;
        display: block;
      }

      .quote {
        padding: 1rem 1.2rem;
        background: linear-gradient(
          180deg,
          rgba(255, 255, 255, 0.9),
          rgba(255, 255, 255, 0.8)
        );
      }
      .quote p {
        margin: 0;
        font-weight: 600;
      }

      /* ====== Sections grid ====== */
      .grid {
        margin-top: 1.2rem;
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 1rem;
      }

      .card {
        background: var(--card);
        border-radius: 12px;
        padding: 1rem;
        box-shadow: 0 8px 20px rgba(7, 12, 20, 0.04);
      }
      .card h3 {
        margin: 0 0 0.6rem 0;
      }
      .card p {
        margin: 0;
        color: var(--muted);
        font-size: 0.95rem;
      }

      .ministry-list {
        list-style: none;
        padding: 0;
        margin: 0;
        display: flex;
        flex-direction: column;
        gap: 0.6rem;
      }
      .ministry-list li {
        display: flex;
        gap: 0.7rem;
        align-items: center;
      }
      .dot {
        width: 10px;
        height: 10px;
        border-radius: 50%;
        background: var(--accent);
      }

      /* ====== Events / Upcoming ====== */
      .events {
        display: flex;
        flex-direction: column;
        gap: 0.7rem;
      }
      .event {
        display: flex;
        gap: 0.75rem;
        align-items: center;
        padding: 0.6rem;
        border-radius: 10px;
        border: 1px solid rgba(16, 24, 40, 0.03);
      }
      .event .date {
        min-width: 72px;
        text-align: center;
        font-weight: 700;
        color: var(--primary);
      }

      /* ====== Contact ====== */
      .contact {
        display: grid;
        grid-template-columns: 1fr 360px;
        gap: 1rem;
        margin-top: 1rem;
      }
      form.contact-form {
        display: flex;
        flex-direction: column;
        gap: 0.6rem;
      }
      input,
      textarea {
        padding: 0.7rem;
        border-radius: 8px;
        border: 1px solid rgba(16, 24, 40, 0.06);
        font-size: 0.95rem;
        outline: none;
      }
      textarea {
        min-height: 120px;
        resize: vertical;
      }

      /* ====== Footer ====== */
      footer {
        margin-top: 1.25rem;
        padding: 1rem;
        border-radius: 8px;
        background: linear-gradient(180deg, #fefefe, #fbfbfb);
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 1rem;
        font-size: 0.92rem;
        color: var(--muted);
      }

      /* ====== Responsive ====== */
      @media (max-width: 980px) {
        .hero {
          grid-template-columns: 1fr;
        }
        .contact {
          grid-template-columns: 1fr;
        }
        .grid {
          grid-template-columns: repeat(2, 1fr);
        }
        nav.main-nav {
          display: none;
        }
        .menu-btn {
          display: inline-flex;
        }
      }

      @media (max-width: 640px) {
        body {
          padding: 1rem;
        }
        .grid {
          grid-template-columns: 1fr;
        }
        .brand h1 {
          font-size: 0.95rem;
        }
        .hero-card h2 {
          font-size: 1.35rem;
        }
        .hero-media img {
          height: 200px;
        }
      }

      /* small utilities */
      .muted {
        color: var(--muted);
        font-size: 0.9rem;
      }
      .small {
        font-size: 0.85rem;
      }
    </style>
  </head>
  <body>
    <div class="container" role="main">
      <header class="site-header" aria-label="Cabeçalho do site">
        <a class="brand" href="#">
          <div class="logo" aria-hidden="true">CP</div>
          <div>
            <h1>Congregação Cristã Peniel</h1>
            <p class="small">Igreja — fé, comunhão e serviço</p>
          </div>
        </a>

        <nav class="main-nav" aria-label="Navegação principal">
          <a href="#sobre">Sobre</a>
          <a href="#ministerios">Ministérios</a>
          <a href="#eventos">Eventos</a>
          <a href="#contato" class="cta">Contato</a>
        </nav>

        <button
          class="menu-btn"
          aria-expanded="false"
          aria-controls="mobile-menu"
          id="menuBtn"
          title="Abrir menu"
        >
          ☰
        </button>
      </header>

      <section class="hero" aria-label="Apresentação">
        <div class="hero-card" aria-labelledby="hero-title">
          <div class="eyebrow">Bem-vindo</div>
          <h2 id="hero-title">Congregação Cristã Peniel</h2>
          <p>
            Uma comunidade de fé dedicada ao culto, ao serviço ao próximo e ao
            crescimento espiritual. Venha participar dos cultos, encontros de
            jovens e programas sociais.
          </p>

          <div class="actions" role="group" aria-label="Ações principais">
            <a class="btn primary" href="#eventos">Próximo culto</a>
            <a class="btn ghost" href="#contato">Fale conosco</a>
          </div>
        </div>

        <aside class="hero-media" aria-hidden="false">
          <!-- Substitua o src pela imagem da igreja -->
          <img
            src="https://via.placeholder.com/800x420?text=Imagem+da+Igreja"
            alt="Fachada da Congregação Cristã Peniel"
          />
          <div class="quote">
            <p>"Buscai ao Senhor enquanto se pode achar" — Isaías 55:6</p>
          </div>
        </aside>
      </section>

      <section
        class="grid"
        id="sobre"
        aria-labelledby="sobre-title"
        style="margin-top: 1.25rem"
      >
        <div class="card">
          <h3 id="sobre-title">Nossa missão</h3>
          <p>
            Compartilhar o evangelho, promover adoração verdadeira e cuidar da
            comunidade local por meio de ações práticas e espirituais.
          </p>
        </div>

        <div class="card" id="ministerios">
          <h3>Ministérios</h3>
          <ul class="ministry-list" aria-label="Lista de ministérios">
            <li>
              <span class="dot" aria-hidden="true"></span> Escola Bíblica
              Dominical
            </li>
            <li>
              <span class="dot" aria-hidden="true"></span> Louvor e Adoração
            </li>
            <li>
              <span class="dot" aria-hidden="true"></span> Ação social e
              visitação
            </li>
            <li>
              <span class="dot" aria-hidden="true"></span> Ministério de
              Juventude
            </li>
          </ul>
        </div>

        <div class="card">
          <h3>Horários</h3>
          <p class="small">
            <strong>Domingo:</strong> Culto 9h30 | Culto à noite 19h00<br />
            <strong>Quarta:</strong> Estudo bíblico 19h30
          </p>
        </div>
      </section>

      <section
        style="margin-top: 1rem"
        id="eventos"
        aria-labelledby="eventos-title"
      >
        <h2 id="eventos-title" style="margin: 0 0 0.6rem 0">
          Próximos eventos
        </h2>
        <div class="events">
          <div class="event card">
            <div class="date">
              30 Nov<br /><span class="small muted">Dom</span>
            </div>
            <div>
              <strong>Culto da Família</strong>
              <div class="muted small">9h30 — Pra todo o grupo familiar</div>
            </div>
          </div>

          <div class="event card">
            <div class="date">
              03 Dez<br /><span class="small muted">Qua</span>
            </div>
            <div>
              <strong>Estudo Bíblico</strong>
              <div class="muted small">19h30 — Tema: Vida em Cristo</div>
            </div>
          </div>
        </div>
      </section>

      <section class="contact" id="contato" aria-labelledby="contato-title">
        <div class="card" style="min-height: 200px">
          <h3 id="contato-title">Fale com a igreja</h3>
          <p class="muted small">
            Preencha o formulário e logo alguém do ministério entrará em
            contato.
          </p>

          <form
            class="contact-form"
            onsubmit="event.preventDefault(); alert('Formulário de contato (exemplo). Substitua por integração real.');"
            aria-label="Formulário de contato"
          >
            <input type="text" name="nome" placeholder="Seu nome" required />
            <input
              type="email"
              name="email"
              placeholder="Seu e-mail"
              required
            />
            <input type="text" name="assunto" placeholder="Assunto" />
            <textarea
              name="mensagem"
              placeholder="Mensagem"
              required
            ></textarea>
            <div style="display: flex; gap: 0.6rem">
              <button class="btn primary" type="submit">Enviar</button>
              <button class="btn ghost" type="reset">Limpar</button>
            </div>
          </form>
        </div>

        <aside class="card" aria-label="Informações de contato">
          <h3>Contato rápido</h3>
          <p class="muted small">
            <strong>Endereço:</strong><br />Rua Exemplo, 123 — Bairro — Cidade /
            Estado
          </p>
          <p class="muted small">
            <strong>Telefone:</strong><br />(00) 9 0000-0000
          </p>
          <p class="muted small">
            <strong>E-mail:</strong><br />contato@peniel.exemplo
          </p>

          <div style="margin-top: 0.8rem">
            <a class="btn ghost" href="#" style="display: inline-block"
              >Como chegar</a
            >
          </div>
        </aside>
      </section>

      <footer aria-label="Rodapé">
        <div>© <span id="year"></span> Congregação Cristã Peniel</div>
        <div class="muted small">
          Feito com propósito — personalize este template
        </div>
      </footer>
    </div>

    <script>
      // Inserir ano automaticamente
      document.getElementById("year").textContent = new Date().getFullYear();

      // Menu móvel simples
      (function () {
        const btn = document.getElementById("menuBtn");
        let open = false;
        btn.addEventListener("click", () => {
          open = !open;
          btn.setAttribute("aria-expanded", String(open));
          // criação simples de menu móvel
          let menu = document.getElementById("mobile-menu");
          if (open) {
            if (!menu) {
              menu = document.createElement("nav");
              menu.id = "mobile-menu";
              menu.className = "card";
              menu.style.position = "absolute";
              menu.style.right = "1rem";
              menu.style.top = "86px";
              menu.style.width = "220px";
              menu.innerHTML =
                '<a href="#sobre">Sobre</a><br><a href="#ministerios">Ministérios</a><br><a href="#eventos">Eventos</a><br><a href="#contato">Contato</a>';
              document.body.appendChild(menu);
            } else {
              menu.style.display = "block";
            }
          } else {
            if (menu) menu.style.display = "none";
          }
        });

        // fechar ao clicar fora
        document.addEventListener("click", function (e) {
          const menu = document.getElementById("mobile-menu");
          if (!menu) return;
          const withinMenu = menu.contains(e.target);
          const withinBtn = btn.contains(e.target);
          if (!withinMenu && !withinBtn) {
            menu.style.display = "none";
            btn.setAttribute("aria-expanded", "false");
          }
        });
      })();
    </script>
  </body>
</html>
