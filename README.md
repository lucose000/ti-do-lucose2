# ti-do-lucose2
so sucesso 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>T.I do Lucose</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: Arial, sans-serif; }
    body { line-height: 1.6; background: #f4f4f4; transition: .3s; }
    body.dark { background:#121212; color:#eee }
    body.dark header{background:#000}
    body.dark nav{background:#111}
    body.dark .card{background:#1e1e1e}
    header { background: #1e90ff; color: #fff; padding: 20px; text-align: center; }
    nav { background: #0f5fb3; padding: 10px; text-align: center; }
    nav a, nav button { color: #fff; margin: 5px; text-decoration: none; font-weight: bold; background:none; border:none; cursor:pointer }
    .container { max-width: 1000px; margin: 20px auto; padding: 20px; background: #fff; border-radius: 8px; }
    body.dark .container{background:#1a1a1a}
    section { margin-bottom: 30px; }
    h2 { margin-bottom: 10px; color: #1e90ff; }
    footer { background: #222; color: #fff; text-align: center; padding: 15px; margin-top: 30px; }
    button { padding: 10px 15px; background: #1e90ff; color: #fff; border: none; border-radius: 5px; cursor: pointer; }
    button:hover { background: #0f5fb3; }
  </style>
</head>
<body>
  <header>
    <h1>T.I do Lucose</h1>
    <p>Meu site criado para fazer de tudo</p>
  </header>

  <nav>
    <a href="#inicio">Início</a>
    <a href="#sobre">Sobre</a>
    <a href="#ti">T.I</a>
    <a href="#escolar">Conteúdos Escolares</a>
    <a href="#contato">Contato</a>
    <button onclick="toggleDarkMode()" style="margin-left:10px">🌙</button>
  </nav>

  <div class="container">
    <section id="inicio">
      <h2>Início</h2>
      <p>Este é um modelo básico de site. Você pode usar como base para trabalhos escolares, portfólio ou projetos pessoais.</p>
    </section>

    <section id="sobre">
      <h2>Sobre</h2>
      <p>Aqui você pode escrever sobre você, sua escola, seu projeto ou o objetivo do site.</p>
    </section>

    <section id="ti">
      <h2>Tecnologia da Informação (T.I)</h2>
      <p>Esta seção é dedicada à área de Tecnologia da Informação. Aqui você encontra conteúdos sobre:</p>
      <ul>
        <li>💻 Programação (HTML, CSS, JavaScript)</li>
        <li>🖥️ Hardware e manutenção de computadores</li>
        <li>🌐 Redes e Internet</li>
        <li>🔐 Segurança da Informação</li>
        <li>🚀 Projetos e ideias tecnológicas</li>
      </ul>
      <p>Este espaço pode crescer com tutoriais, dicas, projetos e novidades do mundo da T.I.</p>
    </section>

    <section id="escolar">
  <h2>Conteúdos Escolares</h2>
  <p>Materiais organizados por <strong>ano/série</strong>, com acesso fácil e visual moderno.</p>

  <div class="cards">
    <div class="card">
      <h3>📘 3º Ano – Ensino Médio</h3>
      <p>Atividades, trabalhos e simulados.</p>
      <a class="btn" href="arquivos/geografia_trabalho_bimestral.pdf" download>Geografia – Trabalho</a>
      <a class="btn" href="arquivos/trabalho_matematica.pdf" download>Matemática – Exercícios</a>
      <a class="btn" href="arquivos/simulado_saeb.pdf" download>Simulado SAEB</a>
    </div>

    <div class="card">
      <h3>📗 ENEM / Vestibulares</h3>
      <p>Questões e simulados preparatórios.</p>
      <a class="btn" href="arquivos/questoes_enem_matematica.pdf" download>Questões ENEM</a>
    </div>
  </div>

  <h3>➕ Adicionar novo material</h3>
  <p>(Área administrativa)</p>
  <button onclick="document.getElementById('login').style.display='block'">Adicionar material</button>
</section>

<section id="login" style="display:none;">
  <h2>🔒 Área Restrita</h2>
  <p>Acesso apenas para administradores.</p>
  <input type="text" placeholder="Usuário" />
  <input type="password" placeholder="Senha" />
  <button onclick="alert('Login ilustrativo')">Entrar</button>
</section>

<style>
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px;margin-top:20px}
.card{background:#f9f9f9;padding:20px;border-radius:12px;box-shadow:0 4px 10px rgba(0,0,0,.1)}
.card h3{margin-bottom:10px;color:#1e90ff}
.btn{display:block;margin:8px 0;padding:10px;background:#1e90ff;color:#fff;text-align:center;border-radius:6px;text-decoration:none}
.btn:hover{background:#0f5fb3}
@media(max-width:600px){header h1{font-size:22px}nav a{display:block;margin:5px 0}.container{padding:10px}}
</style>

    <section id="contato">
  <h2>📞 Contato</h2>
  <p>Tem alguma <strong>ideia, sugestão</strong> ou quer contribuir com materiais para o site?</p>
  <p>Entre em contato comigo, será um prazer conversar e melhorar a plataforma.</p>

  <div class="cards">
    <div class="card">
      <h3>📱 WhatsApp</h3>
      <p>Clique no botão abaixo para falar diretamente comigo.</p>
      <a class="btn" href="https://wa.me/5566992493547" target="_blank">Enviar mensagem</a>
    </div>

    <div class="card">
      <h3>📧 E-mail</h3>
      <p>Prefere enviar sua ideia ou sugestão por e-mail?</p>
      <a class="btn" href="mailto:felipelramosdasilva@gmail.com">Enviar e-mail</a>
    </div>

    <div class="card">
      <h3>💡 Ideias & Sugestões</h3>
      <p>Este site cresce com a ajuda dos usuários. Se você tem uma ideia, envie uma mensagem!</p>
    </div>
  </div>
</section>
  </div>

  <footer>
    <p>© 2025 - Meu Primeiro Site</p>
  </footer>

<!-- LOGIN REAL SIMPLES -->
<script>
const senhaCorreta = "lucose123";
function login(){
  const s = document.getElementById('senha').value;
  if(s === senhaCorreta){
    document.getElementById('areaRestrita').style.display='block';
    alert('Acesso liberado');
  } else {
    alert('Senha incorreta');
  }
}
</script>

<section id="areaRestrita" style="display:none" class="container">
  <h2>🔒 Área Restrita</h2>
  <p>Adicionar novo material (modo offline)</p>
  <input placeholder="Título do material" /><br><br>
  <input placeholder="Matéria" /><br><br>
  <input placeholder="Ano/Série" /><br><br>
  <button onclick="alert('Material registrado (simulação)')">Adicionar</button>
</section>

<footer>
  <p>© 2025 - T.I do Lucose | Plataforma educacional</p>
</footer>

<!-- BUSCA, FILTRO, PWA E CONTROLE DE ACESSO -->
<script>
// DARK MODE
function toggleDarkMode(){document.body.classList.toggle('dark');}

// LOGIN AVANÇADO
let logado=false;
function loginAvancado(){
  const s=document.getElementById('senha').value;
  if(s==='lucose123'){
    logado=true;
    alert('Admin conectado');
    registrarAcesso('Login Admin');
    document.getElementById('painelAdmin').style.display='block';
    mostrarHistorico();
  } else alert('Senha incorreta');
}
  else alert('Senha incorreta');
}

// BLOQUEIO DE DOWNLOAD
function verificarAcesso(){
  if(!logado){alert('Faça login para baixar'); return false;} return true;
}

// HISTÓRICO DE ACESSOS
function registrarAcesso(tipo){
  const agora=new Date();
  const registro={
    tipo:tipo,
    data:agora.toLocaleString(),
    dia:agora.toLocaleDateString(),
    mes:agora.getMonth()+1,
    ano:agora.getFullYear()
  };
  let hist=JSON.parse(localStorage.getItem('historico'))||[];
  hist.push(registro);
  localStorage.setItem('historico',JSON.stringify(hist));
}

function mostrarHistorico(){
  const lista=document.getElementById('listaHistorico');
  if(!lista) return;
  lista.innerHTML='';
  let hist=JSON.parse(localStorage.getItem('historico'))||[];
  hist.forEach(h=>{
    const li=document.createElement('li');
    li.textContent=`${h.tipo} - ${h.data}`;
    lista.appendChild(li);
  });
}

function limparHistorico(){
  if(confirm('Deseja apagar todo o histórico?')){
    localStorage.removeItem('historico');
    mostrarHistorico();
    alert('Histórico apagado');
  }
}

function gerarRelatorios(){
  gerarGraficoTipo();
  gerarGraficoDia();
  gerarGraficoMes();
}

function gerarGraficoTipo(){
  const hist=JSON.parse(localStorage.getItem('historico'))||[];
  let aluno=0, admin=0;
  hist.forEach(h=>{if(h.tipo.includes('Aluno')) aluno++; if(h.tipo.includes('Admin')) admin++;});
  const c=document.getElementById('graficoAcessos');
  const ctx=c.getContext('2d');
  ctx.clearRect(0,0,c.width,c.height);
  ctx.fillText('Acessos por Tipo',10,15);
  ctx.fillStyle='#1e90ff'; ctx.fillRect(80,180-aluno*8,50,aluno*8); ctx.fillText('Aluno',80,195);
  ctx.fillStyle='#ff6347'; ctx.fillRect(180,180-admin*8,50,admin*8); ctx.fillText('Admin',180,195);
}

function gerarGraficoDia(){
  const hist=JSON.parse(localStorage.getItem('historico'))||[];
  const porDia={};
  hist.forEach(h=>{porDia[h.dia]=(porDia[h.dia]||0)+1});
  const c=document.getElementById('graficoDias');
  const ctx=c.getContext('2d');
  ctx.clearRect(0,0,c.width,c.height);
  ctx.fillText('Acessos por Dia',10,15);
  let x=30;
  Object.keys(porDia).forEach(d=>{ctx.fillStyle='#4caf50';ctx.fillRect(x,180-porDia[d]*8,30,porDia[d]*8);ctx.fillText(d,x-5,195);x+=45});
}

function gerarGraficoMes(){
  const hist=JSON.parse(localStorage.getItem('historico'))||[];
  const porMes={};
  hist.forEach(h=>{const k=`${h.mes}/${h.ano}`; porMes[k]=(porMes[k]||0)+1});
  const c=document.getElementById('graficoMes');
  const ctx=c.getContext('2d');
  ctx.clearRect(0,0,c.width,c.height);
  ctx.fillText('Acessos por Mês',10,15);
  let x=30;
  Object.keys(porMes).forEach(m=>{ctx.fillStyle='#9c27b0';ctx.fillRect(x,180-porMes[m]*8,30,porMes[m]*8);ctx.fillText(m,x-5,195);x+=50});
}

function registrarDownload(nome){
  registrarAcesso('Download: '+nome);
}

function exportarPDF(){
  alert('Relatório em PDF será gerado automaticamente quando o site estiver online. Estrutura pronta.');
}

// BUSCA
function buscar(){
  const termo=document.getElementById('busca').value.toLowerCase();
  document.querySelectorAll('.card').forEach(c=>{c.style.display=c.innerText.toLowerCase().includes(termo)?'block':'none'});
}
</script>

<section class="container">
<h2>🔎 Buscar Conteúdos</h2>
<input id="busca" onkeyup="buscar()" placeholder="Buscar por matéria ou ano" style="width:100%;padding:10px" />
</section>

<footer>
<p>© 2025 - T.I do Lucose | Plataforma educacional inteligente</p>
</footer>
</body>

<!-- PWA MANIFEST -->
<link rel="manifest" href="manifest.json">
<script>
// SIMULAÇÃO DE USUÁRIOS
let usuario = null;
function loginUser(tipo){usuario=tipo;alert(tipo+' logado'); registrarAcesso('Login '+tipo); mostrarHistorico();}

// UPLOAD SIMULADO
function uploadArquivo(){alert('Upload registrado (modo offline)');}
</script>

<section class="container">
<h2>👤 Sistema de Usuários</h2>
<button onclick="loginUser('Aluno')">Entrar como Aluno</button>
<button onclick="loginUser('Admin')">Entrar como Admin</button>
</section>

<section class="container" id="painelAdmin" style="display:none">
<h2>📊 Painel Administrativo – Relatórios</h2>
<p>Relatórios completos de uso da plataforma.</p>

<h3>📜 Histórico de Acessos</h3>
<ul id="listaHistorico"></ul>

<button onclick="gerarGrafico()">📈 Gerar Gráfico Geral</button>
<button onclick="limparHistorico()">🧹 Limpar Histórico</button>
<button onclick="exportarPDF()">📄 Exportar Relatório (PDF)</button>

<canvas id="graficoAcessos" width="400" height="220"></canvas>
<canvas id="graficoDias" width="400" height="220"></canvas>
<canvas id="graficoMes" width="400" height="220"></canvas>
<br>
<button onclick="gerarRelatorios()">📊 Gerar Relatório Completo</button>
<canvas id="graficoDias" width="400" height="220"></canvas>
</section>

<section class="container">
<h2>⬆️ Enviar Material</h2>
<input type="file" />
<button onclick="uploadArquivo()">Enviar</button>
</section>

</html>
