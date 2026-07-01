# 📄 Dynamic Landing Page (Udacity Project)

A professional, responsive landing page featuring a dynamically built navigation menu, smooth-scrolling behavior, and active section highlighting. This project was completed as part of the **Udacity Front-End Web Developer Nanodegree**.

---

## 🛠️ Built With

- **HTML5:** Semantic markup structure.
- **CSS3:** Custom layouts, transitions, custom properties, and responsive design.
- **Vanilla JavaScript (ES6+):** Dynamic DOM creation, event listening, and performance-optimized scroll behaviors.

---

## ✨ Features & Functionality

### 1. Dynamic Navigation Menu
*   The navigation bar is generated dynamically using vanilla JavaScript by querying the document for sections. This ensures that adding or removing sections in the HTML automatically updates the navigation menu.

### 2. Active Section Highlighting
*   Uses a scroll event listener coupled with element position checks (`getBoundingClientRect`) or the `IntersectionObserver` API to detect which section is currently active in the viewport.
*   The navigation menu link and the corresponding section are styled with a distinct active state class for clear visual feedback.

### 3. Smooth Scrolling Behavior
*   Clicking on any navigation link scrolls the page smoothly to the target section using the JavaScript `element.scrollIntoView({ behavior: 'smooth' })` API.

### 4. Responsive & Mobile-Friendly Layout
*   Optimized layout transitions for mobile, tablet, and desktop viewports using CSS media queries and flexbox layouts.

---

## 🎓 Core Concepts Learned

- **DOM Manipulation:** Creating, editing, and appending elements dynamically in JavaScript (`document.createElement`, `appendChild`).
- **Web Events:** Attaching event listeners (`scroll`, `click`) and optimizing event performance.
- **Client-side Routing / Navigation:** Creating smooth, accessible in-page navigation anchors.
- **Responsive Layout Design:** Styling for varied screen resolutions and testing layouts.

---

## 🚀 How to Run the Project

1. Clone or download this project folder.
2. Open `index.html` in your browser.
   * Double-click on `index.html` in your file explorer.
   * Or, run a local development server for the best experience (e.g. using Python):
     ```bash
     python3 -m http.server 8000
     ```
     Then open `http://localhost:8000` in your web browser.
