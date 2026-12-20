# Manish Timsina · portfolio

A static site, no build step.

- `index.html`: the 3D Kathmandu Valley you fly through by helicopter (three.js from a CDN).
- `os.html`: "Manish OS", the quick-look version of the portfolio.
- `assets/`: photos.

Run locally: `python3 -m http.server 4321`, then open http://localhost:4321

Deploy: import this repository in Vercel. Framework preset "Other", no build command, output directory is the repository root.
