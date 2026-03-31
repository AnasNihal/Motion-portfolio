# 🎬 Motion Portfolio — Ahammed Anas Nihal

A high-end, scroll-driven personal portfolio built with **Next.js 16**, **Framer Motion**, and **Tailwind CSS v4**. Features a cinematic scrollytelling hero with 120-frame canvas animation, smooth parallax overlays, and a dark-glassmorphism design system.

> ⭐ 8 Stars on GitHub · TypeScript · Next.js 16 · Framer Motion 12

---

## 🖥️ Live Preview

> _Deploy your own via [Vercel](https://vercel.com) — see [Deployment](#-deployment) below._

---

## ✨ Features

- **🎞️ Canvas Scrollytelling Hero** — 120 PNG frames rendered on a `<canvas>` element, scrubbed frame-by-frame as the user scrolls using `useScroll` + `useMotionValueEvent` from Framer Motion. The canvas adapts to any screen size with DPR-aware rendering.
- **🎭 Scroll-Driven Parallax Overlays** — Three text panels (`Overlay.tsx`) animate independently using `useTransform`, fading and translating in/out at different scroll breakpoints.
- **🛠️ Infinite Scrolling Tech Carousel** (Arsenal) — Two rows of tech-stack badges scroll in opposite directions using CSS + Framer `animate` loops. Edges fade out with gradient masks.
- **📂 Selected Works Grid** — Project cards with hover-reveal arrow, image zoom, and gradient overlays.
- **🧠 Services Section** (What I Do) — Stagger-animated cards with spring transitions and glassmorphism styling.
- **👤 About Me** — Animated bio section with a neural-network SVG graphic and location/education tags.
- **📅 Experience Timeline** — Vertical timeline with a pulsing dot, glowing accent border, and card reveal animations.
- **📬 Footer CTA** — Contact & resume download buttons with a pulsing radial gradient background and social links.
- **🌐 Fully Responsive** — Mobile-first layout across all sections.
- **⚡ Performance Optimized** — All images preloaded before canvas playback begins, high-quality image smoothing, and DPR-scaled canvas.

---

## 🗂️ Project Structure

```
Motion-portfolio/
└── portfolio/
    ├── public/
    │   └── sequence/          # 120 PNG frames (frame_000 → frame_119)
    ├── src/
    │   ├── app/
    │   │   ├── layout.tsx     # Root layout, metadata, Inter font
    │   │   ├── page.tsx       # Page composition
    │   │   └── globals.css    # Global styles
    │   └── components/
    │       ├── ScrollyCanvas.tsx  # Canvas scrollytelling + frame loader
    │       ├── Overlay.tsx        # Parallax text panels
    │       ├── Projects.tsx       # Selected works grid
    │       ├── WhatIDo.tsx        # Services / skills cards
    │       ├── Arsenal.tsx        # Infinite tech-stack carousel
    │       ├── AboutMe.tsx        # Bio + neural SVG graphic
    │       ├── Experience.tsx     # Work timeline
    │       └── FooterCTA.tsx      # Contact + social links
    ├── package.json
    ├── next.config.ts
    ├── tsconfig.json
    └── tailwind.config (via PostCSS)
```

---

## 🧰 Tech Stack

| Category | Technology |
|---|---|
| Framework | [Next.js 16](https://nextjs.org/) (App Router) |
| Language | [TypeScript 5](https://www.typescriptlang.org/) |
| Animation | [Framer Motion 12](https://www.framer.com/motion/) |
| Styling | [Tailwind CSS v4](https://tailwindcss.com/) |
| Icons | [React Icons 5](https://react-icons.github.io/react-icons/) + [Lucide React](https://lucide.dev/) |
| Utilities | [clsx](https://github.com/lukeed/clsx) · [tailwind-merge](https://github.com/dcastil/tailwind-merge) |
| Runtime | React 19 |

---

## 🧠 How It's Built — Key Concepts

### 🎞️ Canvas Frame Animation (`ScrollyCanvas.tsx`)

The hero section uses a sequence of **120 PNG frames** exported from a 3D/motion graphics tool. On mount, all frames are preloaded into memory. As the user scrolls, `useScroll` tracks `scrollYProgress` and `useMotionValueEvent` fires `drawFrame()` on every scroll tick — mapping the progress value to the correct frame index.

```ts
useMotionValueEvent(scrollYProgress, "change", (latest) => {
  const frameIndex = Math.floor(latest * (FRAME_COUNT - 1));
  drawFrame(Math.max(0, Math.min(frameIndex, FRAME_COUNT - 1)));
});
```

The canvas uses DPR-aware sizing so it's crisp on Retina displays.

### 🎭 Parallax Overlay (`Overlay.tsx`)

Three text panels receive independent `y` and `opacity` motion values from `useTransform`, each mapped to a different scroll range:

```ts
const y2 = useTransform(scrollYProgress, [0.2, 0.35, 0.5], ["50vh", "0vh", "-50vh"]);
const opacity2 = useTransform(scrollYProgress, [0.2, 0.3, 0.4, 0.5], [0, 1, 1, 0]);
```

### 🚀 Infinite Carousel (`Arsenal.tsx`)

Two rows animate with Framer Motion's `animate` prop — one sweeping left, one right — looping infinitely. Each row's items are tripled in the array (`[...row, ...row, ...row]`) to create a seamless loop without gaps.

---

## 🚀 Getting Started

### Prerequisites

- Node.js `18+`
- npm / yarn / pnpm

### Installation

```bash
# Clone the repository
git clone https://github.com/AnasNihal/Motion-portfolio.git

# Navigate to the project directory
cd Motion-portfolio/portfolio

# Install dependencies
npm install
```

### Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm run start
```

---

## 🌐 Deployment

This project is optimized for **[Vercel](https://vercel.com)** deployment:

1. Push your repo to GitHub.
2. Import the project on [vercel.com/new](https://vercel.com/new).
3. Set the **Root Directory** to `portfolio`.
4. Click **Deploy** — no environment variables required.

---

## 📸 Adding Your Own Frame Sequence

The canvas animation in `/public/sequence/` expects files named:

```
frame_000_delay-0.066s.png
frame_001_delay-0.066s.png
...
frame_119_delay-0.066s.png
```

To use your own animation:
1. Export your animation as an image sequence (e.g., from After Effects, Blender, or Rive) with the same naming convention.
2. Drop the PNG files into `/public/sequence/`.
3. Update `FRAME_COUNT` in `ScrollyCanvas.tsx` to match your frame count.

---

## 🎨 Customization

### Personal Info
Update the following components to reflect your own details:

| Component | What to Update |
|---|---|
| `Overlay.tsx` | Your name and taglines |
| `AboutMe.tsx` | Your bio, location, education |
| `Experience.tsx` | Your job title, company, dates, responsibilities |
| `Projects.tsx` | Your project titles, categories, images |
| `FooterCTA.tsx` | Your email, GitHub, LinkedIn, Instagram |
| `Arsenal.tsx` | Your tech stack |

### Color Scheme
The portfolio uses a blue-cyan accent palette. To change it, search and replace the following values across components:

| Token | Color |
|---|---|
| `#3B82F6` | Blue 500 (primary accent) |
| `#06B6D4` | Cyan 500 (secondary accent) |
| `#121212` | Dark background |

---

## 📦 Dependencies

```json
{
  "next": "16.1.6",
  "react": "19.2.3",
  "framer-motion": "^12.35.2",
  "tailwindcss": "^4",
  "typescript": "^5",
  "react-icons": "^5.6.0",
  "lucide-react": "^0.577.0",
  "clsx": "^2.1.1",
  "tailwind-merge": "^3.5.0"
}
```

---

## 👤 Author

**Ahammed Anas Nihal**  
Aspiring AI Engineer & Full Stack Developer 

[![GitHub](https://img.shields.io/badge/GitHub-ahmmedanasnihal-181717?logo=github)](https://github.com/ahmmedanasnihal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmmedanasnihal-0A66C2?logo=linkedin)](https://linkedin.com/in/ahmmedanasnihal)
[![Instagram](https://img.shields.io/badge/Instagram-ahmmedanasnihal-E4405F?logo=instagram)](https://instagram.com/ahmmedanasnihal)

📧 ahammedanasnihal@gmail.com

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">
  <sub>Built with ❤️ using Next.js, Framer Motion & Tailwind CSS</sub>
</div>
