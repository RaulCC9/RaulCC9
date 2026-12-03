<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Raul Santana | Ciências da Computação - CESAR School</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #cbd5e1;
      --accent: #38bdf8;
      --border: #334155;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.65;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 780px;
      margin: 0 auto;
    }

    header {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      margin-bottom: 1.5rem;
    }

    header h1 {
      font-size: 2rem;
      margin-bottom: 0.75rem;
      color: var(--text);
    }

    header p {
      color: var(--muted);
      margin-bottom: 0.75rem;
    }

    header p:last-child {
      margin-bottom: 0;
    }

    section {
      background-color: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.75rem 2rem;
      margin-bottom: 1.5rem;
    }

    h2 {
      font-size: 1.35rem;
      margin-bottom: 1rem;
      color: var(--accent);
    }

    ul {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    li {
      color: var(--muted);
    }

    strong {
      color: var(--text);
    }

    .projeto {
      border-left: 3px solid var(--accent);
      padding-left: 1rem;
    }

    .projeto-titulo {
      font-weight: 700;
      color: var(--text);
      font-size: 1.05rem;
      display: block;
      margin-bottom: 0.25rem;
    }

    a {
      color: var(--accent);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    @media (max-width: 600px) {
      header, section {
        padding: 1.25rem;
      }

      header h1 {
        font-size: 1.6rem;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Olá, eu sou Raul Santana! 👋</h1>
      <p>
        Graduando em <strong>Ciências da Computação</strong> na <strong>CESAR School</strong>, apaixonado por tecnologia, lógica e construção de soluções de software com foco em aprendizado prático e resolução de problemas reais.
      </p>
      <p>
        Aqui no GitHub registro minha evolução técnica, projetos da faculdade, estudos e experimentos em desenvolvimento e computação.
      </p>
    </header>

    <section aria-labelledby="sobre-mim">
      <h2 id="sobre-mim">💻 Sobre mim</h2>
      <ul>
        <li>🎓 Estudante de Ciências da Computação na <strong>CESAR School</strong></li>
        <li>🚀 Em busca de oportunidades de estágio e projetos colaborativos na área de tecnologia</li>
        <li>💡 Curioso por novas ferramentas, boas práticas de código e lógica de programação</li>
        <li>🌱 Atualmente aprofundando conhecimentos em: Python, JavaScript e HTML/CSS</li>
      </ul>
    </section>

    <section aria-labelledby="tecnologias">
      <h2 id="tecnologias">🛠️ Tecnologias &amp; Ferramentas</h2>
      <ul>
        <li><strong>Linguagens:</strong> Python, JavaScript</li>
        <li><strong>Web:</strong> HTML5, CSS3</li>
        <li><strong>Hardware / Prototipagem:</strong> Arduino</li>
        <li><strong>Ferramentas:</strong> Git, GitHub, VS Code</li>
      </ul>
    </section>

    <section aria-labelledby="projetos">
      <h2 id="projetos">📂 Projetos em destaque</h2>
      <ul>
        <li class="projeto">
          <span class="projeto-titulo">Cofre Seguro</span>
          <p>O Cofre Seguro é um projeto de armazenamento e verificação de senhas com o uso de um agente de IA.</p>
          <a href="#link-cofre-seguro">Repositório</a>
        </li>
        <li class="projeto">
          <span class="projeto-titulo">Praça em Prosa</span>
          <p>O Praça em Prosa é um projeto que tem como objetivo aumentar as conversas entre idosos nas praças com o conto de histórias que incentivam a conversa.</p>
          <a href="#link-praca-em-prosa">Repositório</a>
        </li>
      </ul>
    </section>

    <section aria-labelledby="contato">
      <h2 id="contato">📫 Vamos conversar?</h2>
      <ul>
        <li>
          💼 <strong>LinkedIn:</strong>
          <a href="https://www.linkedin.com/in/raul-santana-bezerra/" target="_blank" rel="noopener noreferrer">
            Raul Santana Bezerra
          </a>
        </li>
        <li>
          🌐 <strong>Portfólio:</strong>
          <a href="#link-do-portfolio">Link do seu portfólio</a>
        </li>
        <li>
          📧 <strong>E-mail:</strong>
          <a href="mailto:raulsbezerra@gmail.com">raulsbezerra@gmail.com</a>
        </li>
      </ul>
    </section>
  </div>
</body>
</html>
