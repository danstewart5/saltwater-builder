# Client site styles

A record of how each client site looks, so no two sites end up sharing a layout.

**Before building any new client site, read this file and pick a layout, nav, hero pattern, fonts, palette,
button style and section order that does not match any site listed here.** Then add the new site to this file
in the same format.

Quick check for a new site. It must differ from every entry below on:
- hero pattern (split headline and photo / full-screen photo with name / photo mosaic with name tile / something else)
- nav pattern (logo left with links right / centred logo with split menu / bottom tabs and side rail / other)
- heading font *and* body font
- button shape (square uppercase / pill / plank / clipped tag / other)
- the first three sections after the hero

---

## Keen Falcon (agency's own site, keenfalcon.ca)

Not recorded yet. There's no keenfalcon folder in any repo this work session could open, and keenfalcon.ca was
blocked from the session's network. Fill this in from the keenfalcon source. Until then, treat the
**Saltwater (current)** entry below as the Keen Falcon house pattern. Keen Falcon built that site, and it's the
look the redesign was asked to move away from.

## Saltwater Building Co: current site / option 1 (built by Keen Falcon)

- **Where:** `danstewart5/saltwater-builder` repo, `index.html` (live site, not changed)
- **Layout:** full-width bands with content on a 1160px column; mostly 4-column ruled grids
- **Nav:** sticky bar, square logo badge left, links right, filled "Request a quote" button; links hide on phones
- **Hero:** split: eyebrow, huge uppercase headline ("Built for the wild side of the coast."), lead, two buttons, coordinates; photo beside it (stacks under on phones)
- **Fonts:** Archivo (extra-wide, uppercase headings), Public Sans (body), IBM Plex Mono (eyebrows, labels)
- **Colours:** fog #EEF2F1, deep-water ink #0F2226, Pacific teal #1D5A66, cedar #B0703F (sparingly), has dark mode
- **Buttons:** 4px radius, uppercase wide display font, teal fill or ink outline
- **Components:** facts strip, pinned scroll story (from Brix), filter chips, layered wall card, phone call bar, Ask chat bubble (from Ask Jess / Smith Orthotics)
- **Section order:**
  1. Sticky header
  2. Split hero (headline + buttons + photo)
  3. Facts strip (4 columns)
  4. Featured build (dark band: photo, spec list, update log)
  5. Scroll story (pinned crossfade, 4 stages)
  6. Services (4-column ruled grid with icons)
  7. Projects (filter chips + uneven 12-column grid)
  8. Why us (4 cards)
  9. How we build (text + wall-layers card)
  10. Areas (4-column ruled list with coordinates)
  11. Process (4 numbered columns)
  12. Testimonial
  13. Quote (contact list beside one long form)
  14. Footer, mobile call bar, Ask Saltwater chat bubble

## Saltwater Building Co: option 2 (redesign)

- **Where:** `saltwater-redesign/` in this repo (separate copy; the current site above is unchanged)
- **Layout:** mobile-first single column; photos lead; desktop adds a two-column split only in a few bands
- **Nav:** thin dark top line with tap-to-call phone, then masthead with the **logo centred** and the menu **split left/right**. On phones: "Menu" left, logo centre, "Quote" right, with a drop-down sheet
- **Hero:** full-screen photo (100svh) with the business name set huge over it, italic tagline and a "See our work" cue at the bottom. **No headline-and-button block**
- **Fonts:** Zilla Slab (headings, slab serif), Karla (body). No monospace
- **Colours:** weathered cedar #9A6440, ocean slate #2F4550 / #1E2C33, fog grey #E4E5E1, driftwood #BBA88D / #DCD0BE
- **Buttons:** "plank": square corners, sentence case, slab font, cedar fill with a darker 4px bottom edge (outline version in slate)
- **Components:** swipe strip of builds (scroll-snap) with counter, before/after drag slider, dashed vertical timeline with round numbered stops, striped wall cross-section, services list you tap open, areas as cedar-edged rows, 3-step quote form with progress bar and tile choices, quick answers list you tap open (replaces the chat bubble)
- **Section order:**
  1. Top line (phone + licence)
  2. Masthead (centred logo, split menu)
  3. Full-screen photo with the name over it
  4. Builds strip, swipe sideways
  5. Before/after slider + stage notes
  6. Now building: Rising Tide (full-width photo + slate panel)
  7. How we build: numbered timeline 01–05 (consult → design → permits → build → walkthrough)
  8. Built for the West Coast (rain figure, wall section, weather / salt air / remote sites)
  9. Services list you tap open
  10. Where we build + why clients build with us (one stacked section)
  11. Client review (driftwood band, centred)
  12. Quote request in 3 steps (project → timeline → contact)
  13. Quick answers
  14. Footer

