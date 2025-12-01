# **🕰️ Tube Clock**

A high-fidelity, retro-futuristic digital clock simulation built with web technologies.

The **Tube Clock** is a web-based experiment that recreates the aesthetic of vintage Nixie tube displays and vacuum tube electronics. It leverages advanced CSS3 rendering techniques—including complex shadows, gradients, and blend modes—to achieve a photorealistic glass and neon effect without relying on static image assets for the clock components.

## **✨ Key Features**

* **Photorealistic Rendering:**  
  * **Procedural Textures:** Uses SVG filters (feTurbulence) to generate a dynamic "noise" grain, giving the background and components a tactile, gritty feel.  
  * **Advanced Lighting:** extensive use of CSS box-shadow and drop-shadow to simulate neon glow, glass reflections, and ambient occlusion.  
  * **Glass Simulation:** techniques involving opacity and semi-transparent gradients create the illusion of curved glass tubes.  
* **Interactive & Dynamic:**  
  * **Real-time Timekeeping:** Displays the current time (12-hour format with AM/PM) and date (MM/DD/YY).  
  * **Power Toggle:** An interactive button on the base allows users to switch the clock "On" and "Off," triggering a CSS-based state change that dims the filaments and stops the electrical animation.  
* **Responsive Design:**  
  * Built using fluid units (vh, vw, em), allowing the clock to scale gracefully across different screen sizes while maintaining its intricate proportions.

## **🛠️ Technical Stack**

This project is built using vanilla web technologies, ensuring high performance and no build-step dependencies.

* **HTML5:** Semantic structure defining the physical components (pipes, rods, wires, filaments).  
* **CSS3:** The powerhouse of the project.  
  * **CSS Variables:** Used for consistent color theming (Filament amber, Neon orange, etc.).  
  * **Animations:** Keyframe animations for the "electric overlay" and startup flicker effects.  
  * **Clip-paths:** Used to shape complex geometries like the metal rods and pipe casings.  
* **JavaScript (ES6):**  
  * Handles the Date object manipulation.  
  * Manages the DOM updates for the digital display segments.  
  * Controls the power state toggle logic.

## **🚀 Getting Started**

Follow these instructions to get a local copy of the project up and running.

### **Prerequisites**

* A modern web browser (Chrome, Firefox, Safari, Edge) that supports CSS3 advanced features.

### **Installation**

1. **Clone the repository:**  
   git clone \[https://github.com/Gildarts-Clive/tube-clock.git\](https://github.com/Gildarts-Clive/tube-clock.git)  
2. **Navigate to the project directory:**  
   cd tube-clock  
3. **Launch the project:**  
   * Simply double-click index.html to open it in your default browser.  
   * *Optional:* Use a live server extension (like Live Server for VS Code) for the best experience during development.

## **🎨 Customization**

The visual style of the clock is heavily parameterised using CSS Variables. You can easily tweak the color scheme by editing the :root (or body) block in style.css.

**Key Variables:**

body {  
    /\* Glow Colors \*/  
    \--\_bloom: \#fcfbf9; /\* Core white brightness \*/  
    \--\_y1: \#fae8a5;    /\* Inner yellow glow \*/  
    \--\_o1: \#ff8f0c;    /\* Primary orange neon \*/  
    \--\_o2: \#e74702;    /\* Secondary reddish-orange \*/  
    \--\_o3: \#b32801;    /\* Deep red ambient glow \*/

    /\* Material Colors \*/  
    \--mw1: \#d0d5d7;    /\* Metal/Chrome reflection highlights \*/  
}

Change \--\_o1, \--\_o2, and \--\_o3 to creates blue, green, or cyberpunk purple variants of the clock\!

## **📂 Project Structure**

.  
├── index.html          \# Main application structure and SVG filters  
├── style.css           \# All visual styling, gradients, and animations  
├── main.js             \# Time calculation logic and DOM manipulation  
└── image\_92fb60.jpg    \# Preview image for documentation

## **📄 License**

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

*Created with ❤️ and a lot of CSS box-shadows.*