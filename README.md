# Tej-Pratap-
import os

# -----------------------------
# CONFIG
# -----------------------------
project_dir = "/mnt/data/affiliate-site"
assets_dir = os.path.join(project_dir, "assets")
os.makedirs(assets_dir, exist_ok=True)

# Centralized affiliate base link (update this with your real Amazon ID)
AFFILIATE_BASE_URL = "https://www.amazon.in/?tag=your-affiliate-id"

# -----------------------------
# STYLES (CSS)
# -----------------------------
styles_css = """
:root {
  --bg: #0b0f14;
  --bg-light: #ffffff;
  --card: #121823;
  --muted: #a5b1c2;
  --text: #e6edf3;
  --text-light: #222;
  --accent: #4cc9f0;
  --accent-2: #80ffdb;
  --shadow: 0 10px 25px rgba(0,0,0,.25);
}
* { box-sizing: border-box; transition: background .3s, color .3s; }
html,body {
  margin:0; padding:0; background:var(--bg); color:var(--text);
  font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, Noto Sans;
}
body.light { background: var(--bg-light); color: var(--text-light); }
a { color:var(--accent); text-decoration:none; }
a:hover { opacity:.9; }
img { max-width:100%; display:block; }
.container { max-width:1100px; margin:0 auto; padding:24px; }
.header {
  display:flex; gap:16px; align-items:center; justify-content:space-between;
  padding:16px 24px; position:sticky; top:0; z-index:10;
  background:rgba(11,15,20,.9); backdrop-filter:blur(8px);
}
body.light .header { background:rgba(255,255,255,.85); }
.brand { display:flex; align-items:center; gap:12px; }
.brand-logo {
  width:36px; height:36px; border-radius:10px;
  background:linear-gradient(135deg,var(--accent),var(--accent-2));
  box-shadow:var(--shadow);
}
.btn {
  padding:10px 14px; border-radius:12px; cursor:pointer;
  background:#0f1520; border:1px solid #243044; color:var(--text);
}
.btn.primary {
  background:linear-gradient(135deg,var(--accent),var(--accent-2));
  color:#051018; font-weight:700; border:none;
}
.btn.small { padding:8px 10px; font-size:14px; }
.hero { padding:40px 24px 10px; }
.hero h2 { margin:0 0 8px 0; font-size:28px; }
.hero p { margin:0; color:var(--muted); }
.grid { display:grid; gap:16px; grid-template-columns:repeat(auto-fill,minmax(280px,1fr)); }
.card {
  background:var(--card); border-radius:18px; overflow:hidden; box-shadow:var(--shadow);
  display:flex; flex-direction:column; border:1px solid #1f2a38;
  transform: translateY(0); transition: transform .25s ease;
}
body.light .card { background:#f8f9fa; border:1px solid #e2e8f0; }
.card:hover { transform: translateY(-6px); }
.card .media { aspect-ratio:16/10; display:flex; align-items:center; justify-content:center; background:#0f1520; }
.card .body { padding:14px; display:flex; flex-direction:column; gap:8px; }
.card h4 { margin:0; font-size:16px; }
.price { display:flex; gap:8px; align-items:center; }
.price .now { font-weight:800; color:var(--accent-2); }
.price .old { text-decoration:line-through; color:#74809b; font-size:14px; }
.tags { display:flex; flex-wrap:wrap; gap:6px; }
.tag { border:1px dashed #2a3950; padding:4px 8px; border-radius:999px; font-size:12px; }
.footer { padding:40px 0 80px; color:#8a97ae; text-align:center; }
.notice { font-size:12px; margin-top:8px; }
"""

