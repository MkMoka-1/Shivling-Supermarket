[index.html](https://github.com/user-attachments/files/36753749/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Shivling Supermarket - Quality groceries, household essentials and everyday shopping made easy.">
  <title>Shivling Supermarket</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Header -->
  <header class="site-header">
    <a href="#home" class="logo">
      <span class="logo-mark">S</span>
      <span class="tcolour">Shivling <strong>Supermarket</strong></span>
    </a>
    <nav aria-label="Primary">
      <ul class="nav-list">
        <li><a href="#home">Home</a></li>
        <li><a href="#shop">Shop</a></li>
        <li><a href="#offers">Offers</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero + Background Image Wrapper -->
  <div class="image">
    <section class="hero" id="home">
      <div class="hero-content">
        <div class="hero-badge">Fresh every day • Friendly service • Great value</div>
        <p class="eyebrow">YOUR EVERYDAY SHOPPING PARTNER</p>
        <h1>Good food.<br><em>Good prices.</em><br>Good living.</h1>
        <p class="hero-text">
          Everything you need for your home, your family and your everyday life — carefully selected and ready for you.
        </p>

        <!-- Search Bar (Left-aligned, stretches to center) -->
        <form action="#shop" method="get" class="search-container" id="searchForm">
          <input type="search" id="searchInput" name="search" placeholder="Search milk, bread, rice, soap..." autocomplete="off" aria-label="Search products">
          <button type="submit">Search</button>
        </form>

        <div class="hero-actions">
          <a href="#shop" class="btn primary">Shop essentials <span>→</span></a>
          <a href="#offers" class="btn ghost">View today's offers</a>
        </div>

        <div class="trust-row">
          <div><strong>01</strong><span>Quality<br>products</span></div>
          <div><strong>02</strong><span>Fair<br>prices</span></div>
          <div><strong>03</strong><span>Friendly<br>service</span></div>
        </div>
      </div>
    </section>
  </div>

  <!-- Highlight Strip -->
  <section class="strip">
    <div><span>✦</span> Fresh groceries</div>
    <div><span>✦</span> Household essentials</div>
    <div><span>✦</span> Personal care</div>
    <div><span>✦</span> Snacks &amp; beverages</div>
    <div><span>✦</span> Everyday value</div>
  </section>

  <!-- Shop Section -->
  <section class="section" id="shop">
    <div class="section-head">
      <div>
        <p class="eyebrow">SHOP OUR RANGE</p>
        <h2>Everything in one place.</h2>
      </div>
      <div class="category-tabs" id="categoryTabs">
        <button class="active" data-category="all">All</button>
        <button data-category="fresh">Fresh</button>
        <button data-category="grocery">Grocery</button>
        <button data-category="home">Home</button>
        <button data-category="care">Care</button>
      </div>
    </div>

    <div class="product-grid" id="productGrid"></div>
    <div class="empty" id="emptyState" style="display: none;">No products found. Try another search.</div>
  </section>

  <!-- Weekly Offers Section -->
  <section class="offer-section" id="offers">
    <div class="offer-inner">
      <div class="offer-copy">
        <p class="eyebrow">WEEKLY VALUE</p>
        <h2>More in your basket.<br><em>Less on your bill.</em></h2>
        <p>Look out for rotating promotions across groceries, fresh produce, household items and more.</p>
        <a href="#shop" class="btn light">Explore products →</a>
      </div>
      <div class="offer-stamp">VALUE<br><span>WEEK</span></div>
      <div class="offer-list">
        <div><b>01</b><span><strong>Bundle &amp; save</strong><small>Mix everyday essentials and save on family packs.</small></span></div>
        <div><b>02</b><span><strong>Fresh picks</strong><small>Farm-fresh fruits, vegetables, and dairy restocked daily.</small></span></div>
        <div><b>03</b><span><strong>Family value</strong><small>Honest everyday pricing across 1,000+ household staples.</small></span></div>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section class="section about-section" id="about">
    <div class="about-grid">
      <div>
        <p class="eyebrow">ABOUT SHIVLING SUPERMARKET</p>
        <h2>Your trusted neighborhood store.</h2>
        <p class="section-lead">
          At Shivling Supermarket, we believe daily shopping should be fast, welcoming, and affordable. From early-morning fresh bread and farm produce to pantry staples and household supplies, our aisles are stocked with brands your family relies on.
        </p>
        <div class="about-stats">
          <div><strong>100%</strong><span>Daily fresh restocks</span></div>
          <div><strong>1,500+</strong><span>Everyday essentials</span></div>
          <div><strong>7 Days</strong><span>Open all week</span></div>
        </div>
      </div>
      <div class="about-card">
        <h3>Why shoppers choose us</h3>
        <ul>
          <li><strong>Clean, organized aisles</strong> — Find what you need in minutes without the hassle.</li>
          <li><strong>Strict freshness checks</strong> — Produce, dairy, and bakery items checked every morning.</li>
          <li><strong>Transparent pricing</strong> — Clear shelf labels and genuine weekly discounts.</li>
          <li><strong>Helpful staff</strong> — Friendly team ready to assist with heavy bags or bulk orders.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Services Section -->
  <section class="section services-section" id="services">
    <div class="section-head">
      <div>
        <p class="eyebrow">OUR SERVICES</p>
        <h2>Designed to make shopping easy.</h2>
      </div>
    </div>
    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">🛒</div>
        <h3>In-Store Express Shopping</h3>
        <p>Wide aisles, clear signage, and fast checkout counters so you get in and out quickly.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">📦</div>
        <h3>Monthly Family &amp; Bulk Orders</h3>
        <p>Send us your monthly grocery list on WhatsApp or phone and we'll pack it ready for pickup.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">🚚</div>
        <h3>Local Home Delivery</h3>
        <p>Coming Soon.<br>Same-day doorstep delivery for nearby neighborhoods on everyday grocery orders.</p>
      </div>
      <div class="service-card">
        <div class="service-icon">💳</div>
        <h3>Flexible Payments</h3>
        <p>Pay seamlessly with mobile money, debit/credit cards, or cash at every counter.</p>
      </div>
    </div>
  </section>

  <!-- Contact & Footer -->
  <footer class="contact-footer" id="contact">
    <div class="footer-grid">
      <div>
        <a href="#home" class="logo footer-logo">
          <span class="logo-mark">S</span>
          <span>Shivling <strong>Supermarket</strong></span>
        </a>
        <p class="footer-desc">Quality groceries, fresh produce, and household essentials — all under one roof.</p>
      </div>
      <div>
        <h4>Opening Hours</h4>
        <p>Monday – Saturday: 7:45 AM – 9:30 PM</p>
        <p>Sunday &amp; Holidays: 8:00 AM – 7:30 PM</p>
      </div>
      <div>
        <h4>Visit &amp; Order</h4>
        <p>Main Market Road,Homa Bay Town Center</p>
        <p>Phone / WhatsApp: +254 715 815 77</p>
        <p>Email:shivlingsupermarketltd@gmail.com</p>
        <div class="socials">
            <a href="https://www.facebook.com/shivlingsupermarket/">Facebook</a>
            <br>
            <a href="https://www.instagram.com/shivling_supermarket/">Instagram</a>
        </div>
    
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2026 Shivling Supermarket. All rights reserved.</p>
    </div>
  </footer>

  <!-- Interactive Product Filter & Search Script -->
  <script>
    const products = [
      { name: "Farm Fresh Whole Milk (1L)", category: "fresh", tag: "Daily Fresh", desc: "Pasteurized full-cream milk delivered every morning.", icon: "🥛" },
      { name: "Artisan Brown & White Bread", category: "fresh", tag: "Bakery", desc: "Soft, freshly baked loaves from our morning oven.", icon: "🍞" },
      { name: "Crisp Tomatoes & Onions Pack", category: "fresh", tag: "Produce", desc: "Hand-picked farm vegetables weighed fresh.", icon: "🍅" },
      { name: "Long-Grain Basmati Rice (5kg)", category: "grocery", tag: "Pantry Staple", desc: "Aromatic aged rice ideal for everyday family meals.", icon: "🍚" },
      { name: "Pure Sunflower Cooking Oil (2L)", category: "grocery", tag: "Value Pack", desc: "Light, cholesterol-free cooking oil for daily use.", icon: "🌻" },
      { name: "Fortified Maize & Wheat Flour", category: "grocery", tag: "Bestseller", desc: "Finely milled flour for soft chapatis and ugali.", icon: "🌾" },
      { name: "Multi-Purpose Dish & Surface Soap", category: "home", tag: "Home Care", desc: "Tough on grease, gentle on hands with fresh lemon scent.", icon: "🫧" },
      { name: "Soft 2-Ply Tissue & Kitchen Towels", category: "home", tag: "Family Bundle", desc: "Absorbent, durable rolls in an economical multipack.", icon: "🧻" },
      { name: "Herbal Bath & Hand Soap (4-Pack)", category: "care", tag: "Personal Care", desc: "Moisturizing cleansing bars for the whole family.", icon: "🧼" }
    ];

    const grid = document.getElementById("productGrid");
    const emptyState = document.getElementById("emptyState");
    const tabs = document.querySelectorAll("#categoryTabs button");
    const searchInput = document.getElementById("searchInput");
    const searchForm = document.getElementById("searchForm");

    let activeCategory = "all";

    function renderProducts() {
      const query = searchInput.value.trim().toLowerCase();
      const filtered = products.filter(item => )}
