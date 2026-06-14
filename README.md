# ameydotcom

A simple website source for GitHub Pages.

## What was added

- `index.html` — a basic homepage with inline styling

## How to host on GitHub Pages

1. Commit the new file:

   ```bash
   git add index.html README.md
   git commit -m "Add simple homepage"
   git push origin main
   ```

2. Open the repository on GitHub.
3. Go to **Settings > Pages**.
4. Under **Source**, choose the `main` branch and root folder (`/`).
5. Save the settings.

GitHub will publish your site at:

`https://ajak6.github.io/ameydotcom`

## Notes

- If you want a custom domain later, add a `CNAME` file with the domain name.
- For more pages, create additional `.html` files and link them from `index.html`.
