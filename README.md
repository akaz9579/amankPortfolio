# Portfolio

My personal site. It's a night sky made of particles: they spell my name, form a constellation of my projects, and react to the cursor.

It's plain HTML, CSS and JavaScript in one file (`index.html`), with three.js r128 loaded from cdnjs. There's no build step.

## Run it locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Deploy

Push this folder to a GitHub repo and import it in Vercel. Pick "Other" as the framework preset and leave the build command empty. Vercel serves `index.html` from the root.

## Where things are

- Project list: the first `<script>` in `index.html`
- The particle sky, the project easter eggs and the playground: the second `<script>`
- Poems: `poems.js`, shared by the home page and `poetry.html`. The four on the home page are the `FEATURED` list in `index.html`
- Poem images: `img/poems/<id>-banner.jpg` and `img/poems/<id>-icon.jpg`, where `<id>` is the poem's id in `poems.js`. A poem without them shows only its title

## Playground

The small star button in the nav opens it. Everything but the star leaves, and a panel of controls appears. You can place stars, planets and black holes, run the project effects, and write words in particles. The arrow button or `esc` returns to the site.

## Domain

The site runs on Vercel's free Hobby plan, so the first link is `<project>.vercel.app`.
To use your own domain, register it, then add it in the Vercel project under Settings → Domains and set the DNS records Vercel shows you.
The GitHub Student Developer Pack has included a free first-year domain from registrars like Namecheap (.me) and name.com in the past. Check the pack's current offers before you pick one, and note the renewal price.
The resume header lists amankportfolio.website, so point that domain here or update the resume once you register a different one.

The resume PDF isn't hosted here because it has a phone number on it. Add a copy without the phone number at `resume.pdf` and turn the resume button in the about section into a link to it.
