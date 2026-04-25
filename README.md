<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Autonix</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    color: white;
    background-image: url("https://img.freepik.com/premium-photo/various-car-repairing-tools-car-repair-advertisment-background_1013208-1438.jpg?semt=ais_hybrid&w=740&q=80");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
}

.overlay {
    background: rgba(0,0,0,0.78);
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}

/* HEADER */
header {
    display: flex;
    justify-content: space-between;
    padding: 15px 20px;
    align-items: center;
    position: sticky;
    top: 0;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(8px);
}

/* BRAND */
.brand {
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo-icon {
    width: 34px;
    height: 34px;
    background: #22c55e;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 900;
    color: black;
}

.logo {
    font-size: 26px;
    font-weight: 900;
    letter-spacing: 2px;
    color: #22c55e;
    text-transform: uppercase;
}

/* MENU */
.top-menu {
    display: flex;
    gap: 12px;
}

.top-menu button {
    background: transparent;
    border: 1px solid rgba(255,255,255,0.2);
    color: white;
    padding: 6px 10px;
    border-radius: 8px;
    cursor: pointer;
}

.top-menu button:hover {
    background: #22c55e;
    border-color: #22c55e;
}

/* CART */
.cart-btn {
    background: #22c55e;
    padding: 8px 12px;
    border-radius: 8px;
    cursor: pointer;
}

/* GRID */
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 15px;
    padding: 20px;
}

.card {
    background: rgba(30,41,59,0.9);
    border-radius: 12px;
    padding: 12px;
    text-align: center;
    cursor: pointer;
    transition: 0.2s;
}

.card:hover {
    transform: scale(1.05);
}

.card img {
    width: 80px;
    margin: 10px auto;
    display: block;
}

/* BUTTON */
button {
    margin-top: 8px;
    padding: 8px;
    border: none;
    background: #22c55e;
    color: white;
    border-radius: 6px;
    cursor: pointer;
}

/* SECTIONS */
.section { display:none; }
.cart-page { padding: 15px; }

input {
    display:block;
    width:100%;
    margin:5px 0;
    padding:8px;
}
</style>
</head>

<body>

<div class="overlay">

<header>

    <div class="brand">
        <div class="logo-icon">A</div>
        <div class="logo">Autonix</div>
    </div>

    <div class="top-menu">
        <button onclick="back()">Главная</button>
        <button onclick="alert('Новости: скоро обновление')">Новости</button>
        <button onclick="alert('Контакты: +7 700 000 0000')">Контакты</button>
    </div>

    <div class="cart-btn" onclick="openCart()">🛒 (<span id="count">0</span>)</div>

</header>

<!-- BRANDS -->
<div id="brands" class="grid">
    <div class="card" onclick="showModels('bmw')">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/44/BMW.svg">
        <p>BMW</p>
    </div>

    <div class="card" onclick="showModels('audi')">
        <img src="https://upload.wikimedia.org/wikipedia/commons/9/92/Audi-Logo_2016.svg">
        <p>AUDI</p>
    </div>

    <div class="card" onclick="showModels('hyundai')">
        <img src="https://upload.wikimedia.org/wikipedia/commons/4/44/Hyundai_Motor_Company_logo.svg">
        <p>HYUNDAI</p>
    </div>

    <div class="card" onclick="showModels('toyota')">
        <img src="https://upload.wikimedia.org/wikipedia/commons/9/9d/Toyota_carlogo.svg">
        <p>TOYOTA</p>
    </div>

    <div class="card" onclick="showModels('mercedes')">
        <img src="https://upload.wikimedia.org/wikipedia/commons/9/90/Mercedes-Logo.svg">
        <p>MERCEDES</p>
    </div>
</div>

<!-- MODELS -->
<div id="models" class="grid section"></div>

<!-- CATEGORIES -->
<div id="categories" class="grid section"></div>

<!-- PARTS -->
<div id="parts" class="grid section"></div>

<!-- CART -->
<div id="cart" class="section cart-page">
    <h2>Корзина</h2>
    <div id="cartItems"></div>
    <h3 id="total">Итого: 0 ₸</h3>

    <input id="name" placeholder="Имя">
    <input id="phone" placeholder="Телефон">
    <input id="address" placeholder="Адрес">

    <button onclick="order()">Оформить</button>
    <button onclick="back()">Назад</button>
</div>

</div>

<script>

const models = {
    bmw: ["M5", "X6"],
    audi: ["RS7", "A6"],
    hyundai: ["Elantra", "Sonata"],
    toyota: ["Camry", "Corolla"],
    mercedes: ["S-Class", "E-Class"]
};

const categories = ["Двигатель","Тормоза","Подвеска"];

const parts = {
    "Двигатель":[{name:"ГРМ",price:35000}],
    "Тормоза":[{name:"Колодки",price:25000}],
    "Подвеска":[{name:"Амортизатор",price:40000}]
};

let cart=[];
let selectedModel="";

function showModels(brand){
    const c=document.getElementById("models");
    c.innerHTML="";
    models[brand].forEach(m=>{
        c.innerHTML += `
        <div class="card" onclick="showCategories('${m}')">
            <h3>${m}</h3>
        </div>`;
    });
    openSection("models");
}

function showCategories(model){
    selectedModel=model;
    const c=document.getElementById("categories");
    c.innerHTML="";
    categories.forEach(cat=>{
        c.innerHTML += `
        <div class="card" onclick="showParts('${cat}')">
            <h3>${cat}</h3>
        </div>`;
    });
    openSection("categories");
}

function showParts(cat){
    const c=document.getElementById("parts");
    c.innerHTML="";
    parts[cat].forEach(p=>{
        c.innerHTML += `
        <div class="card">
            <h3>${selectedModel}</h3>
            <p>${p.name}</p>
            <p>${p.price} ₸</p>
            <button onclick='add("${p.name}",${p.price})'>В корзину</button>
        </div>`;
    });
    openSection("parts");
}

function add(name,price){
    cart.push({name,price});
    document.getElementById("count").innerText=cart.length;
}

function openCart(){
    const c=document.getElementById("cartItems");
    c.innerHTML="";
    let total=0;

    cart.forEach(i=>{
        total+=i.price;
        c.innerHTML += `
        <div class="card">
            ${i.name} - ${i.price} ₸
        </div>`;
    });

    document.getElementById("total").innerText="Итого: "+total+" ₸";
    openSection("cart");
}

function order(){
    let msg="Заказ Autonix:%0A";
    cart.forEach(i=>{
        msg+=i.name+" "+i.price+"₸%0A";
    });
    window.open("https://wa.me/77000000000?text="+msg);
}

function back(){
    openSection("brands");
}

function openSection(id){
    document.querySelectorAll(".grid,.section").forEach(e=>{
        e.style.display="none";
    });

    const el = document.getElementById(id);
    if(id === "cart"){
        el.style.display = "block";
    } else {
        el.style.display = "grid";
    }
}

</script>

</body>
</html>
