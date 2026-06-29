# Liberia Rebuilding Party — Static Website

A fully responsive, frontend-only website for The REBUILDERS.

## How to run

### Option A — VS Code "Go Live" (Live Server extension)
1. Open this folder in VS Code.
2. Install the "Live Server" extension by Ritwick Dey (one-time setup).
3. Right-click `index.html` -> "Open with Live Server".

### Option B — Just open in a browser
Double-click `index.html`. (The Google Map iframe and Google Fonts need internet.)

### Option C — Python
```
python3 -m http.server 5500
```
Then visit http://localhost:5500

## Folder structure
```
.
|-- index.html         Home
|-- about.html         About the party
|-- pillars.html       The 7 Cardinal Pillars
|-- leadership.html    Leadership team
|-- contact.html       Contact + map
|-- css/styles.css     All styles (design system)
|-- js/script.js       Mobile nav + form
|-- assets/            Logo, hero, leadership, community images
```

## Editing
- Brand colors live in `css/styles.css` under `:root`.
- Replace photos in `/assets` keeping the same filenames.
- The site is fully responsive (mobile, tablet, desktop).

Rain or Shine, Rebuild Liberia.
