# Iaslf ThreeJS Slider

A stunning, interactive WebGL-based image slider built with **Three.js** and Vanilla JavaScript. It features an infinite loop layout, smooth momentum scrolling, dynamic distortion effects based on scroll velocity, and seamless touch/drag interactions.

<img width="1920" height="1080" alt="Screenshot 2026-02-26 163341" src="https://github.com/user-attachments/assets/6a776741-785b-44fb-b6b1-c400f23aa08c" />

## 🌟 Features

- **WebGL Image Rendering:** Uses `THREE.PlaneGeometry` and `THREE.TextureLoader` to display high-quality images inside a 3D space.
- **Scroll Momentum & Easing:** Buttery smooth scrolling experience with built-in momentum friction.
- **Velocity-Based Distortion:** A custom vertex shader effect bends and distorts the planes dynamically depending on the speed of your scroll or swipe.
- **Infinite Looping:** The images continuously loop forward and backward without ever hitting an end.
- **Cross-Platform Controls:** Full support for mouse wheel, click-and-drag, and mobile touch swipe events.
- **Smart Loading Manager:** A built-in loading overlay that completely hides the 3D canvas until all textures are loaded and the GPU shaders are pre-compiled, ensuring zero stuttering or initial lag upon entry.
- **Modern ES Modules:** Adheres to modern Javascript standards by importing Three.js via an Import Map.

## 🚀 Getting Started

### Prerequisites

You simply need a modern web browser to view this project locally. Because it uses ES Modules (`import * as THREE from 'three';`), you must serve the files using a local web server (opening the `.html` file directly via `file://` will cause CORS/module errors).

### Installation & Setup

1. **Clone or Download** the repository to your local machine.
2. **Start a Local Server**:
   You can use any local server tool. If you have Node.js or Python installed, you can use one of the following commands in the project directory:

   *Using Node (via npx/serve):*
   ```bash
   npx serve .
   # or
   npx live-server
   ```

   *Using Python:*
   ```bash
   python -m http.server 8000
   ```

   *Using VS Code:*
   Simply install the **Live Server** extension, right-click `index.html`, and select "Open with Live Server".

3. **Open your browser** and navigate to `http://localhost:8000` (or the port provided by your server).

## 📂 File Structure

- **`index.html`**: The main entry point. Sets up the canvas, the loading screen, and the Import Map for Three.js.
- **`styles.css`**: (Not shown, but referenced) Contains the core styling for the UI overlays (titles, slide counters) and canvas positioning.
- **`script.js`**: The core application logic. It initializes the Three.js scene, calculates the layout mathematics for the infinite slider stack, manages the `THREE.LoadingManager`, and tracks mouse/touch event data to manipulate the vertex distortion.
- **`assets/`**: The folder containing all the high-quality textures/images `img (1).jpg` through `img (10).jpg`.

## ⚙️ Configuration (`script.js`)

At the top of `script.js`, you'll find a `config` object that controls the physics and aesthetics of the slider. You can easily tweak these to change the feel of the application:

```javascript
const config = {
    minHeight: 1,               // Minimum height of a plane
    maxHeight: 1.5,             // Maximum height of a plane
    aspectRatio: 1.5,           // Width-to-Height ratio of the planes
    gap: 0.05,                  // Vertical spacing between images
    smoothing: 0.05,            // Camera interpolation smoothness
    distortionStrength: 2.5,    // Max vertex bend intensity
    distortionSmoothing: 0.1,   // How quickly the bend returns to normal
    momentumFriction: 0.95,     // Speed at which the slide slows down
    /* ... and more! */
};
```

## 🛠️ Built With

- **HTML5 & Vanilla CSS**
- **JavaScript (ES6+)**
- **[Three.js](https://threejs.org/) (r155)** - JavaScript 3D Library

## 📝 License

This project was built for experimental WebGL capabilities and modern UI/UX design structures. Feel free to fork, learn from, and adapt the code for your own creations!
