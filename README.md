# my-websit
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Modern Website</title>
  <meta name="description" content="A modern, responsive single-file website template." />
  <style>
    /* Reset-ish */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html,body { height:100%; font-family: Inter,system-ui,Arial,Helvetica,sans-serif; color:#0f1724; background:#f8fafc; }
    a { color: inherit; text-decoration: none; }

    /* Layout */
    .container { max-width:1100px; margin: 0 auto; padding: 24px; }

    /* Header */
    header { background: #fff; box-shadow: 0 1px 6px rgba(15,23,36,0.06); position: sticky; top:0; z-index:50; }
    .nav { display:flex; align-items:center; justify-content:space-between; gap:16px; padding:12px 0; }
    .brand { display:flex; align-items:center; gap:12px; font-weight:700; font-size:1.05rem; }
    .brand .logo { width:40px; height:40px; border-radius:8px; background:linear-gradient(135deg,#7c3aed,#06b6d4); display:flex; align-items:center; justify-content:center; color:white; font-weight:700; }
    nav ul { display:flex; gap:14px; list-style:none; align-items:center; }
    nav ul li { padding:6px 8px; border-radius:6px; }
    nav ul li a { font-size:0.95rem; color:#0f1724; }
    .cta { padding:8px 12px; background:#0ea5a7; color:white; border-radius:8px; font-weight:600; }

    /* Mobile menu button */
    .menu-btn { display:none; background:transparent; border:0; font-size:1.25rem; padding:8px; }

    /* Hero */
    .hero { display:grid; grid-template-columns: 1fr 420px; gap:28px; align-items:center; padding:48px 0; }
    .hero h1 { font-size:2rem; line-height:1.05; margin-bottom:12px; }
    .hero p { color:#475569; margin-bottom:20px; }
    .hero .actions { display:flex; gap:12px; }
    .card { background:#fff; border-radius:12px; padding:20px; box-shadow:0 6px 20px rgba(2,6,23,0.06); }

    /* Features */
    .features { display:grid; grid-template-columns: repeat(auto-fit,minmax(220px,1fr)); gap:16px; margin:28px 0; }
    .feature { padding:18px; background:linear-gradient(180deg,#fff,#fbfdff); border-radius:10px; border:1px solid rgba(15,23,36,0.03); }

    /* Gallery */
    .gallery { display:grid; grid-template-columns: repeat(3,1fr); gap:10px; margin:20px 0; }
    .gallery img { width:100%; height:160px; object-fit:cover; border-radius:8px; display:block; }

    /* Contact form */
    form { display:grid; gap:10px; }
    label { font-size:0.9rem; color:#0f1724; }
    input[type="text"], input[type="email"], textarea {
      width:100%; padding:10px 12px; border-radius:8px; border:1px solid #e6eef6;
      background:#fff; font-size:0.95rem;
    }
    textarea { min-height:120px; resize:vertical; }
    .btn { display:inline-block; padding:10px 14px; border-radius:8px; background:#0ea5a7; color:#fff; border:0; font-weight:600; cursor:pointer; }
    .muted { color:#64748b; font-size:0.9rem; }

    footer { margin-top:36px; padding:18px 0; color:#64748b; font-size:0.9rem; }

    /* Responsive */
    @media (max-width: 900px) {
      .hero { grid-template-columns: 1fr; }
      nav ul { display:none; }
      .menu-btn { display:inline-flex; }
      .gallery { grid-template-columns: repeat(2,1fr); }
    }
    @media (max-width:520px) {
      .gallery img { height:120px; }
      .container { padding:18px; }
    }

    /* small helpers */
    .row { display:flex; gap:12px; align-items:center; }
    .pill { padding:6px 10px; background:#f1f5f9; border-radius:999px; font-size:0.85rem; }
    .hidden { display:none !important; }
  </style>
</head>
<body>
  <header>
    <div class="container nav" role="navigation" aria-label="Main">
      <div class="brand" title="Home">
        <div class="logo">M</div>
        <div>
          MySite<br><small class="muted">Modern template</small>
        </div>
      </div>

      <nav aria-label="Primary navigation">
        <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="navList">☰</button>
        <ul id="navList">
          <li><a href="#features">Features</a></li>
          <li><a href="#gallery">Gallery</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>

      <div class="row">
        <a class="pill" href="#pricing">Pricing</a>
        <a class="cta" href="#contact">Get started</a>
      </div>
    </div>
  </header>

  <main class="container" id="top">
    <section class="hero" aria-labelledby="hero-heading">
      <div>
        <h1 id="hero-heading">Build beautiful websites — fast.</h1>
        <p>Responsive, accessible, and ready-to-customize. This single-file starter includes layout, components and a small JS sprinkles to get you going.</p>
        <div class="row actions">
          <a class="btn" href="#contact">Contact us</a>
          <a class="pill" href="#features">Learn more</a>
        </div>

        <div style="margin-top:22px;">
          <div class="card">
            <strong>Why choose this?</strong>
            <p class="muted" style="margin-top:8px;">Lightweight, no build tools needed. Copy-paste and start editing. Good for prototypes, demos, or small sites.</p>
          </div>
        </div>
      </div>

      <aside class="card" aria-label="Sign up">
        <h3 style="margin-bottom:8px;">Sign up for updates</h3>
        <form id="signupForm" novalidate>
          <label for="name">Name</label>
          <input id="name" name="name" type="text" placeholder="Your name" required />

          <label for="email">Email</label>
          <input id="email" name="email" type="email" placeholder="you@example.com" required />

          <div style="margin-top:8px;"><button class="btn" type="submit">Subscribe</button></div>
          <p id="signupMsg" class="muted" style="margin-top:8px; display:none;"></p>
        </form>
      </aside>
    </section>

    <section id="features" aria-labelledby="features-heading">
      <h2 id="features-heading" style="margin-bottom:12px;">Features</h2>
      <div class="features">
        <div class="feature">
          <h4>Responsive</h4>
          <p class="muted">Looks great on phones, tablets, and desktop without extra work.</p>
        </div>
        <div class="feature">
          <h4>Accessible</h4>
          <p class="muted">Semantic HTML and focus-friendly controls.</p>
        </div>
        <div class="feature">
          <h4>Fast</h4>
          <p class="muted">No heavy frameworks — minimal CSS + a tiny JS file.</p>
        </div>
        <div class="feature">
          <h4>Customizable</h4>
          <p class="muted">Easy to change colors, fonts, and layout.</p>
        </div>
      </div>
    </section>

    <section id="gallery" aria-labelledby="gallery-heading">
      <h2 id="gallery-heading" style="margin-bottom:12px;">Gallery</h2>
      <div class="gallery" role="list">
        <img alt="Sample 1" src="https://images.unsplash.com/photo-1503264116251-35a269479413?q=80&w=800&auto=format&fit=crop" />
        <img alt="Sample 2" src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=800&auto=format&fit=crop" />
        <img alt="Sample 3" src="https://images.unsplash.com/photo-1515879218367-8466d910aaa4?q=80&w=800&auto=format&fit=crop" />
      </div>
    </section>

    <section id="contact" aria-labelledby="contact-heading" style="margin-top:18px;">
      <h2 id="contact-heading" style="margin-bottom:10px;">Contact</h2>
      <div class="card">
        <form id="contactForm" novalidate>
          <div>
            <label for="cname">Full name</label>
            <input id="cname" name="cname" type="text" required placeholder="Your full name" />
          </div>
          <div>
            <label for="cemail">Email</label>
            <input id="cemail" name="cemail" type="email" required placeholder="you@example.com" />
          </div>
          <div>
            <label for="message">Message</label>
            <textarea id="message" name="message" required placeholder="Write your message..."></textarea>
          </div>
          <div style="margin-top:8px;">
            <button class="btn" type="submit">Send message</button>
            <span id="contactStatus" class="muted" style="margin-left:12px;"></span>
          </div>
        </form>
      </div>
    </section>

    <footer>
      <div style="display:flex; justify-content:space-between; gap:12px; align-items:center; flex-wrap:wrap;">
        <div>© <strong>MySite</strong> <span id="year"></span> · Made with care</div>
        <div class="muted">Built with plain HTML, CSS and a dash of JavaScript</div>
      </div>
    </footer>
  </main>

  <script>
    // small interactive bits: mobile menu + form handling
    (function(){
      // Mobile menu toggle
      const menuBtn = document.getElementById('menuBtn');
      const navList = document.getElementById('navList');
      menuBtn && menuBtn.addEventListener('click', () => {
        const expanded = menuBtn.getAttribute('aria-expanded') === 'true';
        menuBtn.setAttribute('aria-expanded', String(!expanded));
        if (!expanded) { navList.style.display = 'flex'; navList.style.flexDirection='column'; navList.style.position='absolute'; navList.style.right='24px'; navList.style.top='64px'; navList.style.background='#fff'; navList.style.padding='10px'; navList.style.boxShadow='0 6px 20px rgba(2,6,23,0.08)'; }
        else { navList.style.display = ''; navList.style.position=''; navList.style.top=''; navList.style.right=''; navList.style.boxShadow=''; }
      });

      // Signup form (client-only demo)
      const signupForm = document.getElementById('signupForm');
      const signupMsg = document.getElementById('signupMsg');
      signupForm && signupForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const name = signupForm.name.value.trim();
        const email = signupForm.email.value.trim();
        if (!name || !email) {
          signupMsg.style.display='block';
          signupMsg.textContent = 'Please enter both name and email.';
          signupMsg.style.color = 'crimson';
          return;
        }
        // Demo: pretend to submit
        signupMsg.style.display='block';
        signupMsg.style.color = 'green';
        signupMsg.textContent = `Thanks, ${name.split(' ')[0]} — we'll email updates to ${email}. (Demo)`;
        signupForm.reset();
      });

      // Contact form (client-only)
      const contactForm = document.getElementById('contactForm');
      const contactStatus = document.getElementById('contactStatus');
      contactForm && contactForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const cname = contactForm.cname.value.trim();
        const cemail = contactForm.cemail.value.trim();
        const message = contactForm.message.value.trim();
        if (!cname || !cemail || !message) {
          contactStatus.textContent = 'Please fill all fields.';
          contactStatus.style.color = 'crimson';
          return;
        }
        contactStatus.style.color = 'green';
        contactStatus.textContent = 'Message sent (demo). Thank you!';
        contactForm.reset();
      });

      // footer year
      document.getElementById('year').textContent = new Date().getFullYear();
    })();
  </script>
</body>
</html>
