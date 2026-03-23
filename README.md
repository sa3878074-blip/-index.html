<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Galaxy Car Garage</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: #111;
    color: white;
}

header {
    background: black;
    padding: 15px;
    text-align: center;
    font-size: 28px;
    font-weight: bold;
    color: yellow;
}

.hero {
    background: url('garage.jpg') no-repeat center/cover;
    height: 300px;
}

.section {
    padding: 20px;
}

h2 {
    color: yellow;
}

.btn {
    background: yellow;
    padding: 10px 20px;
    color: black;
    text-decoration: none;
    display: inline-block;
    margin-top: 10px;
    font-weight: bold;
    border-radius: 5px;
}

.whatsapp {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: green;
    padding: 12px 18px;
    color: white;
    text-decoration: none;
    border-radius: 50px;
}

input, textarea {
    width: 100%;
    padding: 10px;
    margin-top: 10px;
    border: none;
    border-radius: 5px;
}

form {
    background: #222;
    padding: 15px;
    border-radius: 10px;
}

footer {
    text-align:center;
    padding:10px;
    background:black;
}
</style>

</head>
<body>

<header>🚗 GALAXY CAR GARAGE</header>

<div class="hero"></div>

<div class="section">
<h2>About Us</h2>
<p>
Galaxy Car Garage Katol ka trusted service center hai jo Khutba Flyover ke paas hai. 
Yaha hum car repair, washing, denting & painting aur full servicing provide karte hain. 
Fast service aur best quality humari pehchan hai.
</p>
</div>

<div class="section">
<h2>Our Services</h2>
<ul>
<li>Car Repair</li>
<li>Car Washing</li>
<li>Denting & Painting</li>
<li>Full Car Service</li>
</ul>
</div>

<div class="section">
<h2>Book Service</h2>

<form onsubmit="sendWhatsApp(); return false;">
<input type="text" id="name" placeholder="Your Name" required>
<input type="text" id="car" placeholder="Car Model" required>
<textarea id="problem" placeholder="Problem / Service Needed" required></textarea>
<button class="btn" type="submit">Book Now</button>
</form>

</div>

<div class="section">
<h2>Contact</h2>
<p>📞 7070307063</p>
<p>📍 Khutba Flyover, Katol</p>
</div>

<div class="section">
<h2>Location</h2>
<iframe src="https://maps.google.com/maps?q=katol%20khutba%20flyover&t=&z=13&ie=UTF8&iwloc=&output=embed" 
width="100%" height="200" style="border:0;"></iframe>
</div>

<a class="whatsapp" href="https://wa.me/917070307063">Chat</a>

<footer>
© 2026 Galaxy Car Garage
</footer>

<script>
function sendWhatsApp() {
    var name = document.getElementById("name").value;
    var car = document.getElementById("car").value;
    var problem = document.getElementById("problem").value;

    var msg = "Name: " + name + "%0ACar: " + car + "%0AProblem: " + problem;
    window.open("https://wa.me/917070307063?text=" + msg);
}
</script>

</body>
</html>
