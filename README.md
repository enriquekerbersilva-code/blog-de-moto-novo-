<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Motor Blog</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <div class="logo">🏍 Motor Blog</div>

    <nav>
        <a href="#">Início</a>
        <a href="#">Esportivas</a>
        <a href="#">Custom</a>
        <a href="#">Off-Road</a>
        <a href="#">Contato</a>
    </nav>

    <button id="darkMode">🌙</button>
</header>

<section class="hero">
    <h1>O Universo das Motos</h1>
    <p>Notícias, lançamentos, dicas e aventuras sobre duas rodas.</p>
</section>

<main class="container">

    <article class="card">
        <img src="https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=800" alt="">
        <div class="content">
            <h2>As melhores motos esportivas de 2026</h2>
            <p>
                Conheça os modelos que estão dominando as pistas e conquistando
                os apaixonados por velocidade.
            </p>

            <button>Leia mais</button>
        </div>
    </article>

    <article class="card">
        <img src="https://images.unsplash.com/photo-1517846693594-1567da72af75?w=800" alt="">
        <div class="content">
            <h2>Dicas para viajar de moto</h2>
            <p>
                Veja como preparar sua motocicleta e viajar com segurança
                por longas distâncias.
            </p>

            <button>Leia mais</button>
        </div>
    </article>

    <article class="card">
        <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=800" alt="">
        <div class="content">
            <h2>Equipamentos indispensáveis</h2>
            <p>
                Capacete, jaqueta, botas e muito mais para pilotar com segurança.
            </p>

            <button>Leia mais</button>
        </div>
    </article>

</main>

<footer>
    <p>© 2026 Motor Blog | Todos os direitos reservados.</p>
</footer>

<script src="script.js"></script>

</body>
</html>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f4f4f4;
    color:#333;
    transition:.4s;
}

header{
    background:#111;
    color:white;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 10%;
}

.logo{
    font-size:28px;
    font-weight:bold;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 12px;
    transition:.3s;
}

nav a:hover{
    color:#ff3c00;
}

#darkMode{
    padding:10px 15px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    font-size:18px;
}

.hero{
    height:400px;
    background:linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
    url("https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=1600") center/cover;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    color:white;
    text-align:center;
}

.hero h1{
    font-size:55px;
}

.hero p{
    margin-top:15px;
    font-size:22px;
}

.container{
    width:90%;
    max-width:1200px;
    margin:50px auto;

    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
    gap:30px;
}

.card{
    background:white;
    border-radius:12px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,.2);
    transition:.4s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.content{
    padding:20px;
}

.content h2{
    margin-bottom:15px;
}

.content p{
    margin-bottom:20px;
    line-height:1.6;
}

.content button{
    background:#ff3c00;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
}

.content button:hover{
    background:#d42f00;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:30px;
    margin-top:50px;
}

.dark{
    background:#181818;
    color:white;
}

.dark .card{
    background:#262626;
}

.dark footer{
    background:black;
}

.dark header{
    background:black;
}
const botao = document.getElementById("darkMode");

botao.addEventListener("click", () => {

    document.body.classList.toggle("dark");

    if(document.body.classList.contains("dark")){
        botao.textContent="☀️";
    }else{
        botao.textContent="🌙";
    }

});

const botoes = document.querySelectorAll(".content button");

botoes.forEach(botao=>{

    botao.addEventListener("click",()=>{

        alert("Em breve o artigo completo estará disponível!");

    });

});
