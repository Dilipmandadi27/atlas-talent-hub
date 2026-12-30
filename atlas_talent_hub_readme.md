# Atlas Talent Hub — Website

Official repository for **Atlas Talent Hub**, built as a self-contained static site (`index.html`) with local asset support for client logos and brand imagery.

## Folder Structure

```text
atlas-talent-hub/
├── index.html
├── README.md
├── .gitignore
└── assets/
    ├── atlas-talent-hub-logo.png
    └── clients/
        ├── fatakpay.png
        ├── lt-finance.png
        ├── spoctox.png
        ├── startek.png
        └── northern-arc.png
```

## How to Upload to GitHub

1. Create a new repository on GitHub (for example, `atlas-talent-hub`).
2. Add `index.html`, `README.md`, and the `assets/` folder (either via **Add file → Upload files** in the browser or using Git).
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Branch**, select **`main`** and **`/ (root)`**, then click **Save**.

## Updating Client Logos

Place your final logo files inside `assets/clients/` using the exact filenames listed above, or update the corresponding `defaultUrl` entries inside `#media-slots-config` in `index.html`.