🌟 MagicLAB

MagicLAB is a web application that allows users to design, customize, and share their own magical card. Inspired by fantasy-themed games, its interface offers a simple, aesthetic, and immersive experience.

📸 Overview

The landing page includes:

✨ A main title: MagicLAB

🪄 A subtitle: "Customize your magical card and share it with the world"

🧰 A section highlighting three actions:

Design – Create the visual style of your card

Fill – Add your magical information

Share – Publish your creation

🔮 A call-to-action button: "Forge your legend" leading to design.html

🗂️ Project Structure:
/
├── index.html # Main landing page
├── design.html # Page that loads the magical card template
├── partials/
│ └── card.html # Magical card template
├── scss/
│ └── main.scss # Global SCSS styles
└── images/
├── magic-wand.png
├── pergamino.png
└── icon_share.png

🎨 Styles & Fonts

Uses SCSS for modular and maintainable styling.

Imports the Milonga font from Google Fonts for a fantasy-inspired appearance:

<link href="https://fonts.googleapis.com/css2?family=Milonga&display=swap" rel="stylesheet">

🚀 How to Use

-Clone or download the repository.
-If you need to modify styles, compile SCSS using a tool such as Sass:
sass scss/main.scss styles.css
-Open index.html in your browser to access the landing page.
-Navigate to design.html to load and customize the magical card.

🔧 Technologies Used
-HTML5
-SCSS
-Google Fonts
-Partial template loading (depending on your build system)

📄 HTML Files
index.html

Landing page that introduces the project and guides the user to start designing.

design.html

Loads the magical card template:
<load src="./partials/card.html" />

💡 Future Improvements

Add real-time editing using JavaScript.
Allow exporting cards as images or PDFs.
Implement animations or sound effects.
Improve mobile responsiveness.
