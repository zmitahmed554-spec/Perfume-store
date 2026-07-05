<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>لمسة عطر | عطور فاخرة</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&family=Markazi+Text:wght@500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --sky:#4FB8E8;
    --sky-deep:#1C6E96;
    --sky-pale:#EAF6FC;
    --gold:#C9A227;
    --gold-light:#F0D999;
    --cream:#FDFAF2;
    --ink:#1C1C1C;
    --wa:#25D366;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Tajawal', sans-serif;
    background:var(--cream);
    color:var(--ink);
    overflow-x:hidden;
  }
  h1,h2,h3{font-family:'Markazi Text','Tajawal', serif;}

  .topbar{
    background:var(--sky-deep);
    color:var(--gold-light);
    font-size:.78rem;
    text-align:center;
    padding:7px 10px;
    letter-spacing:.4px;
  }

  header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:18px 6%;
    background:var(--sky-deep);
  }
  .logo{display:flex; align-items:center; gap:10px; color:var(--cream);}
  .logo svg{width:34px; height:34px;}
  .logo span{font-family:'Markazi Text', serif; font-size:1.8rem; font-weight:700; color:var(--gold-light);}
  nav a{
    color:var(--cream);
    text-decoration:none;
    margin-inline-start:26px;
    font-size:.95rem;
    font-weight:500;
    transition:color .2s;
  }
  nav a:hover{color:var(--gold);}

  /* ===== HERO ===== */
  .hero{
    position:relative;
    min-height:600px;
    display:flex;
    align-items:center;
    background-image:
      linear-gradient(120deg, rgba(28,110,150,.88) 0%, rgba(79,184,232,.72) 55%, rgba(201,162,39,.35) 100%),
      url('https://images.unsplash.com/photo-1591348445781-44d8a4380d39?fm=jpg&q=80&w=2000&auto=format&fit=crop');
    background-size:cover;
    background-position:center;
    color:#fff;
    padding:60px 6%;
  }
  .hero-inner{max-width:600px;}
  .hero .eyebrow{
    color:var(--gold-light);
    letter-spacing:3px;
    font-size:.8rem;
    font-weight:700;
    margin-bottom:14px;
    text-shadow:0 1px 8px rgba(0,0,0,.3);
  }
  .hero h1{
    font-size:3.5rem;
    line-height:1.15;
    font-weight:700;
    margin-bottom:18px;
    text-shadow:0 4px 20px rgba(0,0,0,.35);
  }
  .hero h1 em{font-style:normal; color:var(--gold-light);}
  .hero p{
    font-size:1.08rem;
    color:#f2f8fb;
    max-width:480px;
    margin-bottom:34px;
    line-height:1.8;
    text-shadow:0 2px 10px rgba(0,0,0,.3);
  }
  .hero-btns{display:flex; gap:14px; flex-wrap:wrap;}
  .btn{
    display:inline-flex; align-items:center; gap:8px;
    padding:14px 26px; border-radius:8px;
    font-weight:700; font-size:.95rem;
    text-decoration:none; border:none; cursor:pointer;
    transition:transform .15s, box-shadow .15s;
  }
  .btn:hover{transform:translateY(-2px);}
  .btn-gold{
    background:linear-gradient(135deg, var(--gold-light), var(--gold));
    color:#2b2205;
    box-shadow:0 8px 22px rgba(201,162,39,.4);
  }
  .btn-outline{
    background:rgba(255,255,255,.1);
    border:1px solid rgba(255,255,255,.6);
    color:#fff;
  }

  /* ===== Trust strip ===== */
  .trust{
    display:flex; justify-content:center; flex-wrap:wrap; gap:40px;
    background:var(--sky-pale);
    padding:24px 6%;
    border-bottom:1px solid #d7ecf6;
  }
  .trust-item{display:flex; align-items:center; gap:10px; font-size:.9rem; font-weight:500; color:#3a3a3a;}
  .trust-item svg{width:22px; height:22px; stroke:var(--sky-deep); color:var(--sky-deep);}

  /* ===== Section title ===== */
  .section-title{text-align:center; padding:60px 6% 10px;}
  .section-title .eyebrow{color:var(--gold);}
  .section-title .eyebrow{font-weight:700; letter-spacing:3px; font-size:.78rem;}
  .section-title h2{font-size:2.4rem; margin-top:8px; color:var(--sky-deep);}

  /* ===== Products ===== */
  .products{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(250px, 1fr));
    gap:26px;
    padding:30px 6% 70px;
    max-width:1300px;
    margin:0 auto;
  }
  .card{
    background:#fff;
    border-radius:14px;
    overflow:hidden;
    box-shadow:0 6px 20px rgba(28,110,150,.1);
    transition:transform .2s, box-shadow .2s;
    display:flex;
    flex-direction:column;
  }
  .card:hover{transform:translateY(-6px); box-shadow:0 16px 34px rgba(28,110,150,.2);}
  .card-img{
    height:210px;
    background-size:cover;
    background-position:center;
    position:relative;
  }
  .badge{
    position:absolute; top:12px; right:12px;
    background:var(--gold); color:#2b2205;
    font-size:.72rem; font-weight:700;
    padding:4px 10px; border-radius:999px;
  }
  .card-body{padding:18px 18px 20px; flex:1; display:flex; flex-direction:column;}
  .card-body h3{font-size:1.3rem; color:var(--sky-deep); margin-bottom:14px;}

  /*
    ================================================================
    كيفية إضافة السعر لأي منتج:
    انسخ السطر التالي والصقه داخل ".card-body" بعد وسم <h3> مباشرة،
    ثم غيّر الرقم 2000 بالسعر الذي تريده:

    <div class="price">2000<span>دج</span></div>

    مثال كامل بعد الإضافة:
    <div class="card-body">
      <h3>عطر أزرق منعش</h3>
      <div class="price">2000<span>دج</span></div>
      <div class="price-row">
        <a class="order-btn" href="https://wa.me/213552104593" target="_blank" rel="noopener">اطلب الآن</a>
      </div>
    </div>
    ================================================================
  */
  .price{font-size:1.3rem; font-weight:900; color:var(--sky-deep); margin-bottom:12px;}
  .price span{font-size:.8rem; color:#999; font-weight:400; margin-inline-start:4px;}
  .price-row{display:flex; align-items:center; justify-content:flex-end; margin-top:auto;}
  .order-btn{
    background:var(--wa); color:#fff; border:none;
    padding:10px 18px; border-radius:8px;
    font-weight:700; font-size:.85rem;
    display:flex; align-items:center; gap:6px;
    cursor:pointer; text-decoration:none;
    transition:filter .15s;
    width:100%;
    justify-content:center;
  }
  .order-btn:hover{filter:brightness(1.08);}

  /* ===== How to order ===== */
  .how{
    position:relative;
    color:#fff;
    padding:80px 6%;
    background:linear-gradient(135deg, var(--sky-deep), var(--sky) 60%, var(--gold) 130%);
  }
  .how .section-title h2{color:#fff;}
  .how .section-title .eyebrow{color:#fff2cc;}
  .steps{
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(220px,1fr));
    gap:30px;
    max-width:1100px;
    margin:40px auto 0;
  }
  .step{text-align:center; padding:0 10px;}
  .step .num{
    width:46px; height:46px; border-radius:50%;
    border:2px solid var(--gold-light); color:#fff;
    display:flex; align-items:center; justify-content:center;
    font-weight:900; margin:0 auto 14px;
    font-family:'Markazi Text', serif; font-size:1.4rem;
    background:rgba(0,0,0,.12);
  }
  .step h4{margin-bottom:8px; color:#fff; font-size:1.05rem;}
  .step p{font-size:.85rem; color:#eaf5fb; line-height:1.7;}

  /* ===== Footer ===== */
  footer{
    background:var(--sky-deep);
    color:#bfe3f2;
    padding:50px 6% 26px;
    text-align:center;
  }
  footer .logo{justify-content:center; margin-bottom:18px;}
  .socials{display:flex; justify-content:center; gap:16px; margin:18px 0 26px;}
  .socials a{
    width:42px; height:42px; border-radius:50%;
    background:rgba(201,162,39,.15);
    border:1px solid rgba(240,217,153,.5);
    display:flex; align-items:center; justify-content:center;
    color:var(--gold-light); text-decoration:none;
    transition:background .2s;
  }
  .socials a:hover{background:var(--gold); color:#2b2205;}
  .fine{font-size:.78rem; color:#8fc2d6; margin-top:20px; line-height:1.8;}

  .float-wa{
    position:fixed; bottom:22px; left:22px;
    background:var(--wa); color:#fff;
    width:58px; height:58px; border-radius:50%;
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 8px 24px rgba(0,0,0,.3);
    text-decoration:none; z-index:50;
  }

  @media (max-width:880px){
    .hero{min-height:520px; padding-top:80px;}
    .hero h1{font-size:2.5rem;}
    nav{display:none;}
  }
</style>
</head>
<body>

<div class="topbar">توصيل لجميع الولايات 🇩🇿 — الدفع عند الاستلام متوفر</div>

<header>
  <div class="logo">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
      <path d="M10 2h4v3h-4z"/>
      <path d="M9 5h6l1.5 3H7.5z"/>
      <path d="M7.5 8h9c.8 0 1.5.7 1.5 1.5v9c0 1.7-1.3 3-3 3H9c-1.7 0-3-1.3-3-3v-9C6 8.7 6.7 8 7.5 8z"/>
      <path d="M9 13c1-1 5-1 6 0"/>
    </svg>
    <span>لمسة عطر</span>
  </div>
  <nav>
    <a href="#products">المنتجات</a>
    <a href="#how">كيف تطلب</a>
    <a href="#contact">تواصل معنا</a>
  </nav>
</header>

<section class="hero">
  <div class="hero-inner">
    <div class="eyebrow">عطور فاخرة تدوم طويلًا</div>
    <h1>اجعل حضورك <em>لا يُنسى</em></h1>
    <p>تشكيلة مختارة من العطور الفاخرة بروائح أصلية تدوم طويلًا، بأسعار في متناول الجميع وتوصيل سريع إلى عتبة بابك في كل الولايات.</p>
    <div class="hero-btns">
      <a href="#products" class="btn btn-gold">تصفّح العطور</a>
      <a href="https://wa.me/213552104593" target="_blank" rel="noopener" class="btn btn-outline">اطلب عبر واتساب</a>
    </div>
  </div>
</section>

<div class="trust">
  <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M5 13l4 4L19 7"/></svg> دفع عند الاستلام</div>
  <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M3 12l2-2 4 4 8-8 2 2-10 10z"/></svg> توصيل لكل الولايات</div>
  <div class="trust-item"><svg viewBox="0 0 24 24" fill="none" stroke-width="2"><path d="M12 2v20M2 12h20"/></svg> روائح أصلية فاخرة</div>
</div>

<section id="products">
  <div class="section-title">
    <div class="eyebrow">المجموعة</div>
    <h2>تشكيلتنا من العطور</h2>
  </div>
  <div class="products">

    <!-- انظر التعليق أعلى في الكود (CSS) لمعرفة كيفية إضافة السعر لكل منتج -->

    <div class="card">
      <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1591348445781-44d8a4380d39?fm=jpg&q=80&w=900&auto=format&fit=crop')">
        <span class="badge">الأكثر طلبًا</span>
      </div>
      <div class="card-body">
        <h3>عطر ذهبي فاخر</h3>
        <div class="price-row">
          <a class="order-btn" href="https://wa.me/213552104593" target="_blank" rel="noopener">اطلب الآن</a>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1588163282942-bdc63a1d57ab?fm=jpg&q=80&w=900&auto=format&fit=crop')">
      </div>
      <div class="card-body">
        <h3>عطر أسود ليلي</h3>
        <div class="price-row">
          <a class="order-btn" href="https://wa.me/213552104593" target="_blank" rel="noopener">اطلب الآن</a>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-img" style="background-image:url('https://images.unsplash.com/photo-1600634999623-864991678406?fm=jpg&q=80&w=900&auto=format&fit=crop')">
        <span class="badge">جديد</span>
      </div>
      <div class="card-body">
        <h3>عطر أبيض ناعم</h3>
        <div class="price-row">
          <a class="order-btn" href="https://wa.me/213552104593" target="_blank" rel="noopener">اطلب الآن</a>
        </div>
      </div>
    </div>

  </div>
</section>

<section class="how" id="how">
  <div class="section-title">
    <div class="eyebrow">بسيط وسريع</div>
    <h2>كيف تطلب عطرك؟</h2>
  </div>
  <div class="steps">
    <div class="step">
      <div class="num">١</div>
      <h4>اختر العطر</h4>
      <p>تصفح التشكيلة واختر العطر الذي يناسب ذوقك.</p>
    </div>
    <div class="step">
      <div class="num">٢</div>
      <h4>أرسل طلبك</h4>
      <p>راسلنا عبر واتساب مع اسم المنتج والولاية والبلدية.</p>
    </div>
    <div class="step">
      <div class="num">٣</div>
      <h4>التأكيد</h4>
      <p>نؤكد معك الطلب ونحدد موعد التوصيل المناسب.</p>
    </div>
    <div class="step">
      <div class="num">٤</div>
      <h4>الاستلام والدفع</h4>
      <p>تستلم العطر عند بابك وتدفع نقدًا عند الاستلام.</p>
    </div>
  </div>
</section>

<footer id="contact">
  <div class="logo">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6">
      <path d="M10 2h4v3h-4z"/>
      <path d="M9 5h6l1.5 3H7.5z"/>
      <path d="M7.5 8h9c.8 0 1.5.7 1.5 1.5v9c0 1.7-1.3 3-3 3H9c-1.7 0-3-1.3-3-3v-9C6 8.7 6.7 8 7.5 8z"/>
      <path d="M9 13c1-1 5-1 6 0"/>
    </svg>
    <span>لمسة عطر</span>
  </div>
  <p>للطلب والاستفسار، راسلنا مباشرة عبر واتساب أو تابعنا على صفحاتنا</p>
  <div class="socials">
    <a href="https://wa.me/213552104593" title="واتساب" target="_blank" rel="noopener">
      <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.27-1.38a9.86 9.86 0 0 0 4.72 1.2h.01c5.46 0 9.91-4.45 9.91-9.91 0-2.65-1.03-5.13-2.9-7C17.18 3.03 14.7 2 12.04 2zm0 18.12h-.01a8.2 8.2 0 0 1-4.18-1.14l-.3-.18-3.13.82.84-3.05-.2-.31a8.18 8.18 0 0 1-1.26-4.37c0-4.53 3.69-8.21 8.23-8.21 2.2 0 4.27.86 5.82 2.42a8.17 8.17 0 0 1 2.41 5.81c0 4.53-3.7 8.21-8.22 8.21z"/></svg>
    </a>
    <a href="https://facebook.com/yourpage" title="فيسبوك" target="_blank" rel="noopener">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M22 12.06C22 6.5 17.52 2 12 2S2 6.5 2 12.06c0 5 3.66 9.15 8.44 9.94v-7.03H7.9v-2.91h2.54V9.85c0-2.51 1.49-3.9 3.78-3.9 1.1 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.78-1.63 1.57v1.88h2.78l-.44 2.91h-2.34V22c4.78-.79 8.44-4.94 8.44-9.94z"/></svg>
    </a>
    <a href="https://instagram.com/yourpage" title="انستغرام" target="_blank" rel="noopener">
      <svg width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1"/></svg>
    </a>
  </div>
  <div class="fine">© 2026 لمسة عطر — جميع الحقوق محفوظة</div>
</footer>

<a class="float-wa" href="https://wa.me/213552104593" target="_blank" rel="noopener" title="اطلب عبر واتساب">
  <svg width="26" height="26" viewBox="0 0 24 24" fill="#fff"><path d="M12.04 2C6.58 2 2.13 6.45 2.13 11.91c0 1.75.46 3.45 1.32 4.95L2.05 22l5.27-1.38a9.86 9.86 0 0 0 4.72 1.2h.01c5.46 0 9.91-4.45 9.91-9.91 0-2.65-1.03-5.13-2.9-7C17.18 3.03 14.7 2 12.04 2zm0 18.12h-.01a8.2 8.2 0 0 1-4.18-1.14l-.3-.18-3.13.82.84-3.05-.2-.31a8.18 8.18 0 0 1-1.26-4.37c0-4.53 3.69-8.21 8.23-8.21 2.2 0 4.27.86 5.82 2.42a8.17 8.17 0 0 1 2.41 5.81c0 4.53-3.7 8.21-8.22 8.21z"/></svg>
</a>

</body>
</html>

