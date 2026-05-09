# YuxiWeb Academic Homepage

A simple static academic homepage built with HTML, CSS, and JavaScript. It is designed for GitHub Pages and does not require React, Vue, Next.js, a backend, or a database.

## Files

- `index.html` - main page content and structure
- `style.css` - responsive layout and visual design
- `script.js` - small navigation and footer helpers
- `assets/cv.pdf` - optional CV file linked by the CV button

## Customize

Replace the placeholder content in `index.html`:

- `Your Name`
- `your.email@example.com`
- GitHub and Google Scholar links
- About text
- Publications
- Projects
- Education, experience, and awards

To enable the CV download button, create an `assets` folder and place your CV at:

```text
assets/cv.pdf
```

## Deploy to GitHub Pages

Repository: `https://github.com/YuxiiZhong/YuxiWeb`

1. Put these files in the repository root.
2. Commit and push to the `main` branch.
3. In the repository settings, open **Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Set **Branch** to `main`.
6. Set **Folder** to `/ (root)`.
7. Save. GitHub will publish the site after a short build step.

Because `index.html` is in the root directory, this site works directly with GitHub Pages.

After deployment, the project site should be available at:

```text
https://yuxiizhong.github.io/YuxiWeb/
```
