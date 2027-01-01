# Gökberk Kabacaoğlu's website

The source of <https://bioflume.github.io/>: two pages of plain HTML and CSS, with no build step, JavaScript, external fonts, trackers or cookies.

| Path | What it is |
|---|---|
| `index.html` | front page: algorithms, examples, stokesia, current research focus and talk, publications |
| `bio.html` | photo, short bio, service, background |
| `gokberk-kabacaoglu-cv.pdf` | the CV; replace the file under the same name to update it |
| `style.css` | layout and colours, light and dark |
| `assets/suspension.svg` | the opening picture, drawn from a stokesia simulation |
| `assets/sorting.svg` | soft and stiff cell in a pillar array, drawn from two stokesia simulations |
| `assets/` | also the photo, the stokesia logo, icons, and `og-image.png`, shown when the link is shared |
| `media/` | the vortex movie from the stokesia website, the VesNet movie from the Imperial College talk, and figures from two papers |
| `404.html` | the page shown for a missing address |

The figures `twisters-figure.jpg` (arXiv:2304.02112) and `spindle-figure.jpg` (bioRxiv
2021.11.21.469320) keep the licence of their preprints, CC BY-NC-ND 4.0: show them whole, with
their credit lines.

To change the text, edit `index.html` or `bio.html` on github.com with the pencil button, or locally:

```bash
python3 -m http.server 8000     # preview at http://localhost:8000/
git commit -am "Website: text edited" && git push
```

To add a paper, copy one `<li>` in the publications list and change its year, link, title,
authors and journal.
