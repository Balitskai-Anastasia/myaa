# ❤️ Interactive Romantic Love Heart Page

A beautifully designed, lightweight, and interactive web page featuring an animated 3D heart formed entirely from romantic text phrases and glowing particles. Built with pure HTML5, CSS3, and JavaScript — zero external frameworks or heavy dependencies required.

---

## ✨ Features

- **Interactive 3D Heart Formation**: Uses a mathematical heart equation `(x² + y² - 1)³ - x²y³ ≤ 0` to render glowing text phrases into a 3D pulsing heart.
- **3D Parallax Tilt**: Responds dynamically to mouse movements and mobile touch drag for an immersive 3D perspective effect.
- **Interactive Particle Sparkles**: Tapping or clicking anywhere on screen generates rising romantic sparkle bursts.
- **Warm Atmospheric Ambiance**: Dark midnight theme with multi-layered neon pink/crimson text glows and soft ambient floor reflections.
- **100% Lightweight & Zero Dependencies**: Single-file implementation (`index.html`) using standard browser Web APIs.
- **Responsive & Mobile Ready**: Optimized for mobile phones, tablets, and desktop displays.

---

## 📁 File Structure

```text
.
├── index.html        # Complete standalone web application (HTML, CSS, JS)
├── .nojekyll         # Disables Jekyll processing for GitHub Pages hosting
├── CNAME.example     # Template for custom domain configuration
├── README.md         # Project documentation
└── LICENSE           # License agreement
```

---

## 🚀 Quick Start & Local Preview

Since this project is built using vanilla web technologies, you can run it instantly without complex build steps:

### Option 1: Direct File Preview
Simply double-click `index.html` to open it in your browser.

### Option 2: Local HTTP Server (Python)

```bash
# Run using Python 3
python -m http.server 8000
```

Then open your browser and navigate to:
```text
http://localhost:8000
```

---

## 🛠️ Customization Guide

You can easily customize the phrases, title, and styling by editing `index.html`:

### 1. Changing the Heart Words
Inside `<script>`, update the `words` array:
```javascript
const words = ["I love you", "love you", "forever", "my heart", "you & me", "always", "<3"];
```

### 2. Customizing Intro Messages
To update the intro lines before revealing the heart:
```html
<div class="log">
  <div class="log-line">Thinking of you today and always...</div>
  <div class="log-line">Every moment with you is my favorite story.</div>
  <div class="log-line">A little message is waiting for you.</div>
</div>
```

---

## 🌐 Deploying to GitHub Pages

1. Push this repository to your GitHub account.
2. Go to **Repository Settings** ➔ **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** and choose `main` (root `/`).
4. Save, and your site will be live within seconds!

> *If using a custom domain, rename `CNAME.example` to `CNAME` and add your domain inside.*

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
