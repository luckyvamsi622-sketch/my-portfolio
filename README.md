
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Vamsi Food House</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #fffaf3;
    color: #29211b;
}

header {
    background: #25160f;
    color: white;
    padding: 18px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
}

.logo {
    color: #ffad42;
    font-size: 23px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 8px;
}

nav a:hover {
    color: #ffad42;
}

.hero {
    min-height: 440px;
    background: linear-gradient(#0008, #0009),
    url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1400")
    center/cover;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: white;
    text-align: center;
    padding: 35px 20px;
}

.hero h1 {
    font-size: 42px;
    color: #ffbd59;
}

.hero p {
    font-size: 18px;
    margin-top: 15px;
}

.btn {
    background: #e87524;
    color: white;
    padding: 13px 25px;
    border: none;
    border-radius: 7px;
    text-decoration: none;
    display: inline-block;
    margin-top: 22px;
    cursor: pointer;
    font-weight: bold;
}

section {
    padding: 55px 6%;
    text-align: center;
}

section h2 {
    color: #a94e18;
    font-size: 30px;
    margin-bottom: 25px;
}

.about p {
    max-width: 650px;
    margin: auto;
    line-height: 1.8;
    color: #62564d;
}

.menu {
    background: #fff0dc;
}

.food-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 22px;
}

.food {
    background: white;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 15px #0001;
    padding-bottom: 20px;
}

.food img {
    width: 100%;
    height: 170px;
    object-fit: cover;
}

.food h3 {
    margin: 15px 5px 8px;
}

.food p {
    color: #b35b22;
    font-size: 19px;
    font-weight: bold;
    margin-bottom: 12px;
}

.food button {
    background: #e87524;
    color: white;
    border: none;
    padding: 11px 18px;
    border-radius: 6px;
    cursor: pointer;
}

.cart {
    background: #25160f;
    color: white;
    border-radius: 12px;
    max-width: 500px;
    margin: 25px auto 0;
    padding: 20px;
}

.cart button {
    margin-top: 12px;
}

.contact {
    background: #25160f;
    color: white;
}

.contact h2 {
    color: #ffbd59;
}

.contact p {
    margin: 12px;
}

footer {
    background: #160d08;
    color: white;
    padding: 20px;
    text-align: center;
}

@media(max-width: 600px) {
    .hero h1 {
        font-size: 32px;
    }

    header {
        justify-content: center;
    }

    nav {
        text-align: center;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🍴 VAMSI FOOD HOUSE</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#menu">Menu</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<div class="hero" id="home">
    <h1>Welcome to Vamsi Food House</h1>

    <p>Delicious Food, Happy Moments!</p>

    <a href="#menu" class="btn">Explore Our Menu</a>
</div>

<section class="about" id="about">
    <h2>About Our Restaurant</h2>

    <p>
        Welcome to Vamsi Food House!
        We love serving delicious food
        with great taste and quality.
        Enjoy your favourite meals with
        family and friends.
    </p>
</section>

<section class="menu" id="menu">
    <h2>Our Special Menu 🍕</h2>

    <div class="food-list">

        <div class="food">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=600"
            alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>₹249</p>
            <button onclick="addCart('Cheese Pizza',249)">
                Add to Cart
            </button>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600"
            alt="Burger">
            <h3>Chicken Burger</h3>
            <p>₹149</p>
            <button onclick="addCart('Chicken Burger',149)">
                Add to Cart
            </button>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600"
            alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p>₹199</p>
            <button onclick="addCart('Chicken Biryani',199)">
                Add to Cart
            </button>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=600"
            alt="Noodles">
            <h3>Special Noodles</h3>
            <p>₹129</p>
            <button onclick="addCart('Special Noodles',129)">
                Add to Cart
            </button>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=600"
            alt="Dessert">
            <h3>Chocolate Dessert</h3>
            <p>₹99</p>
            <button onclick="addCart('Chocolate Dessert',99)">
                Add to Cart
            </button>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1544145945-f90425340c7e?w=600"
            alt="Juice">
            <h3>Fresh Juice</h3>
            <p>₹79</p>
            <button onclick="addCart('Fresh Juice',79)">
                Add to Cart
            </button>
        </div>

    </div>

    <div class="cart">
        <h2 style="color:#ffbd59">🛒 Your Cart</h2>

        <p id="cartItems">No items added yet.</p>

        <h3 id="total">Total: ₹0</h3>

        <button class="btn" onclick="checkout()">
            Place Demo Order
        </button>
    </div>
</section>

<section id="contact" class="contact">
    <h2>Contact Us</h2>

    <p>📍 Location: Your City, India</p>

    <p>📞 Phone: Add Your Number</p>

    <p>✉️ Email: yourmail@example.com</p>
</section>

<footer>
    <p>© 2026 Vamsi Food House</p>
    <p>Made with ❤️ using HTML, CSS & JavaScript</p>
</footer>

<script>
let cart = [];
let total = 0;

function addCart(name, price) {
    cart.push({name, price});
    total += price;
    updateCart();
}

function updateCart() {
    let text = "";

    cart.forEach(function(item) {
        text += item.name + " - ₹" + item.price + "<br>";
    });

    document.getElementById("cartItems").innerHTML =
        text || "No items added yet.";

    document.getElementById("total").innerText =
        "Total: ₹" + total;
}

function checkout() {
    if (cart.length === 0) {
        alert("Please add food items first!");
        return;
    }

    alert(
        "Demo order placed!\n" +
        "Items: " + cart.length +
        "\nTotal: ₹" + total
    );
}
</script>

</body>
</html>





