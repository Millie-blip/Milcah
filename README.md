# Portfolio Website — Setup Guide

## Files
```
portfolio/
├── index.html   ← Main page structure
├── style.css    ← All styling
├── script.js    ← Animations & interactions
├── assets/      ← (Create this folder for your images)
│   └── photo.jpg, project1.jpg, project2.jpg ...
└── README.md
```

---

## How to Open in VS Code
1. Open VS Code
2. File → Open Folder → select the `portfolio` folder
3. Install the "Live Server" extension (by Ritwick Dey)
4. Right-click `index.html` → "Open with Live Server"
5. Your browser will open the site at `localhost:5500`

---

## What to Edit (search for "TODO" in any file)

### index.html
| What to change | Where to find it |
|---|---|
| Your name | `<title>`, `.nav-logo`, hero section, footer |
| "Available for" badge | `.hero-badge` |
| Hero headline | `.hero-title` |
| About text | `.about-text p` tags |
| About skills tags | `.about-tags` |
| Your photo | `.about-photo-placeholder` — replace with `<img src="assets/photo.jpg">` |
| Impact numbers | `data-target="5"` etc. on `.impact-num` elements |
| Skills cards | `.skills-grid` — edit titles, descriptions, tags |
| Projects | `.projects-grid` — edit titles, descriptions, tags, links |
| Experience | `.timeline` — add/remove `.timeline-item` blocks |
| Education | `.edu-grid` — add/remove `.edu-card` blocks |
| Contact links | `.contact-links` — update email, LinkedIn, GitHub hrefs |
| Resume link | Hero section — the "View Resume" button href |

### style.css
| What to change | Where |
|---|---|
| Accent colour | `--accent: #6c63ff;` (line ~9) |
| Background colour | `--bg: #0a0a0f;` |
| Fonts | `--font-head` and `--font-body` + the Google Fonts link in index.html |

---

## Adding Your Photo
1. Save your photo as `assets/photo.jpg` inside the portfolio folder
2. In `index.html`, find `.about-photo-placeholder` and replace it with:
   ```html
   <img src="assets/photo.jpg" alt="Your Name" class="about-photo" />
   ```
3. In `style.css`, uncomment the `.about-photo` rule (lines around 195-202)

## Adding Project Images
1. Save images to `assets/project1.jpg`, `assets/project2.jpg`, etc.
2. In each project card, replace:
   ```html
   <div class="project-img-placeholder">Project Image</div>
   ```
   with:
   ```html
   <img src="assets/project1.jpg" alt="Project Title" />
   ```

---

## Publishing to GitHub Pages (free hosting)
1. Create a GitHub account if you don't have one
2. Create a new repository (e.g. `my-portfolio`)
3. Upload all three files (`index.html`, `style.css`, `script.js`) and your `assets/` folder
4. Go to Settings → Pages → Source: Deploy from branch → `main` → `/root`
5. Your site will be live at `https://yourusername.github.io/my-portfolio/`
