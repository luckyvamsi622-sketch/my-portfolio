
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vamsi Store</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6f9;
    color: #222;
}

header {
    background: #111827;
    color: white;
    padding: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h2 {
    color: #38bdf8;
}

.cart {
    background: #38bdf8;
    color: #111;
    padding: 10px 15px;
    border-radius: 8px;
    font-weight: bold;
}

.hero {
    background: linear-gradient(120deg, #172554, #0284c7);
    color: white;
    text-align: center;
    padding: 65px 15px;
}

.hero h1 {
    font-size: 36px;
}

.hero p {
    font-size: 17px;
}

.products {
    padding: 35px 15px;
    text-align: center;
}

.products h2 {
    font-size: 28px;
}

.product-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.product {
    background: white;
    padding: 20px;
    border-radius: 12px;
    width: 220px;
    box-shadow: 0 3px 12px #0001;
}

.product .emoji {
    font-size: 65px;
}

.product h3 {
    margin: 10px;
}

.price {
    color: #0284c7;
    font-size: 20px;
    font-weight: bold;
}

button {
    background: #0284c7;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    cursor: pointer;
}

button:hover {
    background: #075985;
}

footer {
    background: #111827;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 30px;
}
</style>
</head>

<body>

<header>
    <h2>VAMSI STORE 🛍️</h2>
    <div class="cart">
        Cart: <span id="count">0</span>
    </div>
</header>

<section class="hero">
    <h1>Welcome to Vamsi Store!</h1>
    <p>Discover amazing products at great prices.</p>
    <button onclick="showProducts()">Shop Now</button>
</section>

<section class="products" id="products">
    <h2>Our Products</h2>

    <div class="product-list">

        <div class="product">
            <div class="emoji">👟</div>
            <h3>Sports Shoes</h3>
            <p class="price">₹999</p>
            <button onclick="addCart('Sports Shoes')">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">⌚</div>
            <h3>Smart Watch</h3>
            <p class="price">₹1499</p>
            <button onclick="addCart('Smart Watch')">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">🎧</div>
            <h3>Headphones</h3>
            <p class="price">₹799</p>
            <button onclick="addCart('Headphones')">
                Add to Cart
            </button>
        </div>

        <div class="product">
            <div class="emoji">🎒</div>
            <h3>Backpack</h3>
            <p class="price">₹599</p>
            <button onclick="addCart('Backpack')">
                Add to Cart
            </button>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Vamsi Store</p>
    <p>Created with HTML, CSS and JavaScript</p>
</footer>

<script>
let count = 0;

function addCart(product) {
    count++;
    document.getElementById("count").innerText = count;

    alert(product + " added to cart!");
}

function showProducts() {
    document.getElementById("products").scrollIntoView({
        behavior: "smooth"
    });
}
</script>

</body>
</html>

