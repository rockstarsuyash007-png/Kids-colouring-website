# 🎨 ColourPop Studio — Kids Online Colouring Book

A bright, cheerful, child-safe online colouring book built with **HTML5, CSS3, Vanilla JavaScript, and HTML5 Canvas**. No backend, no login, no ads, and no installation required—runs completely in the browser on desktop, tablet, and mobile.






---

## ✨ Features

- **30 Original Colouring Pages** across **10 Kid-Friendly Categories** (thick closed black outlines on pure white backgrounds)
- **Dual-Layer Protected Canvas Engine** — colouring stays neatly *underneath* the locked black outline layer, so kids can paint or erase without damaging the lines
- **Smart Anti-Leak Paint Bucket (Flood Fill)** — scanline flood-fill algorithm with colour tolerance and a 1px under-outline bleed to avoid white halos
- **Complete Toolset:**
  - 🪣 Fill Bucket
  - 🖌️ Paint Brush
  - ✏️ Pencil
  - 🧽 Eraser (never erases outlines)
  - 20-colour palette + Custom Colour Picker
  - Adjustable Brush Size (`4px`–`48px`) with live preview
  - 24-step Undo / Redo
  - Zoom In, Zoom Out, and Fit to Screen
  - Show Original Line Art toggle
  - Reset / Clear canvas (with confirmation popup)
  - Fullscreen colouring mode
  - Save finished artwork as **PNG** (with confetti celebration!)
  - Direct **Print** support
- **Extra Fun Features:**
  - 🎲 **Surprise Me!** random drawing button
  - 📤 **Upload Your Own Line Art** (PNG, JPG, WebP, SVG)
  - 🕒 **Recently Coloured** strip saved locally on the device (`localStorage`)
  - 💡 Beginner colouring tips for kids
- **Mouse, Touch & Stylus Support** across portrait and landscape screens
- **Child-Safe by Design:** No ads, no external tracking, no chat/public sharing, no accounts, and no personal data collected

---

## 🌈 Included Categories (30 Drawings)

| Category | Drawings |
| --- | --- |
| 🐱 Animals | Happy Cat, Friendly Puppy, Cute Elephant |
| 🦕 Dinosaurs | Baby T-Rex, Smiling Stego, Long-Neck Dino |
| 🚗 Cars & Vehicles | Zoomy Race Car, Chug-Chug Train, Happy School Bus |
| 👑 Princesses & Fairies | Royal Crown & Wand, Fairy Wings, Fairytale Castle |
| 🌻 Nature & Flowers | Big Sunflower, Smiling Tree, Rainbow & Clouds |
| 🐠 Birds & Sea Animals | Happy Fish, Cute Penguin, Gentle Octopus |
| 🚀 Space & Rockets | Blast-Off Rocket, Smiling Moon & Stars, Friendly UFO |
| 🍦 Food & Fruits | Ice Cream Cone, Juicy Apple, Yummy Cupcake |
| 🤖 Cute Characters | Friendly Robot, Smiling Star, Happy Teddy |
| 🎉 Festivals & Holidays | Surprise Gift Box, Party Balloons, Festive Diya Lamp |

---

## 📁 Project Structure

```text
colourpop-studio/
├── index.html   # Complete self-contained app (rename from kids_colouring_studio.html)
└── README.md    # Project documentation
```

---

## 💻 How to Run Locally (Windows 11 / Mac / Linux)

1. Download or clone this repository.
2. Open the folder and double-click `index.html` (or `kids_colouring_studio.html`).
3. It opens directly in **Chrome**, **Edge**, **Safari**, or **Firefox**—no server or build tools needed.

---

## 🚀 Deploy for Free on GitHub Pages

1. Create a new public repository on GitHub (e.g., `colourpop-studio`).
2. Upload `kids_colouring_studio.html` renamed to **`index.html`**, along with this **`README.md`**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait ~1 minute—your site will be live at:
   ```text
   https://<your-username>.github.io/colourpop-studio/
   ```

---

## 🧩 Embed in Blogger

Switch your Blogger post editor to **HTML view** and paste:

```html
<iframe
  src="https://<your-username>.github.io/colourpop-studio/"
  width="1200"
  height="800"
  allow="fullscreen"
  allowfullscreen
  loading="lazy"
  style="width:100%;max-width:100%;border:0;border-radius:16px;">
</iframe>
```

---

## ➕ Adding More Colouring Pages

Inside `index.html`, find the `DRAWINGS` array and append a new entry using `wrapSvg(...)` with thick black closed shapes (`stroke="#000000"`):

```js
{
  id: 'my_drawing',
  name: 'My Drawing Title',
  cat: 'animals', // animals | dinos | vehicles | princess | nature | sea | space | food | cartoon | festivals
  svg: wrapSvg(`
    <circle cx="400" cy="300" r="140"/>
  `)
}
```

---

## 📄 License

Free to use, customize, and share for personal, educational, and family projects. All included sample SVG drawings are original artwork created for this project.
