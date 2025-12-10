<!doctype html>
<html lang="pt-BR">

<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>UNESPAR — Verificação de Diploma</title>

  <style>
    :root {
      --azul: #003366;
      --azul-claro: #0056a6;
      --bg: #f4f6fa;
      --branco: #fff;
      --card: #fff;
      --muted: #e5e5e5;
      --accent: #003f73;
      --text: #222;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
    }

    /* CABEÇALHO */
    header {
      background: var(--azul);
      padding: 12px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      color: var(--branco);
    }

    header .logo {
      font-size: 20px;
      font-weight: bold;
    }

    nav a {
      color: var(--branco);
      text-decoration: none;
      margin-left: 20px;
      font-weight: bold;
    }

    nav a:hover {
      text-decoration: underline;
    }

    /* HERO */
    .hero {
      background: var(--azul-claro);
      color: var(--branco);
      padding: 60px 24px;
      text-align: center;
    }

    .hero h1 {
      font-size: 32px;
      margin: 0 0 12px;
    }

    .btn {
      background: var(--branco);
      color: var(--azul);
      padding: 12px 20px;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
      border: none;
      margin-top: 22px;
      font-size: 17px;
    }

    .btn:hover {
      background: #f1f1f1;
    }

    /* ÁREA DO VERIFICADOR */
    #verificador {
      display: none;
      max-width: 500px;
      background: var(--card);
      margin: 40px auto;
      padding: 24px;
      border-radius: 12px;
      box-shadow: 0 5px 16px rgba(0, 0, 0, .2);
    }

    #verificador h2 {
      text-align: center;
      margin: 0 0 12px;
      color: var(--accent);
    }

    input,
    button.verificar-btn {
      width: 100%;
      padding: 12px;
      margin-top: 10px;
      border-radius: 8px;
      border: 1px solid var(--muted);
      font-size: 15px;
      box-sizing: border-box;
    }

    button.verificar-btn {
      background: var(--accent);
      color: white;
      font-weight: bold;
      cursor: pointer;
    }

    .result {
      margin-top: 14px;
      background: var(--muted);
      padding: 14px;
      border-radius: 8px;
      min-height: 60px;
    }

    .loading {
      text-align: center;
      font-weight: bold;
      color: var(--accent);
      animation: blink 1s infinite;
    }

    @keyframes blink {
      0% { opacity: 1; }
      50% { opacity: .5; }
      100% { opacity: 1; }
    }

    /* RODAPÉ */
    footer {
      background: var(--azul);
      color: var(--branco);
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
  </style>
</head>

<body>

  <!-- CABEÇALHO -->
  <header>
    <div class="logo">UNESPAR</div>
    <nav>
      <a href="#">Início</a>
      <a href="#">Cursos</a>
      <a href="#">Institucional</a>
      <a href="#">Contato</a>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero">
    <h1>Universidade Estadual do Paraná</h1>
    <p>Consulta oficial de diplomas e registros acadêmicos.</p>
    <button class="btn" onclick="mostrarVerificador()">Verificar Diploma</button>
  </section>

  <!-- BLOCO DO VERIFICADOR -->
  <div id="verificador">
    <h2>Verificação de Diploma</h2>
    <p style="text-align:center;">Digite o número do registro:</p>

    <input id="codigo" placeholder="Ex: 466447-6" />
    <button class="verificar-btn" onclick="verificar()">Consultar</button>

    <div id="resultado" class="result"></div>
  </div>

  <!-- RODAPÉ -->
  <footer>
    © 2025 UNESPAR — Universidade Estadual do Paraná<br />
    Todos os direitos reservados.
  </footer>

  <script>
    function mostrarVerificador() {
      document.getElementById("verificador").style.display = "block";
      window.scrollTo({ top: document.getElementById("verificador").offsetTop, behavior: "smooth" });
    }

    function normalizar(s) {
      return String(s)
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "")
        .toUpperCase()
        .replace(/\s+/g, "")
        .trim();
    }

    //📌 REGISTROS ATUALIZADOS
    const registros = {
      "466447-6": {
        nome: "Vanessa Forasteiro G. dos Santos",
        curso: "Bacharel em Serviço Social",
        conclusao: "04/02/2025",
        status: "Ativo",
        polo: "Centro Universitário Estácio do Rio de Janeiro"
      },
      "57555-86": {
        nome: "Alice Müller Klagenberger",
        curso: "Mestrado em Educação",
        conclusao: "19/08/2022",
        status: "Ativo",
        polo: "Centro Universitário Estácio do Rio Grande do Sul"
      },
      "476546-86": {
        nome: "Felipe Cardoso",
        curso: "Bacharel em Psicologia",
        conclusao: "13/08/2022",
        status: "Ativo",
        polo: "Centro Universitário Estácio de Santa Catarina"
      },
      "EST123": {
        nome: "Maria Dulce Guimarães Marques",
        curso: "Tecnólogo em Terapias Integrativas e Complementares",
        conclusao: "10/08/2025",
        status: "Ativo",
        polo: "Estácio — Polo Campinas"
      },
      "47555-86": {
        nome: "Nilza Rosa de Souza do Rozario",
        curso: "Pós-Graduação em Educação Especial",
        conclusao: "14/06/2025",
        status: "Ativo",
        polo: "Centro Universitário Estácio do Espírito Santo"
      },

      /* 📌 NOVO REGISTRO ADICIONADO */
      "476666-77": {
        nome: "Julio Cezar de Oliveira",
        curso: "Mestrado em Educação Matemática",
        conclusao: "10/06/2019",
        status: "Ativo",
        polo: "Universidade Estadual do Paraná — UNESPAR"
      }
    };

    function verificar() {
      const valor = document.getElementById("codigo").value.trim();
      const saida = document.getElementById("resultado");

      if (!valor) {
        saida.innerHTML = "<strong>Digite um código.</strong>";
        return;
      }

      saida.innerHTML = '<div class="loading">Carregando...</div>';

      setTimeout(() => {
        const chave = Object.keys(registros)
          .find(k => normalizar(k) === normalizar(valor));

        if (!chave) {
          saida.innerHTML = "<strong>Código não encontrado.</strong>";
          return;
        }

        const r = registros[chave];

        saida.innerHTML = `
          <strong>Aluno:</strong> ${r.nome}<br/>
          <strong>Curso:</strong> ${r.curso}<br/>
          <strong>Conclusão:</strong> ${r.conclusao}<br/>
          <strong>Status:</strong> ${r.status}<br/>
          <strong>Polo:</strong> ${r.polo}
        `;
      }, 1000);
    }
  </script>

</body>
</html>
