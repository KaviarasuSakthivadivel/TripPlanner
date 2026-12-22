# TripPlanner

Static single-page itinerary for the LA and Desert trip.

## Layout

```
public/index.html   # the page (self-contained, no build step)
render.yaml         # Render Blueprint for the static site
```

## Deploy on Render

Either use the Blueprint (`render.yaml`), or create a **Static Site** manually with:

- Build Command: *(empty)*
- Publish Directory: `public`

## Preview locally

```
python3 -m http.server --directory public 8000
```
