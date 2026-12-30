# mfaresslimani.github.io

Personal site of Mohamed Fares Slimani: mobile engineer, AI researcher, university instructor.

- `index.html`, `home.css`, `home.js`: the home screen, styled as a phone OS ("Tsuki OS"). Widgets show who I am; each app icon opens a window (about, experience, research, toolbox, projects). Deep links such as `#experience` open the matching app. The wallpaper is a retinal vessel tree drawn on load.
- `research/`: a separate, minimal research page (no OS theme) with the academic CV as PDF.
- `work/`: all projects, with filters (uses `styles.css` and `script.js`).
- `work/zakat.html`, `work/french-touch.html`, `work/optica.html`, `work/ma-tayassar.html`: case studies with small live demos (`demos.js`).

Plain HTML, CSS and JavaScript. No build step.

```bash
python -m http.server 8080
```
