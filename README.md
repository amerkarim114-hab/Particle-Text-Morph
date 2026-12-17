<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Particle Text Morph

A sphere of 9,000 particles that flies into any word you type, holds it for four seconds, then falls back into a sphere. Built with HTML, CSS and JavaScript using Three.js and GSAP.

**Live:** see the repo's GitHub Pages link.

## Credit
The idea and the `morphToText` approach (loop over the position array, tween each coordinate with GSAP, return to a circle after 4 seconds) come from the reel "Morphing Particles To Text" by **Codewithayansh** on Facebook: https://www.facebook.com/reel/1787585205726772/

The reel only shows `morphToText`. The rest (sphere, text sampling, colors, page layout) was written for this project. A commenter on the reel (Bilal Guerrouj) posted a separate Happy New Year HTML snippet. It does not show the particle effect, so none of it is used here. Not affiliated with the original creator.

## Run
Open `index.html` in a browser, or serve the folder with any static server. Needs an internet connection for the two CDN scripts.

By Amer Karim.
