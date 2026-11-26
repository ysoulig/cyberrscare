# 🩸 Cyber // Bento Website Template
*Template made by AJ*

A dark, editorial bento-box website template featuring cyber/horror-inspired graphics, tab-switching sections, interactive elements, and customizable links. Built for personal pages, character lore hubs, and aesthetic showcases.

---

## 📁 What's Included
* `index.html` — The main layout, sections, text, and interactive scripts.
* `style.css` — All colors, bento styling, borders, and theme variables (or styles inside `index.html`).
* `README.md` — This setup and customization guide!

---

## 🚀 Getting Started
1. Download or clone the template files into your project folder (or open them directly in **GitHub Codespaces** / your preferred code editor).
2. Keep all files in the **same folder** so everything links properly.
3. Open `index.html` in any web browser (or use a Live Server preview) to see your changes in real time.

---

## 🎨 How to Customize Your Template

### 1. Changing Colors & Theme
Look for the `:root` variables at the top of `style.css` (or at the top of the `<style>` block in `index.html`). Swap out the hex codes to change the background, panels, and accent colors:

```css
:root {
  --bg-void: #060607;
  --bg-panel: #0d0d0f;
  --accent-main: #9e1b29;
  --accent-bright: #d92638;
}
```

### 2. Adding Your Graphics & Media
1. Place your images, banners, or audio files inside your project folder (or a subfolder like `assets/`).
2. Open `index.html` and look for `<!-- CHANGE THIS: ... -->` comments or media/image tags.
3. Replace the placeholder file path or URL with your own file name:

```html
<img src="your-graphic-here.png" alt="Cyber Bento Graphic">
```

### 3. Editing Text, Tabs & Links
Open `index.html` and scan for section comments and tab containers:
* **Tab Title & Headers:** Update `<title>...</title>` at the top and your main display title/tagline text.
* **Tabs & Sections:** Edit the text inside each section/tab block to fit your character, vibe, or links.
* **Socials & Buttons:** Replace `href="#"` on links with your real URLs:

```html
<a href="[https://your-link-here.com](https://your-link-here.com)" target="_blank">Link Name</a>
```

### 4. Hosting & Going Live
* **GitHub Pages:** Upload your files to a GitHub repository, open **Settings > Pages**, and publish from your main branch.
* **Netlify Drop:** Drag and drop your project folder onto Netlify Drop to get a live link right away.

---

## 📜 Terms of Use
* **You MAY:** Edit the code, colors, fonts, text, and layout for personal use or your own pages.
* **You MAY NOT:** Resell, redistribute, or claim the base template code as your own work.
* Please leave the credit/watermark intact!

---

*Need help or have questions? Feel free to reach out!*
