# FMC — How to Approach an Attempt (website)

A single-page static site of the DR/HTR Fewest Moves approach, after the methods of
**Wen**, **Jay McNeill**, and **Radek B**.

## Run it
Just open `index.html` in any browser. No build step, no dependencies.

(Fonts load from Google Fonts, so the first load looks best with an internet
connection. Offline, the browser falls back to system serif/mono — still readable.)

## Files
```
index.html        the page (all content + structure)
css/styles.css    theme: warm earthy-tan background, deep teal accents
js/main.js        scroll reveal, mobile menu, active-section nav
```

## Edit
- Colours live as CSS variables at the top of `css/styles.css`
  (`--paper` = background, `--teal` = accent green, `--amber` = warning accent).
- Each numbered `<section>` in `index.html` is one topic; add/remove freely.
- The worked example is in the `.example` block near the bottom of `index.html`.

## Deploy
Drop the whole folder onto any static host (Vercel, Netlify, GitHub Pages) —
it's all static files.

## Notes
- Yuri's "ethos" callout from the PDF version has been removed.
- Section 09 ("Radek's twin-HTR theory") is the added twin-HTR section. It is
  attributed to Radek B based on the twin-HTR discussion in your Discord; if
  "Rabek" refers to a different person/theory, swap the content in that section.
