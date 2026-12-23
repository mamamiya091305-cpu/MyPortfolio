# Andrie L. De-maangay — Portfolio

A responsive personal portfolio for Andrie L. De-maangay, a third-year BSIT student at the University of Mindanao – Digos College. Built with HTML5, CSS3, and vanilla JavaScript for static hosting on GitHub and Cloudflare Pages.

## Customize the site

- The hero uses the uploaded portrait in `assets/images/9d616f84-5168-427b-9235-5a70f629380f.jpg`. Replace that file or update its path and alt text in `index.html` to use a different photo.
- Your GitHub profile is linked in the navigation, contact section, and footer.
- Add the school project repository URL when available. Its live demo is available at https://ydursfriedandgrilled.freedev.app/?i=1.
- Edit the education card, skills, project card, contact details, and biography directly in `index.html` as they change.
- Edit `css/style.css` to adjust the color palette and layout. The accent color is set by `--accent` near the top.

## Run locally

Open `index.html` in a browser. No packages, build command, database, or backend are required. A local static server such as VS Code Live Server is optional.

## Structure

```text
andrie-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── icons/
│   │   └── favicon.svg
│   └── images/
│       ├── 9d616f84-5168-427b-9235-5a70f629380f.jpg
│       └── profile-placeholder.svg
├── README.md
└── .gitignore
```

## Upload to GitHub

Create a GitHub repository named `andrie-portfolio` without initializing it with a README. From this project folder, run:

```bash
git init
git add .
git commit -m "Build Andrie De-maangay portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/andrie-portfolio.git
git push -u origin main
```

For updates:

```bash
git add .
git commit -m "Update portfolio"
git push
```

## Deploy on Cloudflare Pages

1. Sign in to Cloudflare and open **Workers & Pages**.
2. Select **Create application** → **Pages** → **Connect to Git**.
3. Authorize GitHub if asked, then choose `andrie-portfolio`.
4. Configure the project with **Framework preset: None**, an empty **Build command**, and **Build output directory: `/`** (project root). Leave the root directory at the repository root. No environment variables are required.
5. Choose **Save and Deploy**. Cloudflare assigns the live `*.pages.dev` address after the first deployment.

Cloudflare watches the connected repository. A push to the production branch, normally `main`, starts a production deployment. Pushes to other branches can create preview deployments. To make a change live, edit the files, then commit and push to GitHub.

## Notes

- The contact links use `tel:` and `mailto:`. Facebook opens the provided profile in a new tab.
- The project repository URL remains a placeholder until supplied; the project live demo and GitHub profile are linked.
- Google Fonts is used as an optional typography enhancement; local fallback fonts remain available.
- No site has been deployed or published from this workspace.
