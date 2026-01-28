<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AIRO Tea Shop</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(rgba(0,0,0,.5), rgba(0,0,0,.5)),
        url('https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1600');
      background-size: cover;
      background-attachment: fixed;
      color: #fff;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 15px 25px;
      background: rgba(120, 0, 0, .9);
    }
    header .left {
      display: flex;
      align-items: center;
      gap: 15px;
    }
    header img {
      width: 60px;
      height: 60px;
      border-radius: 50%;
    }
    button {
      padding: 6px 12px;
      border: none;
      border-radius: 6px;
      background: gold;
      cursor: pointer;
    }
    .container {
      display: flex;
      padding: 15px;
      gap: 15px;
    }
    .filters {
      text-align: center;
      padding: 10px;
    }
    .products {
      flex: 3;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
    }
    .card {
      background: rgba(255,255,255,.95);
      color: #000;
      padding: 15px;
      border-radius: 14px;
      text-align: center;
      box-shadow: 0 6px 12px rgba(0,0,0,.3);
    }
    .qty-controls {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-top: 8px;
    }
    .cart {
      flex: 1;
      background: rgba(255,255,255,.95);
      color: #000;
      padding: 15px;
      border-radius: 14px;
    }
    .cart li {
      display: flex;
      justify-content: space-between;
      margin-bottom: 6px;
    }
    section {
      background: rgba(255,255,255,.9);
      color: #000;
      margin: 15px;
      padding: 20px;
      border-radius: 14px;
    }
    footer {
      text-align: center;
      padding: 15px;
      background: rgba(0,0,0,.8);
    }
  </style>
</head>
<body>

<header>
  <div class="left">
    <img src="https://i.imgur.com/8QfQFZf.png" alt="Founder">
    <h1>AIRO Tea Shop</h1>
  </div>
  <div>
    <button onclick="setLang('en')">EN</button>
    <button onclick="setLang('ru')">RU</button>
  </div>
</header>

<div class="filters">
  <button onclick="setFilter('all')">All</button>
  <button onclick="setFilter('china')">China</button>
  <button onclick="setFilter('japan')">Japan</button>
  <button onclick="setFilter('india')">India</button>
  <button onclick="setFilter('herbal')">Herbal</button>
</div>

<div class="container">
  <main class="products" id="products"></main>
  <aside class="cart">
    <h2 id="cartTitle">Cart</h2>
    <ul id="cartList"></ul>
    <h3 id="total">Total: 0 ₸</h3>
  </aside>
</div>

<section id="history">
  <h2>Our Story</h2>
  <img src="https://i.imgur.com/2nCt3Sbl.jpg" alt="Uncle Iroh" style="width:120px;border-radius:50%;float:left;margin-right:15px;">
  <p>
    I was born in Astana, lived in Aral and Uralsk, and moved to Almaty two years ago.
    From childhood I loved tea and was inspired by Uncle Iroh — wisdom, balance and calm.
    Like Iroh says: <em>"Tea is more than hot leaf juice — it is harmony."</em>
    AIRO Tea Shop was created to give high-quality and affordable tea for everyone.
  </p>
  <div style="clear:both"></div>
</section>

<section id="contacts">
  <h2>Contacts</h2>
  <p>📞 +7 776 9*** 416</p>
  <p>📍 Abaya 101, Almaty, Kazakhstan</p>
</section>

<footer>
  <p>Tea is harmony — AIRO</p>
</footer>

