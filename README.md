<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>aura — Gen Z streetwear</title>
<meta name="description" content="aura — fresh Gen Z streetwear. Limited drops, bold colors, sustainable choices."/>
<style>
  /* ====== Reset / Base ====== */
  :root{
    --bg:#0b0b0f;
    --card:#0f1116;
    --muted:#9aa0a6;
    --accent1: #7C5CFF;
    --accent2: #FF5CA8;
    --glass: rgba(255,255,255,0.04);
    --maxw:1200px;
    --radius:12px;
  }
  *{box-sizing:border-box}
  html,body{height:100%;}
  body{
    margin:0;
    font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    background: radial-gradient(1200px 600px at 10% 10%, rgba(124,92,255,0.08), transparent 8%),
                radial-gradient(900px 400px at 90% 90%, rgba(255,92,168,0.06), transparent 8%),
                var(--bg);
    color:#e9eef7;
    -webkit-font-smoothing:antialiased;
  }
  a{color:inherit;text-decoration:none}
  button{font:inherit}

  /* ====== Header ====== */
  header{
    position:sticky; top:0; z-index:40;
    backdrop-filter: blur(6px);
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.00));
    border-bottom: 1px solid rgba(255,255,255,0.03);
  }
  .nav{
    max-width:var(--maxw); margin:0 auto; padding:14px;
    display:flex; gap:18px; align-items:center; justify-content:space-between;
  }
  .brand{
    display:flex; gap:12px; align-items:center;
  }
  .logo{
    width:44px; height:44px; border-radius:10px;
    background: linear-gradient(135deg,var(--accent1),var(--accent2));
    display:flex; align-items:center; justify-content:center; font-weight:700; color:#061020; font-size:18px;
    box-shadow: 0 6px 22px rgba(124,92,255,0.12);
  }
  .nav-links{display:flex; gap:16px; align-items:center;}
  .nav-links a{padding:8px 10px; border-radius:8px; color:var(--muted); font-weight:600; font-size:14px;}
  .nav-links a:hover{color:#fff; background:rgba(255,255,255,0.02)}

  .cta{
    background:linear-gradient(90deg,var(--accent1),var(--accent2));
    padding:8px 12px; border-radius:10px; color:#061020; font-weight:700; box-shadow: 0 8px 30px rgba(124,92,255,0.12);
  }

  /* ====== Hero ====== */
  .hero{
    max-width:var(--maxw); margin:28px auto; padding:36px; border-radius:16px;
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    display:grid; grid-template-columns: 1fr 420px; gap:28px; align-items:center;
  }
  .hero-left h1{font-size:44px; line-height:1.02; margin:0 0 8px;}
  .hero-left p{margin:0 0 18px; color:var(--muted); max-width:56ch;}
  .hero-actions{display:flex; gap:12px;}
  .btn{padding:12px 16px; border-radius:12px; border:0; cursor:pointer; font-weight:700}
  .btn-primary{background:linear-gradient(90deg,var(--accent1),var(--accent2)); color:#061020}
  .btn-outline{background:transparent; border:1px solid rgba(255,255,255,0.06); color:var(--muted)}

  .hero-right{
    background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.00));
    border-radius:12px; padding:18px; text-align:center;
  }
  .hero-card{
    height:300px; border-radius:10px; overflow:hidden; display:flex; align-items:end; justify-content:center;
    background-size:cover; background-position:center;
    box-shadow: 0 20px 60px rgba(16,16,24,0.5);
  }
  .tagline{font-size:13px; color:var(--muted); margin-top:12px;}

  /* ====== Shop grid ====== */
  .section{max-width:var(--maxw); margin:28px auto; padding:0 18px;}
  .section h2{margin:6px 0 14px;}
  .filters{display:flex; gap:12px; margin-bottom:14px; flex-wrap:wrap;}
  .chip{padding:8px 10px; border-radius:999px; background:var(--glass); color:var(--muted); font-weight:700; font-size:13px; cursor:pointer}
  .grid{display:grid; grid-template-columns:repeat(auto-fill, minmax(210px,1fr)); gap:16px;}

  .card{
    background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
    border-radius:12px; padding:12px; overflow:hidden; border:1px solid rgba(255,255,255,0.03);
  }
  .card .img{height:260px; border-radius:10px; background-size:cover; background-position:center; margin-bottom:10px;}
  .card .title{font-weight:700; margin-bottom:6px;}
  .card .meta{color:var(--muted); font-size:13px; margin-bottom:10px;}
  .price{font-weight:800}

  .card-actions{display:flex; gap:8px; align-items:center; justify-content:space-between}

  /* ====== Cart button ====== */
  .cart-btn{position:fixed; right:18px; bottom:18px; z-index:60; background:linear-gradient(90deg,var(--accent1),var(--accent2)); border-radius:999px; padding:14px 16px; display:flex; gap:10px; align-items:center; box-shadow:0 16px 40px rgba(124,92,255,0.12); cursor:pointer}
  .cart-count{background:#061020; color:#fff; padding:6px 8px; border-radius:999px; font-weight:800}

  /* ====== Modal / cart ====== */
  .overlay{position:fixed; inset:0; background:rgba(2,6,15,0.6); display:none; align-items:center; justify-content:center; z-index:80}
  .cart-panel{width:95%; max-width:760px; background:linear-gradient(180deg,#07101a, #0c1217); border-radius:14px; padding:18px; box-shadow:0 30px 80px rgba(2,6,15,0.7)}
  .cart-item{display:flex; gap:12px; align-items:center; padding:10px 0; border-bottom:1px solid rgba(255,255,255,0.03)}
  .cart-item img{width:68px; height:68px; object-fit:cover; border-radius:8px}
  .muted{color:var(--muted)}

  /* ====== Footer ====== */
  footer{max-width:var(--maxw); margin:40px auto; padding:18px; color:var(--muted); font-size:14px; text-align:center}

  /* ====== Responsive ====== */
  @media (max-width:880px){
    .hero{grid-template-columns:1fr; padding:22px}
    .hero-right{order:-1}
    .hero-left h1{font-size:32px}
    .hero-card{height:220px}
  }
</style>
</head>
<body>

<header>
  <nav class="nav">
    <div class="brand">
      <div class="logo">aura</div>
      <div>
        <div style="font-weight:800">aura</div>
        <div style="font-size:12px;color:var(--muted)">Gen‑Z streetwear • Limited drops</div>
      </div>
    </div>

    <div class="nav-links" aria-hidden>
      <a href="#shop">Shop</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
      <a class="cta" href="#shop">Shop drop</a>
    </div>
  </nav>
</header>

<main>
  <!-- HERO -->
  <section class="hero" role="region" aria-label="hero">
    <div class="hero-left">
      <h1>Vivid drops. Bold fits. <br><span style="background: linear-gradient(90deg,var(--accent1),var(--accent2)); -webkit-background-clip:text; color:transparent;">AURA</span></h1>
      <p>Streetwear for the fast-moving generation — colorful, comfortable, and designed for sharing. Limited runs, eco-conscious materials, and a vibe that pops in portrait mode.</p>
      <div class="hero-actions">
        <button class="btn btn-primary" onclick="scrollToShop()">Shop new drop</button>
        <button class="btn btn-outline" onclick="openAbout()">Our story</button>
      </div>
      <div class="tagline">Free shipping over $75 • New drop every 2 weeks</div>
    </div>
    <div class="hero-right">
      <div class="hero-card" id="heroImage" style="background-image: url('https://via.placeholder.com/800x600/7C5CFF/061020?text=AURA+DROP')">
      </div>
      <div style="display:flex; gap:12px; justify-content:center; margin-top:12px;">
        <img src="https://via.placeholder.com/120x120/FF5CA8/061020?text=A" alt="a" style="width:88px;height:88px;border-radius:8px;object-fit:cover" />
        <img src="https://via.placeholder.com/120x120/7C5CFF/061020?text=U" alt="u" style="width:88px;height:88px;border-radius:8px;object-fit:cover" />
        <img src="https://via.placeholder.com/120x120/2ED3FF/061020?text=R" alt="r" style="width:88px;height:88px;border-radius:8px;object-fit:cover" />
      </div>
    </div>
  </section>

  <!-- SHOP -->
  <section id="shop" class="section">
    <h2>New drop</h2>
    <div class="filters">
      <div class="chip" onclick="filterCategory('all')">All</div>
      <div class="chip" onclick="filterCategory('tops')">Tops</div>
      <div class="chip" onclick="filterCategory('hoodies')">Hoodies</div>
      <div class="chip" onclick="filterCategory('accessories')">Accessories</div>
    </div>

    <div class="grid" id="productsGrid">
      <!-- product cards injected by JS -->
    </div>
  </section>

  <!-- ABOUT -->
  <section id="about" class="section">
    <h2>About aura</h2>
    <p style="color:var(--muted); max-width:70ch">
      aura is a Gen‑Z streetwear label built for content-first wardrobes. We care about fit, sustainable fabrics, and electric colorways.
      Each collection is limited to keep pieces exclusive — drop info and restocks announced on our socials.
    </p>
  </section>

  <!-- CONTACT -->
  <section id="contact" class="section">
    <h2>Contact</h2>
    <p class="muted">Questions? Collabs? Send us a DM on Instagram @aura or email hello@aura.store</p>
    <form onsubmit="event.preventDefault(); alert('Thanks! We will be in touch.');" style="margin-top:12px; max-width:560px;">
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <input placeholder="Your name" required style="flex:1;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit">
        <input placeholder="Email" type="email" required style="flex:1;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit">
      </div>
      <textarea placeholder="Message" required style="width:100%;margin-top:8px;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit"></textarea>
      <div style="margin-top:8px">
        <button class="btn btn-primary" type="submit">Send message</button>
      </div>
    </form>
  </section>

</main>

<!-- CART BUTTON -->
<div role="button" aria-label="Open cart" class="cart-btn" onclick="openCart()">
  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" style="filter:drop-shadow(0 6px 14px rgba(12,12,20,0.4))"><path d="M7 4h-2l-1 2" stroke="#061020" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
  <div style="font-weight:800">Cart</div>
  <div class="cart-count" id="cartCount">0</div>
</div>

<!-- CART OVERLAY -->
<div class="overlay" id="overlay" aria-hidden="true">
  <div class="cart-panel" role="dialog" aria-modal="true" aria-label="Cart">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
      <h3 style="margin:0">Your Cart</h3>
      <div style="display:flex; gap:8px; align-items:center;">
        <div id="cartTotalSmall" class="muted">$0.00</div>
        <button class="btn btn-outline" onclick="closeCart()">Close</button>
      </div>
    </div>

    <div id="cartItems" style="max-height:360px; overflow:auto; padding-right:6px;"></div>

    <div style="display:flex; justify-content:space-between; align-items:center; margin-top:12px;">
      <div class="muted">Subtotal</div>
      <div style="font-weight:900" id="cartSubtotal">$0.00</div>
    </div>

    <div style="margin-top:12px; display:flex; gap:8px; justify-content:flex-end;">
      <button class="btn btn-outline" onclick="clearCart()">Clear</button>
      <button class="btn btn-primary" onclick="proceedCheckout()">Checkout</button>
    </div>
  </div>
</div>

<footer>
  © <span id="year"></span> aura — Built for the scroll generation. Follow us @aura
</footer>

<script>
/* ========== Sample product data. Replace with your real products/images ========== */
const PRODUCTS = [
  { id: 'a1', title:'Nebula Hoodie', category:'hoodies', price:72, img:'https://via.placeholder.com/800x800/7C5CFF/061020?text=Nebula+Hoodie', sizes:['S','M','L','XL'], desc:'Oversized hoodie with brushed fleece.'},
  { id: 'a2', title:'Chromatic Tee', category:'tops', price:28, img:'https://via.placeholder.com/800x800/FF5CA8/061020?text=Chromatic+Tee', sizes:['XS','S','M','L'], desc:'Soft ring-spun cotton tee.'},
  { id: 'a3', title:'Aura Beanie', category:'accessories', price:18, img:'https://via.placeholder.com/800x800/2ED3FF/061020?text=Aura+Beanie', sizes:['One Size'], desc:'Slouch beanie, knit from recycled yarn.'},
  { id: 'a4', title:'Gradient Windbreaker', category:'tops', price:89, img:'https://via.placeholder.com/800x800/FFB86B/061020?text=Windbreaker', sizes:['S','M','L'], desc:'Lightweight windbreaker with bold gradient.'},
  { id: 'a5', title:'Core Sweatpants', category:'hoodies', price:56, img:'https://via.placeholder.com/800x800/9AFFC9/061020?text=Core+Sweatpants', sizes:['S','M','L','XL'], desc:'Comfy tapered sweatpants.'}
];

/* ========== Cart logic (localStorage) ========== */
let CART = JSON.parse(localStorage.getItem('aura_cart') || '{}');

function saveCart(){ localStorage.setItem('aura_cart', JSON.stringify(CART)); renderCartCount(); renderCartPanel(); }

function addToCart(productId, size='M'){
  const key = productId + '::' + size;
  if(CART[key]) CART[key].qty += 1;
  else {
    const p = PRODUCTS.find(x=>x.id===productId);
    CART[key] = { id:productId, size, qty:1, title:p.title, price:p.price, img:p.img };
  }
  saveCart();
  flashCart();
}

function removeFromCart(key){
  delete CART[key];
  saveCart();
}

function changeQty(key, delta){
  if(!CART[key]) return;
  CART[key].qty = Math.max(0, CART[key].qty + delta);
  if(CART[key].qty === 0) delete CART[key];
  saveCart();
}

function clearCart(){ CART={}; saveCart(); }

/* ========== UI rendering ========== */
function renderProducts(list = PRODUCTS){
  const grid = document.getElementById('productsGrid');
  grid.innerHTML = '';
  list.forEach(p=>{
    const card = document.createElement('div'); card.className='card';
    card.innerHTML = `
      <div class="img" style="background-image:url('${p.img}')"></div>
      <div class="title">${p.title}</div>
      <div class="meta">${p.desc}</div>
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <div>
          <div class="price">$${p.price.toFixed(2)}</div>
          <div class="muted" style="font-size:12px">Category: ${p.category}</div>
        </div>
        <div style="display:flex; flex-direction:column; gap:8px; align-items:flex-end;">
          <select id="size_${p.id}" style="padding:6px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.04);color:inherit">
            ${p.sizes.map(s=>`<option>${s}</option>`).join('')}
          </select>
          <div style="display:flex; gap:8px;">
            <button class="btn btn-outline" onclick="quickView('${p.id}')">View</button>
            <button class="btn btn-primary" onclick="addToCart('${p.id}', document.getElementById('size_${p.id}').value)">Add</button>
          </div>
        </div>
      </div>
    `;
    grid.appendChild(card);
  });
}

function renderCartCount(){
  const countElem = document.getElementById('cartCount');
  const qty = Object.values(CART).reduce((s,i)=>s+i.qty,0);
  countElem.textContent = qty;
}

function renderCartPanel(){
  const cont = document.getElementById('cartItems');
  cont.innerHTML = '';
  let subtotal = 0;
  Object.entries(CART).forEach(([key,item])=>{
    subtotal += item.qty * item.price;
    const div = document.createElement('div'); div.className='cart-item';
    div.innerHTML = `
      <img src="${item.img}" alt="${item.title}">
      <div style="flex:1">
        <div style="font-weight:800">${item.title} <span class="muted" style="font-weight:600">· ${item.size}</span></div>
        <div class="muted">$${item.price.toFixed(2)} • Qty: ${item.qty}</div>
      </div>
      <div style="display:flex; flex-direction:column; gap:6px; align-items:flex-end">
        <div style="font-weight:800">$${(item.price*item.qty).toFixed(2)}</div>
        <div style="display:flex; gap:6px;">
          <button class="btn btn-outline" onclick='changeQty("${key}", -1)'>-</button>
          <button class="btn btn-outline" onclick='changeQty("${key}", 1)'>+</button>
          <button class="btn btn-outline" onclick='removeFromCart("${key}")'>Remove</button>
        </div>
      </div>
    `;
    cont.appendChild(div);
  });

  document.getElementById('cartSubtotal').textContent = `$${subtotal.toFixed(2)}`;
  document.getElementById('cartTotalSmall').textContent = `$${subtotal.toFixed(2)}`;
}

/* ========== Simple interactions ========== */
function openCart(){ document.getElementById('overlay').style.display='flex'; document.getElementById('overlay').setAttribute('aria-hidden','false'); }
function closeCart(){ document.getElementById('overlay').style.display='none'; document.getElementById('overlay').setAttribute('aria-hidden','true'); }

function flashCart(){
  const btn = document.querySelector('.cart-btn');
  btn.animate([{ transform: 'translateY(0)' },{ transform:'translateY(-8px)' },{ transform: 'translateY(0)' }], { duration:350 });
}

function proceedCheckout(){
  if(Object.keys(CART).length===0){ alert('Your cart is empty!'); return; }
  const name = prompt('Enter full name for checkout (demo):');
  if(!name) return;
  alert('Thanks, ' + name + '! This is a demo checkout. Connect Stripe or Shopify to accept payments.');
  clearCart();
}

/* ========== Filters & quickview ========== */
function filterCategory(cat){
  if(cat==='all') renderProducts(PRODUCTS);
  else renderProducts(PRODUCTS.filter(p=>p.category===cat));
  window.scrollTo({top: document.getElementById('shop').offsetTop - 80, behavior:'smooth'});
}

function quickView(id){
  const p = PRODUCTS.find(x=>x.id===id);
  if(!p) return;
  const html = `
    <div style="max-width:900px; display:grid; grid-template-columns:1fr 1fr; gap:18px;">
      <div style="border-radius:12px; overflow:hidden; background-image:url('${p.img}'); background-size:cover; background-position:center; height:340px"></div>
      <div>
        <h3 style="margin-top:0">${p.title}</h3>
        <div class="muted">$${p.price.toFixed(2)}</div>
        <p class="muted">${p.desc}</p>
        <div style="margin-top:12px; display:flex; gap:8px; align-items:center;">
          <select id="qSize" style="padding:8px;border-radius:8px;background:transparent;border:1px solid rgba(255,255,255,0.04);color:inherit">
            ${p.sizes.map(s=>`<option>${s}</option>`).join('')}
          </select>
          <button class="btn btn-primary" onclick="addToCart('${p.id}', document.getElementById('qSize').value); closeModalCustom()">Add to cart</button>
        </div>
      </div>
    </div>
  `;
  showModal(html);
}

/* ====== Tiny modal utility for quickView ====== */
function showModal(html){
  const overlay = document.createElement('div');
  overlay.style.position='fixed'; overlay.style.inset=0; overlay.style.background='rgba(2,6,15,0.7)'; overlay.style.display='flex';
  overlay.style.alignItems='center'; overlay.style.justifyContent='center'; overlay.style.zIndex=120;
  const panel = document.createElement('div'); panel.style.background='linear-gradient(180deg,#07101a,#0c1217)'; panel.style.padding='18px'; panel.style.borderRadius='12px'; panel.style.maxWidth='96%';
  panel.innerHTML = html + '<div style="text-align:right;margin-top:12px"><button class="btn btn-outline" onclick="closeModalCustom()">Close</button></div>';
  overlay.appendChild(panel);
  overlay.id = 'customModal';
  document.body.appendChild(overlay);
}

function closeModalCustom(){ const m = document.getElementById('customModal'); if(m) m.remove(); }

/* ====== Misc ====== */
function scrollToShop(){ document.getElementById('shop').scrollIntoView({behavior:'smooth', block:'start'}); }
function openAbout(){ document.getElementById('about').scrollIntoView({behavior:'smooth', block:'center'}); }

document.getElementById('year').textContent = new Date().getFullYear();

/* Initialize UI */
renderProducts();
renderCartCount();
renderCartPanel();
</script>

</body>
</html>
