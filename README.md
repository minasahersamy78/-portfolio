# Mina Saher | AI Engineer portfolio

Personal portfolio site, live at **https://minasaher.dev**.

A single static page (`index.html`, no build step) with a project spotlight, a small “ask my portfolio” search, skills, education and a contact form that opens the visitor’s email app.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: HTML, CSS and JavaScript |
| `photo.jpg` | Hero portrait |
| `mina.jpg` | Square image used for social link previews |
| `404.html` | Custom not-found page |
| `robots.txt`, `sitemap.xml` | Search engine hints |
| `CNAME` | Custom domain for GitHub Pages |

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Hosted with GitHub Pages from the `main` branch (root). Push to `main` and the site updates.

## Updating projects

Projects live in the `P` array near the bottom of `index.html`. Each entry has a title, category (`c`), tags, a short summary, bullet points, search keywords (`k`) and an optional repo name (`r`).
