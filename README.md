<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lameck Gadgets</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f4f6f9;
    color:#333;
}

header{
    background:#0d47a1;
    color:white;
    text-align:center;
    padding:20px;
}

header h1{
    font-size:40px;
}

header p{
    margin-top:8px;
}

nav{
    background:#1565c0;
    text-align:center;
    padding:12px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:15px;
    font-weight:bold;
}

nav a:hover{
    color:yellow;
}

section{
    padding:30px;
}

h2{
    text-align:center;
    color:#0d47a1;
    margin-bottom:25px;
}

.container{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:25px;
}

.card{
    width:280px;
    background:white;
    border-radius:12px;
    box-shadow:0 5px 12px rgba(0,0,0,.2);
    overflow:hidden;
    text-align:center;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-8px);
}

.logo{
    width:70px;
    margin-top:15px;
}

.phone{
    width:180px;
    height:220px;
    object-fit:contain;
    margin:15px;
}

.card h3{
    color:#1565c0;
    margin-bottom:10px;
}

.card p{
    padding:5px;
}

.price{
    color:green;
    font-size:22px;
    font-weight:bold;
}

button{
    background:#1565c0;
    color:white;
    border:none;
    padding:12px 25px;
    margin:20px;
    border-radius:6px;
    cursor:pointer;
}

button:hover{
    background:#0d47a1;
}

footer{
    background:#0d47a1;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:30px;
}

@media(max-width:768px){

header h1{
    font-size:28px;
}

nav a{
    display:block;
    margin:10px 0;
}

.card{
    width:90%;
}

.phone{
    width:150px;
}

}
</style>

</head>

<body>

<header>
<h1>LAMECK GADGETS</h1>
<p>Your Trusted Smartphone Store</p>
</header>

<nav>
<a href="#iphone">iPhone</a>
<a href="#pixel">Google Pixel</a>
<a href="#samsung">Samsung</a>

</nav>

<!-- iPhone -->

<section id="iphone">

<h2>🍎 Apple iPhones</h2>

<div class="container">

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Apple_logo_black.svg"
alt="Apple Logo">

<img class="phone"
src="https://store.storeimages.cdn-apple.com/1/as-images.apple.com/is/iphone-16-pro-max-deserttitanium-select"
alt="iPhone 16 Pro">

<h3>iPhone 16 Pro</h3>

<p>256GB Storage</p>
<p>48MP Camera</p>
<p>A18 Pro Chip</p>

<p class="price">$1,199</p>

<button>Buy Now</button>

</div>

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Apple_logo_black.svg"
alt="Apple Logo">

<img class="phone"
src="https://store.storeimages.cdn-apple.com/1/as-images.apple.com/is/iphone-15-blue-select"
alt="iPhone 15">

<h3>iPhone 15</h3>

<p>128GB Storage</p>
<p>Super Retina Display</p>
<p>USB-C Charging</p>

<p class="price">$899</p>

<button>Buy Now</button>

</div>

</div>

</section>

<!-- Google Pixel -->

<section id="pixel">

<h2>Google Pixel Phones</h2>

<div class="container">

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Google_2015_logo.svg"
alt="Google Logo">

<img class="phone"
src="https://lh3.googleusercontent.com/pw/AP1GczM"
alt="Google Pixel 9 Pro">

<h3>Google Pixel 9 Pro</h3>

<p>256GB Storage</p>
<p>AI Camera</p>
<p>Tensor Processor</p>

<p class="price">$999</p>

<button>Buy Now</button>

</div>

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Google_2015_logo.svg"
alt="Google Logo">

<img class="phone"
src="https://lh3.googleusercontent.com/pw/AP1GczN"
alt="Google Pixel 8a">

<h3>Google Pixel 8a</h3>

<p>128GB Storage</p>
<p>OLED Display</p>
<p>Long Battery Life</p>

<p class="price">$499</p>

<button>Buy Now</button>

</div>

</div>

</section>

<!-- Samsung -->

<section id="samsung">

<h2>Samsung Galaxy Phones</h2>

<div class="container">

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/2/24/Samsung_Logo.svg"
alt="Samsung Logo">

<img class="phone"
src="https://images.samsung.com/is/image/samsung/p6pim"
alt="Samsung Galaxy S25 Ultra">

<h3>Galaxy S25 Ultra</h3>

<p>256GB Storage</p>
<p>200MP Camera</p>
<p>AMOLED Display</p>

<p class="price">$1,299</p>

<button>Buy Now</button>

</div>

<div class="card">

<img class="logo"
src="https://upload.wikimedia.org/wikipedia/commons/2/24/Samsung_Logo.svg"
alt="Samsung Logo">

<img class="phone"
src="https://images.samsung.com/is/image/samsung/p6pim2"
alt="Samsung Galaxy A56">

<h3>Galaxy A56</h3>

<p>128GB Storage</p>
<p>50MP Camera</p>
<p>Fast Charging</p>

<p class="price">$499</p>

<button>Buy Now</button>

</div>

</div>

</section>

<footer id="contact">

<h2 style="color:white;">Contact Us</h2>

<p><strong>Lameck Gadgets</strong></p>

<p>Email: info@lameckgadgets.com</p>

<p>Phone: +256 760518769</p>

<p>Location: mbarara, Uganda</p>

<br>

<p>&copy; 2026 Lameck Gadgets. All Rights Reserved.</p>

</footer>

</body>
</html>
