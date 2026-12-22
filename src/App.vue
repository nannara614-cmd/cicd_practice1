<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
  <main>
    <!-- NAVBAR -->
    <nav class="navbar">
      <div class="logo">NAN<span>.</span></div>
      <div class="menu">
        <a href="#home">หน้าแรก</a>
        <a href="#about">เกี่ยวกับน่าน</a>
        <a href="#places">สถานที่ท่องเที่ยว</a>
      </div>
      <a href="#places" class="nav-btn">EXPLORE ↗</a>
    </nav>

    <!-- HERO -->
    <section class="hero" id="home">
      <div class="overlay"></div>

      <div class="hero-content">
        <p class="subtitle">DISCOVER THE BEAUTY OF NORTHERN THAILAND</p>
        <h1>WELCOME TO<br><span>NAN</span></h1>
        <h2>เมืองน่าน...มนต์เสน่ห์แห่งขุนเขา</h2>
        <p class="description">
          เปิดประสบการณ์การเดินทาง สัมผัสธรรมชาติ
          ทะเลหมอก และวัฒนธรรมอันงดงาม
        </p>
        <a href="#places" class="main-btn">ค้นพบเมืองน่าน <span>↗</span></a>
      </div>

      <div class="vertical-text">TRAVEL • NATURE • EXPERIENCE</div>
      <div class="hero-number">01 / 05</div>
      <div class="scroll">SCROLL TO EXPLORE ↓</div>
    </section>

    <!-- ABOUT -->
    <section class="about" id="about">
      <div class="about-left">
        <p class="gold">01 — ABOUT NAN</p>
        <h2>มากกว่าแค่<br>การเดินทาง</h2>
        <h3>คือความทรงจำที่ไม่มีวันลืม</h3>
      </div>

      <div class="about-right">
        <p>
          จังหวัดน่าน เมืองเล็ก ๆ ที่ซ่อนความงดงามไว้ท่ามกลาง
          หุบเขาและธรรมชาติอันอุดมสมบูรณ์
          เต็มไปด้วยเรื่องราวทางประวัติศาสตร์
          วัฒนธรรม และวิถีชีวิตที่เรียบง่าย
          รอให้ทุกคนได้ออกเดินทางมาสัมผัส
        </p>
        <div class="stats">
          <div><strong>100%</strong><span>ความประทับใจ</span></div>
          <div><strong>∞</strong><span>ความทรงจำ</span></div>
        </div>
      </div>
    </section>

    <!-- DESTINATIONS -->
    <section class="destinations" id="places">
      <div class="section-head">
        <div>
          <p class="gold">02 — DESTINATIONS</p>
          <h2>EXPLORE <span>NAN</span></h2>
          <p>สถานที่ที่คุณไม่ควรพลาด</p>
        </div>
        <div class="big-number">03</div>
      </div>

      <div class="destination-grid">

        <article class="destination-card card-one">
          <img
            src="https://images.unsplash.com/photo-1605640840605-14ac1855827b?w=1000"
            alt="วัดภูมินทร์"
          />
          <div class="card-overlay">
            <span>01 / CULTURE</span>
            <h3>วัดภูมินทร์</h3>
            <p>เสน่ห์แห่งศิลปะและวัฒนธรรมล้านนา</p>
            <a href="https://www.google.com/search?q=วัดภูมินทร์+น่าน" target="_blank">DISCOVER ↗</a>
          </div>
        </article>

        <article class="destination-card card-two">
          <img
            src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1000"
            alt="ดอยเสมอดาว"
          />
          <div class="card-overlay">
            <span>02 / NATURE</span>
            <h3>ดอยเสมอดาว</h3>
            <p>สัมผัสทะเลหมอกและดวงดาวบนท้องฟ้า</p>
            <a href="https://www.google.com/search?q=ดอยเสมอดาว+น่าน" target="_blank">DISCOVER ↗</a>
          </div>
        </article>

        <article class="destination-card card-three">
          <img
            src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1000"
            alt="บ่อเกลือ"
          />
          <div class="card-overlay">
            <span>03 / LIFESTYLE</span>
            <h3>บ่อเกลือ</h3>
            <p>เรียนรู้วิถีชีวิตท่ามกลางหุบเขา</p>
            <a href="https://www.google.com/search?q=บ่อเกลือ+น่าน" target="_blank">DISCOVER ↗</a>
          </div>
        </article>

      </div>
    </section>

    <!-- QUOTE -->
    <section class="quote">
      <p>THE WORLD IS BEAUTIFUL</p>
      <h2>ออกไปค้นหา<br><span>ความสุขของคุณ</span></h2>
      <div class="line"></div>
      <h3>น่าน...เมืองที่ทำให้เราอยากกลับมาอีกครั้ง</h3>
    </section>

    <!-- FOOTER -->
    <footer>
      <div class="footer-logo">NAN<span>.</span></div>
      <h2>THANK YOU FOR VISITING</h2>
      <p>จัดทำโดย ขวัญข้าว พงษ์ศิลา</p>
      <p>จังหวัดน่าน ประเทศไทย</p>
      <small>© 2026 NAN TRAVEL EXPERIENCE</small>
    </footer>
    <PlaceCard />
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700;800&family=Playfair+Display:wght@500;600;700;800&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  background: #101710;
  color: #fff;
  font-family: 'Kanit', sans-serif;
}