## Saltwater Building Co: option 3 ("field notes")

- **Where:** `saltwater-option3/` in this repo (separate copy; nothing else changed)
- **Layout:** mobile-first; rounded panels (14px) on a sand page; desktop adds a fixed left rail and a few two-column bands
- **Nav:** **bottom tab bar on phones** (Work · How · Call · Quote, with Quote in orange); **left side rail on desktop**, logo at the top of the rail. Highlights the section on screen
- **Hero:** **photo mosaic**: the business name sits in a solid kelp-green tile inside a grid of project photos, with the tagline in italic under it. No buttons
- **Fonts:** Fraunces (headings, soft high-contrast serif), Figtree (body)
- **Colours:** kelp green #24382F / #18261F, sea glass #A9C8BC / #D7E6DF, sand #EFE6D6 / #E2D5BF, buoy orange #D9622B
- **Buttons:** "tag": orange (or kelp) with a clipped arrow-point right edge; pill toggles for before/after and steps
- **Components:** project chooser (tap to open, links pre-fill the quote), stacked numbered project files, before/after toggle (not a slider), build diary with sticky photo, tabbed stepper with progress meter, "weather report" readouts, simple SVG coast map with numbered pins, fill-in-the-blanks quote sentence, plain Q&A list
- **Section order:**
  1. Phone top strip (logo + phone) / desktop side rail
  2. Photo mosaic with the name tile
  3. Pick your project (4 project types you tap open)
  4. Stacked project files (01–04, before/after toggle on the first)
  5. Build diary: Rising Tide
  6. How we build: tabbed stepper 1–5
  7. Built for the West Coast: weather report readouts + wall layers
  8. Where we build (map) + why (4 tiles)
  9. Client review between two rules
  10. Quote: fill in the blanks
  11. Good questions
  12. Footer, bottom tab bar (phones)

## Jess-Thetics Beauty Spa

- **Where:** this repo, `preview-aae3305071685c/` (private preview; root `index.html` is a coming-soon page)
- **Layout:** multi-page (home, services, Happy Feet, Seniors, gift cards, about, contact, book); 1180px container, generous soft spacing, no dark sections except one CTA band
- **Nav:** logo left, text links right, round menu button on phones, fixed bottom quick-action bar on phones
- **Hero:** split: logo mark, eyebrow, serif headline with an italic word ("Unhurried care, *one guest* at a time."), lede, two pill buttons, quiet text link; tall photo beside it with a lotus badge
- **Fonts:** Cormorant Garamond (headings, italic accents), Inter (body), Caveat (handwritten touches)
- **Colours:** ivory #FBF8F4, linen #F3EEE7, stone #E3D9CD, latte #D9C6B3, sage-mist #E9EEE8, sage #A3B09A, champagne gold #B39257, warm grey text #4A4440
- **Buttons:** pills (999px radius), latte fill or outline
- **Components:** service finder, reveal-on-scroll, "take a breath" moment, Ask Jess chat button, Supabase multi-step booking
- **Section order (home):**
  1. Header
  2. Split hero
  3. "Not sure what to book?" finder
  4. "A quiet room" studio
  5. "Make a morning of it"
  6. "Give someone" gift cards
  7. "From the chair" (reviews)
  8. "Ready for a little quiet?" CTA band
  9. Footer + phone bottom bar

## Other client sites (not recorded yet)

These are in separate repos that this work session couldn't open. Add each one before building the next site:
`smith-orthotics`, `Brix-interiors`, `sweetspot-bakeshop`. Brix is the source of the pinned scroll story,
"why choose" cards and service-area grid reused in the current Saltwater site, so expect overlap there.
