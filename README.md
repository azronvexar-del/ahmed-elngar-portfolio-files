# Ahmed M Elngar — Portfolio (Files Variant)

A variant of Ahmed's mobile-only Flutter portfolio where the **Projects section
looks like three project files/folders stacked on top of each other**.

- The current live portfolio is untouched — this folder is a separate copy.
- Each project (StyliQ, Metro App, FitLife) is a tilted folder/file card with
  a folder tab (`styliq.app`, `metro.app`, `fitlife.app`), its name, tagline,
  stack chips, and a thumbnail of its real first screen.
- Clicking/tapping a file brings it to the front with an "opening" animation,
  marks it as the open file, selects that project in the journey below, and
  smoothly scrolls down to it ("when I press, I go to it").
- The existing journey is unchanged: real screenshots, 4 steps per project,
  thumbnails, Back/Next, and GitHub links.
- Everything else is identical to the current version: ~2.4s skippable intro,
  general Flutter hero visual, short name only (Ahmed M Elngar / أحمد النجار),
  English/Arabic RTL toggle, skills, training, and contact.
- Keyboard accessible (real `<button>`s, focus is kept on the opened file),
  responsive with no horizontal overflow, and respects
  `prefers-reduced-motion`.

## Run it

It's a single static file — just open `index.html` in a browser, or serve the
folder with any static host (GitHub Pages, Vercel, etc.). No build step.
Project screenshots are inlined as data URIs, so the file works standalone.
