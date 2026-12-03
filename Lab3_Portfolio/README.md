# Lab 3 - Responsive Portfolio Website

**Student:** Poorvi Badgujar

## Description
This project upgrades my Lab 2 portfolio into a modern, responsive website using
HTML5 and CSS3. It has these sections: Header, Hero, About, Skills, Projects,
Contact and Footer.

### Improvements made
- **Hero:** colour-changing animated "Full Stack Developer" text, profile photo on the right
- **Layout:** Flexbox (navbar, hero, form) and CSS Grid (facts, skills, projects)
- **Responsive:** content reflows on small screens (text above image, grids become one column)
- **Design consistency:** CSS variables for colours, Poppins font, equal spacing
- **Interactive:** hover effects on buttons, links, skill cards and project cards, smooth transitions
- **Content:** more skills, 3 project cards, extra About details

## Folder structure
```
Lab3_Portfolio/
├── index.html
├── css/style.css
├── images/profile.jpg
└── README.md
```

## How to view
Open `index.html` in any browser (double-click it).

## Steps to view responsive behavior
1. Open `index.html` in Chrome or Edge.
2. Press `F12` (or right-click > Inspect) to open Developer Tools.
3. Press `Ctrl + Shift + M` to turn on Device Toolbar.
4. Choose a device, or drag the width, and watch the layout change.

### Breakpoints tested
| Width | Device | Behavior |
|-------|--------|----------|
| above 1024px | Desktop | Hero text left, image right; 3-column grids |
| 769px - 1024px | Tablet | Smaller text; skills and projects in 2 columns |
| up to 768px | Mobile | Hero stacks (text above image); all grids in 1 column |
| up to 480px | Small phone | Smaller fonts and spacing |

## Technologies
HTML5, CSS3 (Flexbox, Grid, animations, media queries, rem / % units)
