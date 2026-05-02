# debug<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Box & Beyond Moving | Professional Moving Services</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
}

body {
    background: #0a0a0a;
    color: #fff;
}

/* NAVBAR */
nav {
    display: flex;
    justify-content: space-between;
    padding: 20px 8%;
    background: rgba(0,0,0,0.9);
    position: fixed;
    width: 100%;
    top: 0;
}

nav h1 {
    color: gold;
}

nav a {
    color: white;
    margin-left: 20px;
    text-decoration: none;
}

/* HERO */
.hero {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    background: linear-gradient(to right, #000000cc, #000000cc),
                url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c');
    background-size: cover;
}

.hero h2 {
    font-size: 3rem;
}

.hero p {
    margin: 20px 0;
}

.btn {
    background: gold;
    padding: 12px 25px;
    color: black;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

/* SECTIONS */
section {
    padding: 80px 8%;
}

.services {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.card {
    background: #111;
    padding: 20px;
    border-radius: 10px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
}

/* CONTACT */
.contact {
    text-align: center;
}

/* FOOTER */
footer {
    text-align: center;
    padding: 20px;
    background: #000;
}
</style>
</head>

<body>

<nav>
    <h1>Box & Beyond</h1>
    <div>
        <a href="#services">Services</a>
        <a href="#labor">Labor</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<div class="hero">
    <div>
        <h2>Premium Moving Services</h2>
        <p>Serving Dallas–Fort Worth to Southern Oklahoma</p>
        <a href="tel:9034217733" class="btn">Call Now: 903-421-7733</a>
    </div>
</div>

<section id="services">
    <h2>Our Services</h2>
    <div class="services">
        <div class="card"><h3>Local Moving</h3><p>Fast, safe moves across the metroplex.</p></div>
        <div class="card"><h3>Long Distance</h3><p>Reliable moving across Texas and beyond.</p></div>
        <div class="card"><h3>Packing & Unpacking</h3><p>Professional packing to protect your belongings.</p></div>
        <div class="card"><h3>Loading & Unloading</h3><p>We handle the heavy lifting.</p></div>
        <div class="card"><h3>Furniture Assembly</h3><p>We disassemble and reassemble furniture.</p></div>
        <div class="card"><h3>Storage Solutions</h3><p>Short and long-term secure storage options.</p></div>
    </div>
</section>

<section id="labor">
    <h2>Labor Only Services</h2>
    <div class="services">
        <div class="card"><h3>Truck Loading</h3><p>Maximize space and protect items.</p></div>
        <div class="card"><h3>Truck Unloading</h3><p>Quick and careful unloading.</p></div>
        <div class="card"><h3>In-Home Moves</h3><p>Furniture rearranging made easy.</p></div>
        <div class="card"><h3>Heavy Lifting</h3><p>Safes, pianos, and bulky items.</p></div>
    </div>
</section>

<section class="contact" id="contact">
    <h2>Get a Free Quote</h2>
    <p>Call us today or click below</p>
    <a href="tel:9034217733" class="btn">903-421-7733</a>
</section>

<footer>
    <p>© 2026 Box & Beyond Moving | Professional Moving Services</p>
</footer>

</body>
</html>