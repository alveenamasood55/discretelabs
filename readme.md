# DiscreteLab Studio

A self-contained, interactive learning website for discrete mathematics and discrete structures. The project is based on the enhanced GE 105 / CASPAM competition edition and includes interactive topic laboratories, a 3D concept explorer, mathematical proof studio, graph-colouring application, deterministic test suite, viva preparation, and quick study tools.

## Run locally

Open `index.html` in a modern browser. The main learning experience is client-side and does not require a server, account, API key, or external JavaScript library.

## Publish with GitHub Pages

1. Create a public GitHub repository named `discretelab` (or another name you prefer).
2. Upload **all files and folders** from this project. Keep `index.html` at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to finish publishing. Your address will look like `https://YOUR-USERNAME.github.io/discretelab/`.

Every time you commit updated files to the selected branch, GitHub Pages republishes the site at the same address.

The repository also includes an optional GitHub Actions workflow in `.github/workflows/pages.yml`. If you prefer that route, set **Settings → Pages → Source** to **GitHub Actions** instead of **Deploy from a branch**.

## Optional: custom domain and search indexing

- Replace `YOUR-USERNAME` in `sitemap.xml` with your actual GitHub username and repository name before submitting the sitemap to Google Search Console.
- Add a verified custom domain only if you own it. Then update the canonical URL, Open Graph URL, and sitemap to that domain.
- Register the published site in [Google Search Console](https://search.google.com/search-console/) and submit the sitemap.
- Search ranking is not guaranteed. Search engines decide indexing and ranking independently.

## Project structure

```text
.
├── index.html              # Main website (includes the original interactive labs)
├── 404.html                # Friendly GitHub Pages not-found page
├── robots.txt              # Crawler guidance
├── sitemap.xml             # Starter sitemap; update the username/repository placeholder
├── manifest.webmanifest    # Installable web-app metadata
├── service-worker.js       # Small offline cache for the static site
├── assets/
│   └── icon.svg            # Site icon
└── .github/workflows/
    └── pages.yml           # Optional GitHub Actions Pages deployment workflow
```

## Academic note

Interactive simulations and finite test cases help explore examples; they do not prove universal mathematical claims. Use formal arguments for general results, and verify and understand all code before presenting it.

## Privacy note

The site does not include analytics, advertising, login, or a server-side data collection endpoint. Existing browser-local progress and experiment notes remain in the visitor's browser where supported.
