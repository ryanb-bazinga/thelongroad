# The Long Road

Source for my personal blog at [ryanbicker.com](https://ryanbicker.com). Built with Jekyll, hosted on GitHub Pages.

## Writing a new post

1. Create a new file in `_posts/` named `YYYY-MM-DD-short-title.md`. The date in the filename is the published date.
2. At the top, add this front matter:

   ```
   ---
   layout: post
   title: Your post title
   date: 2026-04-20
   ---
   ```

3. Write the body in markdown below the front matter.
4. Commit and push. GitHub Pages will rebuild the site in about 30 seconds.

## Site structure

- `_config.yml` — site-wide settings (title, email, URL)
- `_layouts/` — HTML templates (default, post, page)
- `_includes/` — reusable HTML snippets (header, footer)
- `_posts/` — blog posts (one markdown file each)
- `assets/css/main.css` — the one stylesheet with every visual decision
- `index.html` — the homepage (reverse-chronological post list)
- `about.md`, `uses.md`, `pictures.md` — static pages

## Design reference

See `The_Long_Road_Design_Reference.docx` in project files for the full design brief.
