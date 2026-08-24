# 🔴 Stranger Things — The Upside Down

> **When the lights begin to flicker, reality bends.**

A cinematic **Stranger Things–inspired interactive landing page** built with **React, Vite, CSS, and Framer Motion**.

The project recreates the dark, mysterious atmosphere of Hawkins and the Upside Down through animated typography, cinematic content sections, interactive mouse effects, and smooth entrance animations.

---

## 🩸 Experience

The website is designed as an immersive introduction to the world of **Stranger Things**, focusing on the mysterious atmosphere surrounding the Upside Down.

### ⚡ Stranger Things

The hero section introduces the visitor to Hawkins and the hidden world beneath it.

> *When the lights begin to flicker and reality bends, a hidden world awakens beneath Hawkins.*

### 👁️ The Mind Flayer

The second side of the hero introduces the Mind Flayer and the darkness emerging from another dimension.

### 🔥 Interactive Fire Reveal

Move your cursor across the hero section to reveal the interactive visual layer following your mouse.

The effect is created using:

* `useRef`
* `useEffect`
* `requestAnimationFrame`
* CSS custom properties
* Mouse position tracking
* Smooth interpolation

The cursor movement is intentionally smoothed rather than directly following the mouse, creating a more cinematic effect.

---

## ✨ Features

* 🎬 Cinematic Stranger Things-inspired design
* 🔥 Interactive mouse-following reveal effect
* ⚡ Smooth Framer Motion entrance animations
* 📝 Animated typography and content
* 🧭 Animated navigation bar
* 🎨 Custom CSS styling
* 🖱️ Mouse-responsive interactions
* 📱 Responsive layout
* 🧩 Component-based React architecture

---

## 🛠️ Tech Stack

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| ⚛️ React          | UI and component architecture   |
| ⚡ Vite            | Development and build tooling   |
| 🎞️ Framer Motion | Animations and transitions      |
| 🎨 CSS3           | Styling and visual effects      |
| 🟨 JavaScript     | Interaction and animation logic |

---

## 🧠 How the Cursor Effect Works

One of the main interactive elements is the cursor-following reveal effect.

The mouse position is captured relative to the hero section:

```js
mouseX = e.clientX - rect.left
mouseY = e.clientY - rect.top
```

Instead of instantly moving the reveal layer to the cursor, the position is smoothly interpolated:

```js
x += (mouseX - x) * 0.05
y += (mouseY - y) * 0.05
```

The calculated position is then passed to CSS through custom properties:

```js
reveal.style.setProperty('--x', `${x}px`)
reveal.style.setProperty('--y', `${y}px`)
```

This creates a smooth, cinematic movement rather than a rigid cursor-following effect.

---

## 🎞️ Animations

The project uses **Framer Motion** to animate the page elements when the website loads.

The hero content uses staggered animations so that the elements appear sequentially:

```text
Title
   ↓
Description
   ↓
Button
```

The navigation bar also enters from the top with a spring-based animation.

---

## 📂 Project Structure

```text
src/
│
├── components/
│   ├── Navbar.jsx
│   ├── Hero.jsx
│   ├── Section1.jsx
│   └── Section2.jsx
│
├── theme/
│   ├── houses.js
│   └── useHouseTheme.js
│
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Pragatigupta2508/Hogwarts-Chronicles.git
```

### 2. Navigate to the project

```bash
cd Hogwarts-Chronicles
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local development URL provided by Vite.

---

## 🎯 Learning Goals

This project was created as a creative frontend experiment to practice:

* React component architecture
* Framer Motion animations
* Interactive mouse-based effects
* CSS custom properties
* `useEffect` and `useRef`
* `requestAnimationFrame`
* Smooth animation interpolation
* Responsive web design
* Cinematic UI design

---

## 🔮 Future Improvements

Some ideas for future versions:

* 🩸 Add more Upside Down visual effects
* 💡 Add flickering light animations
* 🔊 Add optional ambient sound
* 👁️ Add animated Mind Flayer effects
* 🚪 Add interactive portals between sections
* 🎬 Add more cinematic page transitions
* 📱 Improve mobile-specific interactions
* 🧟 Add character/story sections

---

## ⚠️ Disclaimer

This is a **fan-made, non-commercial project inspired by the Stranger Things universe**.

*Stranger Things*, its characters, imagery, names, and related intellectual property belong to their respective rights holders.

This project was created for **educational and creative purposes**.

---

## 👩‍💻 Author

### Pragati Gupta

CSE (AI) Student • AI/ML Enthusiast • Developer

---

⭐ If you enjoyed the experience, consider starring the repository.

> **The Upside Down is waiting. 🔴**
