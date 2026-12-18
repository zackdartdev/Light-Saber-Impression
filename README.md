# Layering light with CSS

One element draws the blade. A white background forms its core and four cyan shadows create the glow.

## Terminal

Run these commands from the repository root.

```sh
# Python 3 · Press Ctrl+C to stop the server
python -m http.server 8000 --bind 127.0.0.1 --directory "lightsaber/public"
```

## Development notes

Open the [local preview](http://127.0.0.1:8000/teste.html). In `assets/style/style.css`, disable the 100 px shadow first, then the 5 px shadow. The larger radius spreads light across the background. The smaller one defines the edge. Check a 360 px viewport too, since the blade has a fixed width of 400 px.