<script>
const productsData = [
  // CHINA
  {id:'c1',category:'china',en:'Long Jing',ru:'Лунцзин',price:5500,weight:'100g',descEn:'Dragon Well green tea',descRu:'Зелёный зелёный чай'},
  {id:'c2',category:'china',en:'Tie Guan Yin',ru:'Те Гуань Инь',price:5200,weight:'100g',descEn:'Floral oolong',descRu:'Цветочный улун'},
  {id:'c3',category:'china',en:'Da Hong Pao',ru:'Да Хун Пао',price:6800,weight:'100g',descEn:'Legendary oolong',descRu:'Легендарный улун'},
  {id:'c4',category:'china',en:'Pu Er Shu',ru:'Пуэр Шу',price:6000,weight:'100g',descEn:'Aged dark tea',descRu:'Выдержанный пуэр'},
  {id:'c5',category:'china',en:'Pu Er Sheng',ru:'Пуэр Шен',price:6300,weight:'100g',descEn:'Raw pu-erh',descRu:'Молодой пуэр'},

  // JAPAN
  {id:'j1',category:'japan',en:'Sencha',ru:'Сенча',price:4200,weight:'100g',descEn:'Japanese green tea',descRu:'Японский зелёный чай'},
  {id:'j2',category:'japan',en:'Matcha',ru:'Матча',price:7500,weight:'100g',descEn:'Stone-ground tea',descRu:'Порошковый чай'},
  {id:'j3',category:'japan',en:'Genmaicha',ru:'Генмайча',price:3900,weight:'100g',descEn:'Tea with roasted rice',descRu:'Чай с рисом'},
  {id:'j4',category:'japan',en:'Hojicha',ru:'Ходзича',price:3600,weight:'100g',descEn:'Roasted tea',descRu:'Обжаренный чай'},
  {id:'j5',category:'japan',en:'Gyokuro',ru:'Гёкуро',price:8200,weight:'100g',descEn:'Premium shaded tea',descRu:'Премиальный чай'},

  // INDIA
  {id:'i1',category:'india',en:'Assam',ru:'Ассам',price:3200,weight:'100g',descEn:'Strong black tea',descRu:'Крепкий чай'},
  {id:'i2',category:'india',en:'Darjeeling',ru:'Дарджилинг',price:4700,weight:'100g',descEn:'Tea champagne',descRu:'Чай-шампань'},
  {id:'i3',category:'india',en:'Nilgiri',ru:'Нилгири',price:3500,weight:'100g',descEn:'Aromatic black tea',descRu:'Ароматный чай'},
  {id:'i4',category:'india',en:'Masala Chai',ru:'Масала чай',price:3300,weight:'100g',descEn:'Spiced tea',descRu:'Чай со специями'},
  {id:'i5',category:'india',en:'Kangra',ru:'Кангра',price:4100,weight:'100g',descEn:'Light mountain tea',descRu:'Горный чай'},

  // HERBAL
  {id:'h1',category:'herbal',en:'Chamomile',ru:'Ромашка',price:2600,weight:'100g',descEn:'Calming tea',descRu:'Успокаивающий чай'},
  {id:'h2',category:'herbal',en:'Mint',ru:'Мята',price:2400,weight:'100g',descEn:'Refreshing tea',descRu:'Освежающий чай'},
  {id:'h3',category:'herbal',en:'Rosehip',ru:'Шиповник',price:2700,weight:'100g',descEn:'Vitamin rich',descRu:'Витаминный чай'},
  {id:'h4',category:'herbal',en:'Lemongrass',ru:'Лемонграсс',price:2900,weight:'100g',descEn:'Citrus aroma',descRu:'Цитрусовый аромат'},
  {id:'h5',category:'herbal',en:'Ginger Tea',ru:'Имбирный чай',price:3000,weight:'100g',descEn:'Warming tea',descRu:'Согревающий чай'}
];

let currentLang='en';
let currentFilter='all';
let cart=[];

function renderProducts(){
  const el=document.getElementById('products');
  el.innerHTML='';
  productsData.filter(p=>currentFilter==='all'||p.category===currentFilter)
    .forEach(p=>{
      const c=document.createElement('div');
      c.className='card';
      c.innerHTML=`<h3>${p[currentLang]}</h3><p>${currentLang==='en'?p.descEn:p.descRu}</p><p>${p.price} ₸ · ${p.weight}</p><div class='qty-controls'><button onclick="addToCart('${p.id}')">+</button><span id='q-${p.id}'>0</span><button onclick="removeQty('${p.id}')">-</button></div>`;
      el.appendChild(c);
    });
}

function addToCart(id){
  let f=cart.find(i=>i.id===id);
  f?f.qty++:cart.push({id,qty:1});
  document.getElementById('q-'+id).innerText=cart.find(i=>i.id===id).qty;
  renderCart();
}
function removeQty(id){
  let f=cart.find(i=>i.id===id);
  if(!f)return;
  f.qty--; if(f.qty<=0)cart=cart.filter(i=>i.id!==id);
  document.getElementById('q-'+id).innerText=f.qty>0?f.qty:0;
  renderCart();
}
function renderCart(){
  const ul=document.getElementById('cartList'); ul.innerHTML=''; let sum=0;
  cart.forEach(i=>{
    const p=productsData.find(x=>x.id===i.id);
    sum+=p.price*i.qty;
    ul.innerHTML+=`<li>${p[currentLang]} × ${i.qty}</li>`;
  });
  document.getElementById('total').innerText=`Total: ${sum} ₸`;
}
function setLang(l){currentLang=l;renderProducts();renderCart();}
function setFilter(f){currentFilter=f;renderProducts();}

renderProducts();
</script>

</body>
</html>
