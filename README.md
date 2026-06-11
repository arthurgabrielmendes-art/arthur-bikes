<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arthur Bikes - Venda de Bicicletas</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f4f4f4;
}

header{
    background:#1e3a8a;
    color:white;
    padding:20px;
    text-align:center;
}

nav{
    background:#2563eb;
    padding:10px;
    text-align:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:bold;
}

.hero{
    background:url('https://images.unsplash.com/photo-1541625602330-2277a4c46182?q=80&w=1200') center/cover;
    height:350px;
    display:flex;
    justify-content:center;
    align-items:center;
    color:white;
    text-shadow:2px 2px 5px black;
    font-size:2rem;
    font-weight:bold;
}

.produtos{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
    padding:40px;
}

.card{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 3px 10px rgba(0,0,0,0.2);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-5px);
}

.card img{
    width:100%;
    height:200px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

.preco{
    color:#16a34a;
    font-size:1.4rem;
    font-weight:bold;
    margin:10px 0;
}

button{
    background:#2563eb;
    color:white;
    border:none;
    padding:10px;
    width:100%;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#1d4ed8;
}

.carrinho{
    position:fixed;
    top:20px;
    right:20px;
    background:white;
    padding:15px;
    border-radius:10px;
    box-shadow:0 3px 10px rgba(0,0,0,0.2);
}

footer{
    background:#1e3a8a;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}
</style>
</head>

<body>

<header>
    <h1>🚴 Arthur Bikes</h1>
    <p>As melhores bicicletas para você</p>
</header>

<nav>
    <a href="#">Início</a>
    <a href="#">Bicicletas</a>
    <a href="#">Acessórios</a>
    <a href="#">Contato</a>
</nav>

<section class="hero">
    Pedale rumo à aventura!
</section>

<div class="carrinho">
    🛒 Carrinho: <span id="itens">0</span>
</div>

<section class="produtos">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1511994298241-608e28f14fde?q=80&w=800" alt="Bike MTB">
        <div class="card-content">
            <h3>Mountain Bike XTR</h3>
            <p>Bicicleta ideal para trilhas.</p>
            <div class="preco">R$ 3.499</div>
            <button onclick="adicionarCarrinho()">Adicionar ao Carrinho</button>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1485965120184-e220f721d03e?q=80&w=800" alt="Bike Speed">
        <div class="card-content">
            <h3>Bike Speed Pro</h3>
            <p>Alta performance para estrada.</p>
            <div class="preco">R$ 5.999</div>
            <button onclick="adicionarCarrinho()">Adicionar ao Carrinho</button>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1507035895480-2b3156c31fc8?q=80&w=800" alt="Bike Urbana">
        <div class="card-content">
            <h3>Bike Urbana City</h3>
            <p>Conforto para o dia a dia.</p>
            <div class="preco">R$ 2.299</div>
            <button onclick="adicionarCarrinho()">Adicionar ao Carrinho</button>
        </div>
    </div>

</section>

<footer>
    <p>© 2026 Arthur Bikes - Todos os direitos reservados.</p>
</footer>

<script>
let contador = 0;

function adicionarCarrinho() {
    contador++;
    document.getElementById("itens").textContent = contador;
}
</script>

</body>
</html>
