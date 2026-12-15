# Harshil Patel's portfolio

A responsive, static portfolio featuring projects in AI, machine learning, computer vision, Android, and cloud resilience.

## Local preview

Run `python -m http.server 8000` from this directory and open http://localhost:8000.

No build step or package installation is needed. Deploy the repository root as a static site on Vercel.

## Editing

- `index.html`: profile, project cards, links, and downloads. Add a project's filter categories to its `data-category` attribute (`ai`, `systems`, or `mobile`).
- `styles.css`: responsive layout, colors, and reduced motion support.
- `script.js`: mobile menu, project filters, and copyright year.

Project cards remain visible without JavaScript. Keep the resume PDF, portrait, and release APK paths consistent when replacing assets.
