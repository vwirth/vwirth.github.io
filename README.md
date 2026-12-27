Personal homepage of Vanessa Wirth, served by GitHub Pages. Plain HTML and CSS, no build step.

- `index.html`: homepage, one screen with its own styles. The background video and its still image are `images/bridge-{light,dark}.{mp4,jpg}`; the video is not loaded when the visitor prefers reduced motion or saves data.
- `work.html`, `publications.html`, `cv.html`: subpages that share `stylesheet.css`.
- `maroon.html`, `nfcalib.html`, `sharpy.html`: project pages with their own asset folders.
- `fonts/`: Hanken Grotesk (homepage and subpages); Noto Sans and Varela Round (project pages). All SIL OFL.
- Preview locally with `python3 -m http.server`.

The paper list on `work.html` is adapted from [Jon Barron's website](https://github.com/jonbarron/jonbarron_website).
