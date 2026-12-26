# The Backlog

Tara's recipe site: saved recipes from Instagram reels, with step photos, a cook mode and a print view.

Live on GitHub Pages from the `main` branch.

## Files

- `index.html` is the whole app (styles, recipe data and script in one page).
- `img/` holds the recipe photos. The page points to them by path, so the browser only downloads a photo when it is shown.

## Adding a recipe

Add an entry to the `RECIPES` list in `index.html`. Put its photos in `img/` and set `cover` (and each step's `img`) to the photo's path, for example `img/my-photo.jpg`.
