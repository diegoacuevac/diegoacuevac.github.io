# diegoacuevac.github.io

Personal website of **Diego Cueva, M.Sc.**, ornithologist and evolutionary biologist and Ph.D. candidate at Louisiana State University.

**Live site:** https://diegoacuevac.github.io

## Pages

| Page | File |
|---|---|
| Home | `index.html` |
| CV | `CV.html` (downloadable CV in `pdf/`) |
| Research | `Research.html` |
| Publications | `Publications.html` |
| Outreach | `Outreach.html` |
| Gallery | `Gallery.html` |
| Contact | `Contact.html` |

All pages share one stylesheet, `css/style.css`. Photos live in `img/photos/`.

## Updating the site

The site is plain HTML and CSS with no build step. It is published with GitHub Pages from the `main` branch, so pushing to `main` updates the live site within a minute or two.

To preview locally, open `index.html` in a browser.

### Adding photos

- Use a **3:5 aspect ratio** (landscape 5:3, e.g. 1400 × 840 px).
- Resize to about 1400 px on the long side before committing, to keep pages fast. On macOS:
  `sips -Z 1400 -s formatOptions 65 img/photos/<file>.jpeg`
- Name bird photos after the species in lowercase, e.g. `zonotrichia_capensis.jpeg`. Number outreach photos in page order (`outreach1.jpeg`, `outreach2.jpeg`, …).

## License

- **Code** (HTML, CSS, JavaScript): [MIT License](LICENSE).
- **Photos, text and CV**: © Diego Cueva, licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may reuse them for non-commercial purposes with credit. For other uses, contact dcueva4@lsu.edu.

See [LICENSE](LICENSE) for details.
