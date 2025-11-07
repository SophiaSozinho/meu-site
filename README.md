<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Viagem dos Sonhos: Itália 🇮🇹</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Viagem dos Sonhos: Itália 🇮🇹</h1>
    <p>Explore a arte, a gastronomia e a beleza italiana</p>
  </header>

  <section class="intro">
    <h2>Bem-vindo à Itália!</h2>
    <p>A Itália é um país encantador, conhecido por sua rica história, paisagens incríveis e comida inesquecível. De Roma a Veneza, cada cidade conta uma nova história.</p>
  </section>

  <section class="destinos">
    <h2>Principais destinos</h2>
    <div class="cards">
      <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/e/e3/Colosseum_in_Rome%2C_Italy_-_April_2007.jpg" alt="Coliseu em Roma">
        <h3>Roma</h3>
        <p>A capital italiana, repleta de monumentos históricos como o Coliseu e o Vaticano.</p>
      </div>

      <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/5/5a/Venice_-_Grand_Canal.jpg" alt="Canais de Veneza">
        <h3>Veneza</h3>
        <p>Conhecida por seus canais românticos e arquitetura encantadora.</p>
      </div>

      <div class="card">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/4a/Florence_-_View_from_Piazzale_Michelangelo_02.jpg" alt="Florença">
        <h3>Florença</h3>
        <p>O berço do Renascimento, com arte, cultura e história em cada rua.</p>
      </div>
    </div>
  </section>

  <footer>
    <p>🇮🇹 Feito por Sophia — 2025</p>
  </footer>
</body>
</html>






 Cores da bandeira: verde (#009246), branco (#ffffff), vermelho (#ce2b37) */

body {
  margin: 0;
  font-family: 'Poppins', sans-serif;
  background-color: #ffffff;
  color: #333;
}

header {
  text-align: center;
  background: linear-gradient(90deg, #009246 33%, #ffffff 33%, #ffffff 66%, #ce2b37 66%);
  color: #000;
  padding: 2rem 1rem;
}

header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.3rem;
}

header p {
  font-size: 1.1rem;
  font-style: italic;
}

section {
  max-width: 1000px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.intro h2, .destinos h2 {
  text-align: center;
  color: #009246;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1.5rem;
  margin-top: 1.5rem;
}

.card {
  background: #fff;
  border: 2px solid #ce2b37;
  border-radius: 12px;
  width: 300px;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: scale(1.05);
}

.card img {
  width: 100%;
  height: 180px;
  border-top-left-radius: 12px;
  border-top-right-radius: 12px;
  object-fit: cover;
}

.card h3 {
  margin: 0.8rem 0 0.3rem;
  color: #ce2b37;
}

footer {
  text-align: center;
  background-color: #009246;
  color: white;
  padding: 1rem;
  font-weight: bold;
  border-top: 5px solid #ce2b37;
}
