# The Fadnavis years

An interactive website showing 22 projects and schemes from Devendra Fadnavis's terms as Chief Minister of Maharashtra (2014–2019, and since December 2024), including work started in one term and opened in another.

It uses the style of a music-discovery app:

- **Disc stack:** each project is an illustrated disc in a 3D stack, ordered by date. Drag, scroll or use the arrow keys to move through it.
- **Connections view:** tap the front disc to see the projects linked to it (shared region, network or purpose). Tap any linked disc to follow the thread.
- **Timeline:** the waveform runs from 2014 to today. Bright bars are months when Fadnavis was Chief Minister, and the pink playhead marks the selected project. Click it to jump, or press play to step through every project.
- **Details:** milestones (marked by whether he was CM, Deputy CM or neither at the time), key figures, who builds or runs the project, notes and sources.

## Run it

It is a single self-contained file. Open `index.html` in a browser.

## Deploy

The site is set up for Netlify continuous deployment. `netlify.toml` tells Netlify there is no build step and to publish the repo root. Once the repo is linked to a Netlify site, every push to `main` redeploys it automatically.

## Sources and disclaimer

Every figure comes from news reports and government releases, linked in the page under **Sources** and in each project's detail panel. Money figures are as reported at the time; MoU values are pledges, not money invested.

This is an independent, unofficial compilation. It is not affiliated with the Government of Maharashtra or any political party.
