# Opus Planet

A gallery of films, games and simulations people made with Claude Opus 5.6. It opens on a turning planet covered in live clips. Scroll, and the planet unwinds into a spiral.

![All the clips that cover the planet](p/all.jpg)

## Pages

- **Works**: 15 clips in full, with a filter for film, game, simulation and 3D
- **Opus 5.6**: what is new, prices, benchmarks and a code sample
- **Sonnet 5.6**: how it compares with Opus 5.6
- **Repos**: 53 open source projects, with search

## Run it

There is nothing to install or build. Clone the repo and start a local server:

```bash
git clone https://github.com/Noisyxl/Opus-Planet.git
cd Opus-Planet
python3 -m http.server 8000
```

Then open http://localhost:8000. Use a server rather than opening the file directly, because browsers can block the planet's video from a local file.

## Put it online with GitHub Pages

In the repo, open Settings, then Pages. Choose "Deploy from a branch", pick `main` and `/ (root)`, and save.

## Files

- `index.html`: the whole site, with its styles and code
- `v/`: the clips. `all.mp4` is a sheet of all 15 that drives the planet
- `p/`: still pictures for each clip

## Credits

This is a community gallery, not an Anthropic site. The clips belong to the people who made them. Open any clip on the site to find a link to the original post on X.