# -----------------------------
# SCRIPT (JS)
# -----------------------------
script_js = f"""
document.addEventListener('DOMContentLoaded', () => {{
  const q = document.querySelector('#search');
  const chips = document.querySelectorAll('[data-chip]');
  const cards = document.querySelectorAll('[data-card]');
  const toggle = document.querySelector('#toggle-theme');
  function applyFilters(){{
    const term = (q?.value || '').toLowerCase().trim();
    const activeChip = document.querySelector('.chip.active');
    const cat = activeChip ? activeChip.dataset.chip : 'all';
    cards.forEach(card => {{
      const hay = (card.dataset.hay || '').toLowerCase();
      const cats = (card.dataset.cat || 'all').split(',');
      const matchTerm = term === '' || hay.includes(term);
      const matchCat = cat === 'all' || cats.includes(cat);
      card.style.display = (matchTerm && matchCat) ? '' : 'none';
    }});
  }}
  q?.addEventListener('input', applyFilters);
  chips.forEach(ch => ch.addEventListener('click', () => {{
    chips.forEach(c=>c.classList.remove('active'));
    ch.classList.add('active');
    applyFilters();
  }}));
  applyFilters();

  // Dark/Light Toggle
  const prefersLight = localStorage.getItem('theme') === 'light';
  if(prefersLight) document.body.classList.add('light');
  toggle?.addEventListener('click', () => {{
    document.body.classList.toggle('light');
    localStorage.setItem('theme', document.body.classList.contains('light') ? 'light':'dark');
  }});
}});
"""

# -----------------------------
# HEADER & FOOTER
# -----------------------------
def header(title, desc="Curated home decor picks with honest reviews."):
    return f"""
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{title} • Home Decor Hub</title>
  <meta name="description" content="{desc}">
  <meta property="og:title" content="{title} • Home Decor Hub">
  <meta property="og:description" content="{desc}">
  <meta property="og:type" content="website">
  <meta property="og:image" content="assets/sofa.svg">
  <meta name="twitter:card" content="summary_large_image">
  <link rel="icon" href="/favicon.ico">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
<header class="header">
  <div class="brand">
    <div class="brand-logo"></div>
    <h1>Home Decor Hub</h1>
  </div>
  <div class="actions">
    <a class="btn small" href="index.html">Home</a>
    <a class="btn small" href="about.html">About</a>
    <a class="btn small" href="contact.html">Contact</a>
    <a class="btn primary small" href="disclosure.html">Disclosure</a>
    <button class="btn small" id="toggle-theme">☀️/🌙</button>
  </div>
</header>
<div class="container">
"""

def footer():
    return """
</div>
<footer class="footer">
  <div>© 2025 Home Decor Hub • Built with ❤️ on GitHub Pages</div>
  <div class="notice">This site contains affiliate links. As an Amazon Associate we earn from qualifying purchases.</div>
</footer>
<script src="script.js"></script>
</body>
</html>
"""

# -----------------------------
# EXAMPLE INDEX PAGE
# -----------------------------
index_html = header("Curated Picks") + f"""
<section class="hero">
  <h2>Curated picks for every budget and style</h2>
  <p>Handpicked decor that balances design, comfort, and price.</p>
  <div class="search">
    <input id="search" placeholder="Search: lamp, sofa, minimal...">
    <a class="btn primary" href="{AFFILIATE_BASE_URL}" target="_blank" rel="nofollow noopener">Shop on Amazon</a>
  </div>
</section>
<section>
  <div class="grid">
    <article class="card" data-card data-cat="budget" data-hay="lamp light bedside">
      <div class="media"><img src="assets/lamp.svg" alt="Lamp"></div>
      <div class="body">
        <h4>Ambient Lamp</h4>
        <div class="price"><span class="now">₹1,499</span> <span class="old">₹2,199</span></div>
        <div class="tags"><span class="tag">Minimal</span><span class="tag">Warm</span></div>
        <div class="actions">
          <a class="btn small" href="product-lamp.html">Details</a>
          <a class="btn primary small" href="{AFFILIATE_BASE_URL}" target="_blank" rel="nofollow noopener">Check Price</a>
        </div>
      </div>
    </article>
  </div>
</section>
""" + footer()

# -----------------------------
# WRITE FILES
# -----------------------------
with open(os.path.join(project_dir, "styles.css"), "w") as f: f.write(styles_css)
with open(os.path.join(project_dir, "script.js"), "w") as f: f.write(script_js)
with open(os.path.join(project_dir, "index.html"), "w") as f: f.write(index_html)
with open(os.path.join(project_dir, "404.html"), "w") as f: 
    f.write(header("Not Found") + "<h2>404 - Page Not Found</h2>" + footer())
with open(os.path.join(project_dir, "robots.txt"), "w") as f: f.write("User-agent: *\nAllow: /\nSitemap: sitemap.xml")
with open(os.path.join(project_dir, "sitemap.xml"), "w") as f:
    f.write("""<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
<url><loc>https://yourusername.github.io/</loc></url>
</urlset>
""")

print("✅ New best affiliate site template generated at:", project_dir)
