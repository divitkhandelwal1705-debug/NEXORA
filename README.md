
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DAYMARK | Everything, Elevated.</title>

<style>
:root {
  --bg:#0b1020;
  --panel:#141c30;
  --card:#19243a;
  --orange:#ff9b54;
  --text:#f5f5f7;
  --muted:#a8b2c5;
}

* {box-sizing:border-box;margin:0;padding:0}

body {
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
}

header {
  padding:20px 6%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #283249;
  position:sticky;
  top:0;
  background:#0b1020ee;
  backdrop-filter:blur(15px);
  z-index:10;
}

.logo {
  font-size:27px;
  font-weight:900;
  letter-spacing:3px;
  color:var(--orange);
}

nav {display:flex;gap:22px;align-items:center}

nav a {
  color:white;
  text-decoration:none;
  font-size:14px;
}

.cart-button,.primary {
  background:var(--orange);
  color:#16121a;
  padding:12px 19px;
  border:0;
  border-radius:8px;
  font-weight:bold;
  cursor:pointer;
}

.hero {
  padding:85px 7%;
  background:
  radial-gradient(circle at 80% 40%,#70452e 0%,transparent 35%),
  linear-gradient(120deg,#11182a,#252c43);
  min-height:390px;
  display:flex;
  align-items:center;
}

.hero-content {max-width:650px}

.hero h1 {
  font-size:clamp(42px,7vw,75px);
  line-height:1.05;
  margin:18px 0;
}

.hero h1 span {color:var(--orange)}

.hero p {
  color:var(--muted);
  font-size:17px;
  line-height:1.8;
  margin-bottom:25px;
}

.tag {
  color:var(--orange);
  letter-spacing:3px;
  font-size:12px;
  font-weight:bold;
}

.section {padding:55px 6%}

.section-heading {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:25px;
  gap:15px;
  flex-wrap:wrap;
}

.section-heading h2 {font-size:27px}

.categories {
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin:25px 0;
}

.category {
  padding:12px 18px;
  background:var(--panel);
  color:white;
  border:1px solid #303b53;
  border-radius:30px;
  cursor:pointer;
}

.category.active,.category:hover {
  background:var(--orange);
  color:#151515;
}

.tools {
  display:flex;
  gap:12px;
  margin:20px 0 30px;
  flex-wrap:wrap;
}

input,select {
  padding:13px;
  background:var(--panel);
  color:white;
  border:1px solid #35415b;
  border-radius:8px;
  outline:none;
}

#search {flex:1;min-width:180px}

.products {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:22px;
}

.product {
  background:var(--card);
  border:1px solid #29354d;
  border-radius:13px;
  overflow:hidden;
  transition:.25s;
}

.product:hover {
  transform:translateY(-6px);
  border-color:var(--orange);
}

.product img {
  width:100%;
  height:190px;
  object-fit:cover;
  background:#fff;
}

.product-info {padding:17px}

.product-info small {color:var(--orange)}

.product-info h3 {
  margin:10px 0;
  font-size:17px;
}

.rating {color:#ffc46b;font-size:13px}

.price {
  font-size:21px;
  font-weight:bold;
  margin:13px 0;
}

.add {
  width:100%;
  padding:12px;
  background:var(--orange);
  color:#111;
  border:0;
  border-radius:7px;
  font-weight:bold;
  cursor:pointer;
}

.add:hover {background:#ffb77e}

.features {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(190px,1fr));
  gap:18px;
}

.feature {
  background:var(--panel);
  padding:25px;
  border-radius:12px;
  border:1px solid #303b53;
}

.feature h3 {margin:12px 0}

.feature p {color:var(--muted);line-height:1.6}

footer {
  padding:40px 6%;
  background:#080c17;
  color:var(--muted);
  text-align:center;
  line-height:2;
}

.cart-panel {
  position:fixed;
  right:-420px;
  top:0;
  height:100%;
  width:min(400px,100%);
  background:#141c30;
  z-index:20;
  padding:25px;
  transition:.3s;
  overflow-y:auto;
  box-shadow:0 0 40px #0008;
}

.cart-panel.open {right:0}

.cart-header {
  display:flex;
  justify-content:space-between;
  margin-bottom:25px;
}

.cart-item {
  padding:15px 0;
  border-bottom:1px solid #35415b;
  display:flex;
  justify-content:space-between;
  gap:12px;
}

.cart-item button {
  background:none;
  border:0;
  color:var(--orange);
  cursor:pointer;
}

.total {
  font-size:23px;
  margin:25px 0;
}

.checkout {width:100%;padding:15px}

.close {
  cursor:pointer;
  font-size:25px;
  background:none;
  border:0;
  color:white;
}

.empty {
  color:var(--muted);
  padding:20px 0;
}

@media(max-width:650px) {
  nav a {display:none}
  .hero {padding:65px 7%}
  header {padding:16px 5%}
}
</style>
</head>

<body>

<header>
  <div class="logo">DAYMARK.</div>

  <nav>
    <a href="#home">Home</a>
    <a href="#shop">Shop</a>
    <a href="#about">About</a>
    <button class="cart-button" onclick="toggleCart()">
      🛒 Cart (<span id="cartCount">0</span>)
    </button>
  </nav>
</header>

<section class="hero" id="home">
  <div class="hero-content">
    <div class="tag">WELCOME TO DAYMARK</div>
    <h1>Everything you need.<br><span>One destination.</span></h1>
    <p>
      Discover products, explore possibilities and
      experience a smarter way to shop.
      Welcome to a marketplace without limits.
    </p>
    <a href="#shop">
      <button class="primary">Explore Marketplace →</button>
    </a>
  </div>
</section>

<section class="section" id="shop">

  <div class="section-heading">
    <div>
      <div class="tag">DISCOVER SOMETHING NEW</div>
      <h2>Explore the marketplace</h2>
    </div>
    <span id="resultCount"></span>
  </div>

  <div class="categories" id="categories"></div>

  <div class="tools">
    <input id="search" placeholder="Search anything..." oninput="renderProducts()">

    <select id="sort" onchange="renderProducts()">
      <option value="default">Sort: Featured</option>
      <option value="low">Price: Low to High</option>
      <option value="high">Price: High to Low</option>
      <option value="rating">Top Rated</option>
    </select>
  </div>

  <div class="products" id="products"></div>
</section>

<section class="section" id="about">
  <div class="tag">THE DAYMARK DIFFERENCE</div>
  <h2 style="margin:12px 0 28px">Shopping, reimagined.</h2>

  <div class="features">
    <div class="feature">
      <div style="font-size:30px">🌍</div>
      <h3>Everything in one place</h3>
      <p>Explore multiple shopping categories in one marketplace.</p>
    </div>

    <div class="feature">
      <div style="font-size:30px">⚡</div>
      <h3>Simple experience</h3>
      <p>Find products and manage your shopping cart easily.</p>
    </div>

    <div class="feature">
      <div style="font-size:30px">✨</div>
      <h3>Discover more</h3>
      <p>Explore new products and discover interesting collections.</p>
    </div>

    <div class="feature">
      <div style="font-size:30px">📱</div>
      <h3>Shop anywhere</h3>
      <p>A responsive shopping experience across devices.</p>
    </div>
  </div>
</section>

<footer>
  <div class="logo">DAYMARK.</div>
  <p>Everything, Elevated.</p>
  <p>Built for discovery. Designed for everyone.</p>
  <p>© 2026 DAYMARK. Demo marketplace.</p>
</footer>

<div class="cart-panel" id="cartPanel">
  <div class="cart-header">
    <h2>Your Shopping Cart</h2>
    <button class="close" onclick="toggleCart()">×</button>
  </div>

  <div id="cartItems"></div>

  <div class="total">
    Total: ₹<span id="total">0</span>
  </div>

  <button class="primary checkout" onclick="checkout()">
    Proceed to Checkout →
  </button>
</div>

<script>

const categories = [
  "All","Electronics","Fashion","Home",
  "Books","Beauty","Sports","Accessories"
];

const products = [
  {
    id:1,name:"Wireless Headphones",
    category:"Electronics",price:2499,rating:4.8,
    image:"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=600"
  },
  {
    id:2,name:"Smart Watch",
    category:"Electronics",price:3999,rating:4.6,
    image:"https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
  },
  {
    id:3,name:"Classic Sneakers",
    category:"Fashion",price:2199,rating:4.7,
    image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=600"
  },
  {
    id:4,name:"Modern Backpack",
    category:"Accessories",price:1499,rating:4.5,
    image:"https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=600"
  },
  {
    id:5,name:"Minimal Desk Lamp",
    category:"Home",price:1199,rating:4.4,
    image:"https://images.unsplash.com/photo-1507473885765-e6ed057f782c?w=600"
  },
  {
    id:6,name:"Design Inspiration Book",
    category:"Books",price:599,rating:4.9,
    image:"https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=600"
  },
  {
    id:7,name:"Skincare Essentials",
    category:"Beauty",price:899,rating:4.6,
    image:"https://images.unsplash.com/photo-1608248543803-ba4f8c70ae0b?w=600"
  },
  {
    id:8,name:"Sports Water Bottle",
    category:"Sports",price:499,rating:4.5,
    image:"https://images.unsplash.com/photo-1602143407151-7111542de6e8?w=600"
  },
  {
    id:9,name:"Premium Sunglasses",
    category:"Accessories",price:999,rating:4.3,
    image:"https://images.unsplash.com/photo-1511499767150-a48a237f0083?w=600"
  },
  {
    id:10,name:"Modern Chair",
    category:"Home",price:4999,rating:4.7,
    image:"https://images.unsplash.com/photo-1503602642458-232111445657?w=600"
  },
  {
    id:11,name:"Digital Camera",
    category:"Electronics",price:12999,rating:4.8,
    image:"https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=600"
  },
  {
    id:12,name:"Everyday Hoodie",
    category:"Fashion",price:1599,rating:4.4,
    image:"https://images.unsplash.com/photo-1556821840-3a63f95609a7?w=600"
  }
];

let selectedCategory = "All";
let cart = [];

function renderCategories() {
  document.getElementById("categories").innerHTML =
    categories.map(category => `
      <button class="category ${selectedCategory === category ? "active" : ""}"
      onclick="selectCategory('${category}')">
      ${category}
      </button>
    `).join("");
}

function selectCategory(category) {
  selectedCategory = category;
  renderCategories();
  renderProducts();
}

function renderProducts() {
  const search = document.getElementById("search").value.toLowerCase();
  const sort = document.getElementById("sort").value;

  let filtered = products.filter(p =>
    (selectedCategory === "All" || p.category === selectedCategory) &&
    (p.name.toLowerCase().includes(search) ||
     p.category.toLowerCase().includes(search))
  );

  if(sort === "low") filtered.sort((a,b)=>a.price-b.price);
  if(sort === "high") filtered.sort((a,b)=>b.price-a.price);
  if(sort === "rating") filtered.sort((a,b)=>b.rating-a.rating);

  document.getElementById("resultCount").textContent =
    filtered.length + " products";

  document.getElementById("products").innerHTML =
    filtered.length ? filtered.map(p => `
      <div class="product">
        <img src="${p.image}" alt="${p.name}"
        onerror="this.src='https://placehold.co/600x400/19243a/ffffff?text=DAYMARK'">

        <div class="product-info">
          <small>${p.category}</small>
          <h3>${p.name}</h3>
          <div class="rating">★ ${p.rating} / 5</div>
          <div class="price">₹${p.price.toLocaleString("en-IN")}</div>
          <button class="add" onclick="addToCart(${p.id})">
            Add to Cart +
          </button>
        </div>
      </div>
    `).join("") : "<p>No products found. Try another search.</p>";
}

function addToCart(id) {
  const existing = cart.find(item=>item.id===id);

  if(existing) existing.quantity++;
  else cart.push({id,quantity:1});

  updateCart();
}

function changeQuantity(id,amount) {
  const item = cart.find(item=>item.id===id);
  if(!item) return;

  item.quantity += amount;

  if(item.quantity <= 0) {
    cart = cart.filter(item=>item.id!==id);
  }

  updateCart();
}

function removeItem(id) {
  cart = cart.filter(item=>item.id!==id);
  updateCart();
}

function updateCart() {
  const count = cart.reduce((sum,item)=>sum+item.quantity,0);

  document.getElementById("cartCount").textContent=count;

  let total=0;

  document.getElementById("cartItems").innerHTML =
    cart.length ? cart.map(item=>{
      const p=products.find(product=>product.id===item.id);
      total+=p.price*item.quantity;

      return `
        <div class="cart-item">
          <div>
            <strong>${p.name}</strong>
            <p>₹${p.price.toLocaleString("en-IN")}</p>
            <button onclick="changeQuantity(${p.id},-1)">−</button>
            ${item.quantity}
            <button onclick="changeQuantity(${p.id},1)">+</button>
          </div>
          <button onclick="removeItem(${p.id})">Remove</button>
        </div>
      `;
    }).join("") : '<p class="empty">Your cart is empty. Start exploring!</p>';

  document.getElementById("total").textContent =
    total.toLocaleString("en-IN");
}

function toggleCart() {
  document.getElementById("cartPanel").classList.toggle("open");
}

function checkout() {
  if(cart.length===0) {
    alert("Your shopping cart is empty!");
    return;
  }

  alert(
    "Welcome to DAYMARK checkout!\\n\\n" +
    "Your demo order total is ₹" +
    document.getElementById("total").textContent +
    "\\n\\nReal payment processing is not connected yet."
  );
}

renderCategories();
renderProducts();
updateCart();

</script>

</body>
</html>

