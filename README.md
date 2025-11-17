#InFurno-Where Design Meets Comfort

🚀 Overview

InFurno is a modern, fully responsive interior design website built using HTML, CSS, and Vanilla JavaScript. The website features smooth scroll animations, a banner with continuous zoom effects, a responsive navigation bar with hamburger menu, gallery layouts, animated featured slider, partners slider, and elegant theme styling.

This project focuses on clean UI, professional layout, and realistic animations suitable for interior design studios.

✨ Features 🧭 Responsive Navigation

Fixed top navigation bar

Hamburger menu for mobile

Smooth hover transitions

🎥 Animated Hero Banner

Continuous slow zoom animation

Centered heading & call-to-action button

🖼️ Gallery Section

8-card grid layout (4 top, 4 bottom)

Clean hover effects

Mobile-friendly 2-column layout

⭐ Featured Designs Slider

Smooth left-to-right infinite slideshow

No blank gaps or fast movement

🤝 Partners Slider

Horizontal auto-scroll animation

Smooth transition & uses your real images

💬 Testimonials

Grid layout

Card hover effects

📬 Contact Form

Clean inputs

Styled submit button

🎞️ Scroll Reveal Animations

Each section supports animations:

reveal-up

reveal-left

reveal-right

reveal-bottom Triggered only when the section enters viewport.

🛠️ Tech Stack

HTML5

CSS3

JavaScript (Vanilla)

📁 Folder Structure InFurno/ │── index.html │── style.css │── script.js └── images/ ├── gallery images… ├── partner logos… ├── banner image… └── other assets…

🔧 Installation

Clone the repository:

git clone https://github.com/yourusername/InFurno.git

Navigate into the folder:

cd InFurno

▶️ How to Run

Simply open index.html in any browser:

Right Click → Open With → Chrome/Firefox/Edge

Or launch using VS Code Live Server.

🎨 Animations Used Reveal Animations

These classes animate on scroll:

.reveal-up

.reveal-left

.reveal-right

.reveal-bottom

Controlled by JS:

const reveals = document.querySelectorAll(".reveal");

function revealOnScroll() { reveals.forEach((el) => { const rect = el.getBoundingClientRect(); if (rect.top < window.innerHeight - 100) { el.classList.add("show"); } }); }

window.addEventListener("scroll", revealOnScroll); revealOnScroll();

Banner Animation

Continuous slow zoom using CSS keyframes.

Sliders

Featured Slider → left scrolling

Partners Slider → smooth horizontal auto-scroll

📱 Responsive Design

Navbar aligns right on desktop

Hamburger icon appears top-right on mobile

Gallery adjusts to 2 columns

Text and content font sizes optimized

📜 License

This project is free to use for educational & personal purposes.
