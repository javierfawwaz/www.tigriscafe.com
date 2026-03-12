# www.tigriscafe.com
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">

<title>Tigris Cafe Samarinda</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<header>

<h1>TIGRIS CAFE</h1>

<nav>

<a href="#about">About</a>
<a href="#menu">Menu</a>
<a href="#gallery">Gallery</a>
<a href="#booking">Booking</a>
<a href="#contact">Contact</a>

</nav>

</header>

<section class="hero">

<h2>Experience Coffee, Food & Community</h2>

<p>Cafe & Carwash lifestyle place in Samarinda</p>

<button onclick="scrollToBooking()">Book Table</button>

</section>

<section id="about">

<h2>About Tigris</h2>

<p>

Tigris Cafe & Carwash adalah cafe lifestyle di Samarinda yang menggabungkan
coffee shop, restaurant, dan layanan carwash dalam satu tempat.

Tempat ini terkenal sebagai lokasi nongkrong, event komunitas,
dan gathering brand di kota Samarinda.

</p>

</section>

<section id="menu">

<h2>Menu</h2>

<div class="menu-grid">

<div class="menu-item">
<h3>Vanilla Latte</h3>
<p>Rp32.000</p>
</div>

<div class="menu-item">
<h3>Hazelnut Latte</h3>
<p>Rp34.000</p>
</div>

<div class="menu-item">
<h3>Americano</h3>
<p>Rp28.000</p>
</div>

<div class="menu-item">
<h3>Matcha Latte</h3>
<p>Rp35.000</p>
</div>

<div class="menu-item">
<h3>Chicken Katsu Curry</h3>
<p>Rp48.000</p>
</div>

<div class="menu-item">
<h3>Beef Rice Bowl</h3>
<p>Rp52.000</p>
</div>

<div class="menu-item">
<h3>Pasta Carbonara</h3>
<p>Rp49.000</p>
</div>

<div class="menu-item">
<h3>Cookie Bomb Dessert</h3>
<p>Rp30.000</p>
</div>

</div>

</section>

<section id="gallery">

<h2>Gallery</h2>

<div class="gallery">

<img src="img1.jpg">
<img src="img2.jpg">
<img src="img3.jpg">
<img src="img4.jpg">

</div>

</section>

<section id="booking">

<h2>Table Reservation</h2>

<form>

<input type="text" placeholder="Name" required>

<input type="email" placeholder="Email" required>

<input type="date">

<input type="time">

<textarea placeholder="Special Request"></textarea>

<button type="submit">Book Now</button>

</form>

</section>

<section id="contact">

<h2>Contact</h2>

<p>📍 Jl. Belatuk No.10 A-B</p>

<p>📞 0813-4537-5387</p>

<p>📷 Instagram: @tigris.smr</p>

<p>

🕒 Operational Hours

Mon-Thu: 09:00-22:00  
Fri-Sat: 09:00-23:00  
Sun: 09:00-22:00  

</p>

</section>

<footer>

<p>© 2026 Tigris Cafe Samarinda</p>

</footer>

<script src="script.js"></script>

</body>
</html>
body{

margin:0;
font-family:Arial;
background:#111;
color:white;

}

header{

display:flex;
justify-content:space-between;
padding:20px;
background:black;

}

nav a{

color:white;
margin:10px;
text-decoration:none;

}

.hero{

height:400px;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
background:url(hero.jpg) center/cover;

}

button{

background:#d4a017;
border:none;
padding:12px 25px;
color:white;
font-size:16px;

}

.menu-grid{

display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
padding:40px;

}

.menu-item{

background:#222;
padding:20px;

}

.gallery{

display:grid;
grid-template-columns:repeat(4,1fr);

}

.gallery img{

width:100%;

}

form{

display:flex;
flex-direction:column;
width:300px;
margin:auto;

}

form input, textarea{

margin:10px 0;
padding:10px;

}

footer{

text-align:center;
padding:20px;
background:black;

}
function scrollToBooking(){

document.getElementById("booking").scrollIntoView({
behavior:"smooth"
})

}

