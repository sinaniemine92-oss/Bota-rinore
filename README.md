<!DOCTYPE html>
<html lang="sq">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bota Rinore</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#0f172a;
color:white;
}

header{
background:#9333ea;
padding:25px;
text-align:center;
font-size:40px;
font-weight:bold;
}

.hero{
text-align:center;
padding:50px 20px;
}

.hero h1{
font-size:60px;
margin-bottom:20px;
}

.hero p{
font-size:22px;
color:#d1d5db;
}

.container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:30px;
padding:50px;
}

.card{
background:#1e293b;
border-radius:20px;
overflow:hidden;
transition:0.4s;
cursor:pointer;
}

.card:hover{
transform:scale(1.05);
box-shadow:0 0 25px #9333ea;
}

.card img{
width:100%;
height:230px;
object-fit:cover;
}

.card-content{
padding:20px;
}

.card-content h2{
font-size:30px;
margin-bottom:15px;
color:#c084fc;
}

.card-content p{
font-size:18px;
line-height:1.6;
}

.section{
display:none;
padding:60px 30px;
background:#111827;
min-height:100vh;
}

.section h1{
font-size:50px;
margin-bottom:25px;
color:#c084fc;
}

.section p{
font-size:22px;
line-height:1.8;
max-width:900px;
}

.back-btn{
margin-top:30px;
padding:15px 25px;
border:none;
background:#9333ea;
color:white;
font-size:18px;
border-radius:12px;
cursor:pointer;
}

.back-btn:hover{
background:#a855f7;
}

footer{
background:black;
text-align:center;
padding:20px;
}

</style>
</head>

<body>

<header>
Bota Rinore
</header>

<section class="hero">

<h1>Mirësevini</h1>

<p>
Faqe moderne për adoleshentët shqiptarë me tema interesante dhe inspiruese.
</p>

</section>

<div id="home" class="container">

<div class="card" onclick="showSection('moda')">

<img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b">

<div class="card-content">
<h2>Moda</h2>
<p>Kliko për të lexuar rreth modës moderne.</p>
</div>

</div>

<div class="card" onclick="showSection('muzika')">

<img src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f">

<div class="card-content">
<h2>Muzika</h2>
<p>Kliko për të zbuluar muzikën më të famshme.</p>
</div>

</div>

<div class="card" onclick="showSection('motivimi')">

<img src="https://images.unsplash.com/photo-1511988617509-a57c8a288659">

<div class="card-content">
<h2>Motivimi</h2>
<p>Kliko për mesazhe motivuese.</p>
</div>

</div>

<div class="card" onclick="showSection('teknologjia')">

<img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3">

<div class="card-content">
<h2>Teknologjia</h2>
<p>Kliko për teknologjinë moderne.</p>
</div>

</div>

</div>

<section id="moda" class="section">

<h1>Moda</h1>

<p>
Moda për adoleshentët po ndryshon çdo ditë. Ngjyrat pastel, veshjet oversized dhe stili aesthetic janë shumë të famshme tek të rinjtë.
</p>

<button class="back-btn" onclick="goBack()">Kthehu</button>

</section>

<section id="muzika" class="section">

<h1>Muzika</h1>

<p>
Muzika është pjesë shumë e rëndësishme për adoleshentët. Artistët modernë dhe këngët virale ndikojnë shumë në trendet rinore.
</p>

<button class="back-btn" onclick="goBack()">Kthehu</button>

</section>

<section id="motivimi" class="section">

<h1>Motivimi</h1>

<p>
Besimi në veten dhe motivimi ndihmojnë të rinjtë të arrijnë ëndrrat e tyre dhe të kenë sukses në jetë.
</p>

<button class="back-btn" onclick="goBack()">Kthehu</button>

</section>

<section id="teknologjia" class="section">

<h1>Teknologjia</h1>

<p>
Teknologjia moderne ka ndryshuar mënyrën si të rinjtë komunikojnë, mësojnë dhe argëtohen çdo ditë.
</p>

<button class="back-btn" onclick="goBack()">Kthehu</button>

</section>

<footer>
© 2026 Bota Rinore
</footer>

<script>

function showSection(id){

document.getElementById("home").style.display="none";

let sections=document.querySelectorAll(".section");

sections.forEach(section=>{
section.style.display="none";
});

document.getElementById(id).style.display="block";

}

function goBack(){

document.getElementById("home").style.display="grid";

let sections=document.querySelectorAll(".section");

sections.forEach(section=>{
section.style.display="none";
});

}

</script>

</body>
</html>