a {
  text-decoration: none;
  color: inherit;
}

/* NAVBAR */
.navbar {
  height: 85px;
  padding: 0 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #101710;
  position: sticky;
  top: 0;
  z-index: 100;
  border-bottom: 1px solid #ffffff12;
}

.logo, .footer-logo {
  font: 800 35px 'Playfair Display';
  letter-spacing: 4px;
}

.logo span, .footer-logo span {
  color: #d8b56a;
}

.menu {
  display: flex;
  gap: 40px;
}

.menu a {
  color: #aaa;
  transition: .3s;
}

.menu a:hover {
  color: #d8b56a;
}

.nav-btn {
  border: 1px solid #d8b56a;
  color: #d8b56a;
  padding: 10px 22px;
  letter-spacing: 2px;
  font-size: 12px;
}

/* HERO */
.hero {
  height: 90vh;
  min-height: 600px;
  position: relative;
  display: flex;
  align-items: center;
  padding: 0 12%;
  background: url('https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=2000')
    center/cover no-repeat;
  overflow: hidden;
}

.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    rgba(8,17,12,.95),
    rgba(8,17,12,.55),
    rgba(8,17,12,.1)
  );
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 750px;
  animation: appear 1.3s ease;
}

.subtitle, .gold {
  color: #d8b56a;
  letter-spacing: 4px;
  font-size: 12px;
}

.hero h1 {
  font: 800 clamp(70px, 12vw, 150px)/.95 'Playfair Display';
  margin: 25px 0;
  letter-spacing: 5px;
}

.hero h1 span {
  color: #d8b56a;
  text-shadow: 0 0 40px #d8b56a55;
}

.hero h2 {
  font-size: 26px;
  font-weight: 400;
  margin-bottom: 15px;
}

.description {
  color: #ccc;
  line-height: 2;
  max-width: 500px;
}

.main-btn {
  display: inline-block;
  margin-top: 35px;
  padding: 15px 30px;
  background: #d8b56a;
  color: #142015;
  font-weight: 600;
  transition: .4s;
}

.main-btn:hover {
  background: white;
  transform: translateY(-5px);
}

.main-btn span {
  margin-left: 20px;
}

.vertical-text {
  position: absolute;
  right: 35px;
  top: 40%;
  writing-mode: vertical-rl;
  letter-spacing: 5px;
  color: #ffffff88;
  font-size: 10px;
}

