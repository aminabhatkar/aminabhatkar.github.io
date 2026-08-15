# aminabhatkar.github.io

Personal site for Amina Bhatkar, Data Engineer. Live at **https://aminabhatkar.github.io**

Single static HTML file. No framework, no build step, no dependencies beyond a Google Fonts link and a few brand icons from a CDN. Push to `main` and GitHub Pages serves it.

## Structure

```
index.html                        the entire site
assets/portrait.jpg               hero portrait, 900x900
assets/Amina-Bhatkar-Resume.pdf   linked from the hero button and the footer
.gitignore
README.md                         this file
```

## Local preview

Open `index.html` in a browser. That is the whole workflow.

## Deploying

Any push to `main` republishes the site within a minute or two.

## Sections

Hero, selected work (seven projects, Kokanipedia first), experience, about, education and certifications, contact.

The top two projects have case studies that expand in place: problem, constraint, what I built, decisions I'd defend. Above 1100px an expanded card spans the full grid row and the case study reads in two columns.

## Conventions

Rules this site follows, worth keeping if you edit it:

- **The TCS platform and the LTI client are never named.** Use "an internal business continuity platform" and "a Swedish oil and gas major".
- **Every number has a basis you could reconstruct.** 300+ source tables, 200+ tickets within SLA, 92% recognition accuracy from the IRJET paper. No unmeasured percentages.
- **No em dashes in prose.** They read as machine-written. Use a colon, a comma, or split the sentence. Date ranges are fine.
- **The résumé filename is stable.** Replacing `assets/Amina-Bhatkar-Resume.pdf` updates both links with no markup change.

## Notes for future edits

- Theme switching rewrites CSS custom properties at runtime. Anything that reads a resolved colour in JavaScript must not write it back as an inline literal, or it stops following the theme. The hero letter animation had this bug.
- Grid tracks use `minmax(min(<N>px, 100%), 1fr)`. The inner `min()` lets a track shrink below its floor and is what keeps narrow phones from scrolling sideways.
- Brand icons are inverted in dark mode with a CSS filter rather than by swapping the source.
