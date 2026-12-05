# Saltwater Building Co: redesign

A new, separate design for the Saltwater Building Co site (Ucluelet, BC). Same text and contact details as the
current site in the `danstewart5/saltwater-builder` repo, with a completely new layout, fonts, colours and CSS.
The current Saltwater site and the Jess-Thetics site are not touched.

Plain HTML/CSS/JS, one page, no build step. Open `index.html` in a browser, or serve this folder.

```
index.html               the whole page (mobile-first CSS inline)
images/opener-coast.svg  stand-in for the hero photo (swap for Chris's best finished home)
favicon.svg
screenshots/             before/after at phone width (390px)
```

Page order: top line with phone → masthead (centred logo, split menu) → full-screen photo with the name →
swipeable builds strip → before/after slider → Now building (Rising Tide) → How we build (numbered timeline) →
Built for the West Coast → services list → where we build + why → client review → 3-step quote form →
quick answers → footer.

## Still to swap in

`<body class="draft">` shows yellow "to confirm" tags. The same items as the current site still need Chris:
hero photo, project photos, a matching before/after pair, Rising Tide photo and updates, real reviews,
business email, the 2-5-10 warranty, and the wording of the new **Permits** step (written fresh for the timeline).

Photo stand-ins are `<div class="pic …">` blocks. Replace each with
`<img src="images/name.webp" alt="what it shows" loading="lazy">` at the same aspect ratio.
For the before/after, both images go inside `#compare` (the second one keeps the `compare-after` class).

## Quote form

Same Netlify form as the current site (`name="quote"`, same field names, goes to `/thanks.html`), split into three
steps: project type → timeline → contact. Without JavaScript all three steps show as one form.

## Before moving it live

This folder sits in the jess-thetics repo only because that is the repo this work session could write to.
Copy the folder into the Saltwater repo (or its own Netlify site) before launch. It has a `noindex` tag.
