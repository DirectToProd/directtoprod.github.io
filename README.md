# Blog

A personal blog about software engineering and AI engineering, built with Astro.

## Write a post

1. Add a Markdown file to `src/content/blog/`, for example `my-post.md`.
2. Start the file with this front matter:

   ```markdown
   ---
   title: 'My post'
   description: 'One sentence that shows in the post list.'
   pubDate: '2026-12-01'
   ---
   ```

3. Run `npm run dev` and open http://localhost:4321 to read the post.
4. Commit and push to `main`. The GitHub Action builds the site and publishes it to GitHub Pages.

## Change the site

The site name and description are in `src/consts.ts`. Colors and fonts are in `src/styles/global.css` and `astro.config.mjs`.
