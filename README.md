# Smart-agriculture-app
"smart Agriculture app"



<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Smart Agriculture Pro</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
scroll-behavior:smooth;
}

/* ===== GLOBAL ===== */
body{
background:#e8f5e9;
}

#dark:target ~ .app{
background:#121212;
color:white;
}

#dark:target ~ .app .card,
#dark:target ~ .app .login-box,
#dark:target ~ .app .settings-card,
#dark:target ~ .app nav{
background:#1e1e1e;
color:white;
}

/* ===== LOADING ANIMATION ===== */
.loader{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:#1b5e20;
color:white;
animation:fadeOut 2.5s forwards;
}

.spinner{
width:60px;
height:60px;
border:6px solid #a5d6a7;
border-top:6px solid white;
border-radius:50%;
animation:spin 1s linear infinite;
}

@keyframes spin{
100%{transform:rotate(360deg);}
}

@keyframes fadeOut{
0%{opacity:1;}
90%{opacity:1;}
100%{opacity:0;visibility:hidden;}
}

/* ===== APP CONTAINER ===== */
.app{
animation:fadeIn 1.5s ease;
}

@keyframes fadeIn{
from{opacity:0;}
to{opacity:1;}
}

/* ===== NAVIGATION MENU ===== */
nav{
position:fixed;
left:0;
top:0;
width:70px;
height:100%;
background:#1b5e20;
display:flex;
flex-direction:column;
align-items:center;
padding-top:20px;
gap:20px;
z-index:100;
}

nav a{
color:white;
font-size:28px;
text-decoration:none;
}

/* ===== SECTIONS ===== */
section{
min-height:100vh;
padding:20px 20px 20px 90px;
animation:slideIn 0.6s ease;
}

@keyframes slideIn{
from{transform:translateX(30px);opacity:0;}
to{transform:translateX(0);opacity:1;}
}

/* ===== SPLASH ===== */
.splash{
background:linear-gradient(135deg,#1b5e20,#43a047);
color:white;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
}

.logo{
font-size:90px;
}

/* ===== BUTTON ===== */
.btn{
display:inline-block;
padding:14px 24px;
background:#1b5e20;
color:white;
border-radius:10px;
text-decoration:none;
margin-top:15px;
font-size:18px;
}

.btn:active{
transform:scale(0.95);
}

/* ===== LOGIN ===== */
.login-box{
max-width:340px;
margin:auto;
background:white;
padding:20px;
border-radius:14px;
box-shadow:0 6px 12px rgba(0,0,0,0.2);
}

input{
width:100%;
padding:12px;
margin:10px 0;
border-radius:8px;
border:1px solid #ccc;
}

/* ===== HEADER ===== */
header{
background:#1b5e20;
color:white;
padding:15px;
border-radius:12px;
text-align:center;
}

/* ===== DASHBOARD ===== */
.container{
display:grid;
gap:14px;
margin-top:15px;
}

.card{
background:white;
padding:16px;
border-radius:14px;
box-shadow:0 4px 8px rgba(0,0,0,0.15);
}

/* ===== ADVANCED GRAPH ===== */
.circle{
width:90px;
height:90px;
border-radius:50%;
background:conic-gradient(#2e7d32 var(--p),#ddd 0);
display:flex;
align-items:center;
justify-content:center;
font-weight:bold;
margin:auto;
}

/* ===== SETTINGS ===== */
.settings-card{
background:white;
padding:16px;
border-radius:14px;
margin:10px 0;
box-shadow:0 4px 8px rgba(0,0,0,0.15);
}

/* ===== RESPONSIVE ===== */
@media(min-width:600px){
.container{
grid-template-columns:1fr 1fr;
}
}
</style>
</head>

<body>

<div id="dark"></div>

<!-- ===== LOADING SCREEN ===== -->
<div class="loader">
<div class="spinner"></div>
</div>

<div class="app">

<!-- ===== SIDE MENU ===== -->
<nav>
<a href="#splash">🌱</a>
<a href="#login">🔑</a>
<a href="#dashboard">📊</a>
<a href="#settings">⚙️</a>
<a href="#dark">🌙</a>
</nav>

<!-- ===== SPLASH ===== -->
<section id="splash" class="splash">
<div>
<div class="logo">🌱</div>
<h1>Smart Agriculture Pro</h1>
<p>የስማርት ግብርና | Qonnaa Smart</p>
<a href="#login" class="btn">Enter App</a>
</div>
</section>

<!-- ===== LOGIN ===== -->
<section id="login">
<div class="login-box">
<h2>Login | ግባ | Seeni</h2>
<input placeholder="Username">
<input type="password" placeholder="Password">
<a href="#dashboard" class="btn">Login</a>
</div>
</section>

<!-- ===== DASHBOARD ===== -->
<section id="dashboard">

<header>
<h2>🌾 Agriculture Dashboard</h2>
</header>

<div class="container">

<div class="card">
<h3>Soil Fertility<br>የአፈር ፍሬነት<br>Lafaa</h3>
<div class="circle" style="--p:270deg">75%</div>
</div>

<div class="card">
<h3>Humidity<br>እርጥበት<br>Hojjaa</h3>
<div class="circle" style="--p:216deg">60%</div>
</div>

<div class="card">
<h3>Temperature<br>ሙቀት<br>Ho'a</h3>
<div class="circle" style="--p:180deg">24°C</div>
</div>

<div class="card">
<h3>Soil pH<br>pH አፈር<br>pH Lafaa</h3>
<div class="circle" style="--p:244deg">6.8</div>
</div>

</div>

</section>

<!-- ===== SETTINGS ===== -->
<section id="settings">

<header>
<h2>Settings | ቅንብሮች | Qindaa'ina</h2>
</header>

<div class="settings-card">
<h3>Language</h3>
<p>English / አማርኛ / Afaan Oromoo</p>
</div>

<div class="settings-card">
<h3>Theme</h3>
<p>Light & Dark Mode</p>
</div>

<div class="settings-card">
<h3>About</h3>
<p>Smart Agriculture Monitoring System 2026</p>
</div>

</section>

</div>

</body>
</html>
