## Cursor Cloud specific instructions

- This repository is a static GitHub Pages-style landing page, not a package-managed app. There are no npm/pnpm/yarn/bun, Python, or Docker dependency manifests in the current tree.
- Run the site locally from the repository root with a simple static server such as `python3 -m http.server 8000`; this is the only required service for development testing.
- The page loads Font Awesome and several lesson/logo images from external CDNs, so visual checks need outbound internet access for those remote assets to render.
- There are no project-defined lint, test, or build scripts. For setup validation, use lightweight static checks plus an HTTP smoke test against the local static server.
