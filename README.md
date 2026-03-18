# 🌊 FluidCanvas — Interactive Fluid Simulation

A jaw-dropping, real-time fluid simulation that runs entirely in your browser. Move your mouse and the screen ripples like liquid. Click and it explodes into a splash. Built with pure HTML, CSS, and JavaScript — no libraries, no engines, just math and pixels.

---

## 🚀 Live Demo

👉 [View Live](https://minajuddin0510.github.io/interactive-fluid-simulator/)

---

## ✨ Features

- 🌊 **Real-time Fluid Physics** — Based on Jos Stam's Stable Fluids algorithm
- 🖱️ **Mouse Interaction** — Move to create flowing trails, click to create splashes
- 📱 **Touch Support** — Fully works on mobile and tablet
- 🎨 **4 Color Themes** — Neon, Fire, Ice, Matrix
- 🌀 **Viscosity Control** — Slider to change how thick or thin the fluid feels
- 💡 **Dynamic Color Shifting** — Fluid color changes based on velocity magnitude
- 🧹 **Clear Button** — Reset the canvas instantly
- ⚡ **Smooth 60fps** — Optimized with Float32Array and ImageData pixel rendering
- 🔥 **Zero Dependencies** — Pure vanilla JavaScript only

---

## 🎨 Color Themes

| Theme | Colors |
|-------|--------|
| Neon | Deep purple → cyan → white |
| Fire | Dark red → orange → bright yellow |
| Ice | Dark blue → light blue → white |
| Matrix | Black → green → bright lime |

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Structure |
| CSS3 | Minimal dark UI |
| JavaScript (Vanilla) | Fluid simulation & rendering |
| HTML5 Canvas | Full screen pixel rendering |
| ImageData API | Fast pixel-level drawing |
| Float32Array | High performance typed arrays |
| requestAnimationFrame | Smooth 60fps animation loop |
| Touch Events API | Mobile interaction support |

---

## 🧠 How It Works

This simulation is based on **Jos Stam's Stable Fluids** — a classic algorithm used in real game engines and visual effects software.

```
Every frame:
        ↓
Add velocity & density where mouse moves or click happens
        ↓
Diffusion step — fluid spreads to neighboring cells
        ↓
Advection step — fluid moves along its own velocity field
        ↓
Pressure solving — keeps fluid physically stable
        ↓
Density mapped to color based on velocity magnitude
        ↓
ImageData writes colors to canvas pixel by pixel
        ↓
putImageData renders the frame — 60 times per second
```

---

## 🎛️ Controls

| Action | Effect |
|--------|--------|
| Move mouse | Creates flowing fluid trail |
| Click | Big splash burst in all directions |
| Touch & drag | Works exactly like mouse on mobile |
| Viscosity slider | Low = water-like, High = honey-like |
| Color theme toggle | Switch between Neon, Fire, Ice, Matrix |
| Clear button | Resets the entire canvas |

---

## ⚙️ How to Run Locally

1. **Clone the repository**
```bash
git clone https://github.com/minajuddin0510/interactive-fluid-simulator.git
```

2. **Navigate into the folder**
```bash
cd interactive-fluid-simulator
```

3. **Open in browser**
```bash
# Just open index.html in any modern browser
# Or use VS Code Live Server extension
```

No installation. No build steps. No dependencies. Just open and play. ✅

---

## 📁 Project Structure

```
interactive-fluid-simulator/
│
├── index.html        # Complete app — HTML + CSS + JS in one file
└── README.md         # Project documentation
```

---

## 📖 Algorithm Reference

This project implements **Jos Stam's Stable Fluids** (1999) — a seminal paper in real-time fluid simulation. The algorithm is widely used in game engines, VFX software, and physics simulations.

Key steps: **Diffuse → Advect → Project (pressure solve)**

---

## 🙋‍♂️ Author

**Minaj Uddin**

- 🌐 GitHub: [@minajuddin0510](https://github.com/minajuddin0510)
- 💼 Founder of [CraftSite Studio](https://github.com/minajuddin0510)

> This is a hobby project built to strengthen my web development skills and GitHub portfolio.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🌟 Show Your Support

If this made you go "wait, HOW?" — drop a ⭐ on GitHub. It means everything!

---

_Built with ❤️ by Minaj Uddin_