# Saltwater Building Co: option 3 ("field notes")

A third, separate design for Saltwater Building Co, to show Chris alongside option 1 (current site) and
option 2 (`saltwater-redesign/`). Same text and contact details; new layout, fonts, colours and CSS.
Nothing else in the repo is changed.

Plain HTML/CSS/JS, one page, no build step. Phone-first; tested at 390px and 1280px.

- **Nav:** bottom tab bar on phones (Work · How · Call · Quote); left side rail on desktop
- **Opener:** photo mosaic with the business name as one tile
- **Order:** project chooser → stacked project files (with a before/after toggle) → Rising Tide build diary →
  How we build (tabbed stepper: consult, design, permits, build, walkthrough) → Built for the West Coast →
  map of where we build + why → review → fill-in-the-blanks quote form → good questions → footer
- **Quote form:** one sentence with blanks to fill in. Same Netlify form name (`quote`) and field names as the other
  options. Tapping a project type, or the commercial button, fills in the first blank.

Photo stand-ins are `<div class="shot …">` blocks; swap each for an `<img>`. `<body class="draft">` shows the
yellow "check" tags (same list as the other options, plus the new Permits wording).