.hero-number {
  position: absolute;
  right: 9%;
  bottom: 50px;
  color: #d8b56a;
  letter-spacing: 4px;
}

.scroll {
  position: absolute;
  bottom: 50px;
  left: 12%;
  font-size: 10px;
  letter-spacing: 3px;
  color: #aaa;
}

/* ABOUT */
.about {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 100px;
  padding: 130px 12%;
  background: #f1eee4;
  color: #17251b;
}

.about h2 {
  font: 700 60px/1.2 'Playfair Display';
  margin: 25px 0;
}

.about h3 {
  color: #9d8047;
  font-weight: 400;
  font-size: 21px;
}

.about-right {
  padding-top: 35px;
}

.about-right > p {
  font-size: 17px;
  line-height: 2.2;
  color: #64645d;
}

.stats {
  display: flex;
  gap: 80px;
  margin-top: 40px;
}

.stats strong {
  display: block;
  font: 700 40px 'Playfair Display';
  color: #a58a50;
}

.stats span {
  font-size: 13px;
  color: #777;
}

/* DESTINATIONS */
.destinations {
  padding: 120px 9%;
  background: #101710;
}

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 55px;
}

.section-head h2 {
  font: 700 65px 'Playfair Display';
  margin: 15px 0;
}

.section-head h2 span {
  color: #d8b56a;
}

.section-head p:last-child {
  color: #999;
}

.big-number {
  font: 800 150px 'Playfair Display';
  color: #ffffff0b;
}

.destination-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.destination-card {
  height: 480px;
  position: relative;
  overflow: hidden;
  cursor: pointer;
}

.destination-card img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform .8s;
}

.destination-card:hover img {
  transform: scale(1.13);
}

.card-overlay {
  position: absolute;
  inset: 0;
  padding: 30px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  background: linear-gradient(transparent 15%, #07100bea);
}

.card-overlay span {
  color: #d8b56a;
  font-size: 11px;
  letter-spacing: 3px;
}

.card-overlay h3 {
  font-size: 32px;
  margin: 10px 0;
}

.card-overlay p {
  color: #ccc;
  font-size: 14px;
}

.card-overlay a {
  margin-top: 25px;
  color: #d8b56a;
  letter-spacing: 3px;
  font-size: 12px;
}

/* QUOTE */
.quote {
  text-align: center;
  padding: 130px 20px;
  background:
    linear-gradient(#07100bd9,#07100bd9),
    url('https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1800')
    center/cover fixed;
}

.quote > p {
  letter-spacing: 5px;
  color: #d8b56a;
  font-size: 12px;
}

.quote h2 {
  font: 700 65px/1.4 'Playfair Display';
  margin: 30px 0;
}

.quote h2 span {
  color: #d8b56a;
}

.line {
  width: 80px;
  height: 2px;
  background: #d8b56a;
  margin: 30px auto;
}

.quote h3 {
  font-weight: 300;
}

/* FOOTER */
footer {
  padding: 70px 20px;
  text-align: center;
  background: #080e09;
}

.footer-logo {
  color: #d8b56a;
  margin-bottom: 20px;
}

footer h2 {
  font: 600 25px 'Playfair Display';
  letter-spacing: 4px;
  margin-bottom: 25px;
}

footer p {
  color: #999;
  line-height: 2;
}

footer small {
  display: block;
  margin-top: 30px;
  color: #d8b56a;
  letter-spacing: 3px;
}

/* ANIMATION */
@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(40px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* MOBILE */
@media(max-width: 850px) {
  .menu {
    display: none;
  }

  .hero {
    padding: 0 7%;
  }

  .hero h1 {
    font-size: 75px;
  }

  .about {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 80px 8%;
  }

  .destination-grid {
    grid-template-columns: 1fr;
  }

  .section-head h2 {
    font-size: 40px;
  }

  .big-number {
    font-size: 80px;
  }

  .quote h2 {
    font-size: 40px;
  }

  .vertical-text {
    display: none;
  }
}
</style>
