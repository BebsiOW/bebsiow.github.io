# Hamza Damlakhi — Engineering Portfolio

Static HTML/CSS portfolio for **https://bebsiow.github.io/**.

## Local preview

From this directory:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000/ (on Windows, `python -m http.server 8000` also works). No build or JavaScript dependencies are required.

## Pages

- `index.html`: introduction, featured work, contact.
- `projects/vsfs-inspector.html`: engineering case study, diagram, real terminal output, verification, and limitations.
- `style.css`: shared responsive styles.

The paired source repository is https://github.com/BebsiOW/vsfs-inspector. Create it with the matching name so the existing links work.

## Publish

Upload this directory's **contents** to the root of the public repository named `bebsiow.github.io`. In **Settings → Pages**, select **Deploy from a branch**, branch **main**, folder **/ (root)**, and save. The HTML is the site source; no framework compilation is needed.

If this repository already exists, preserve existing work and integrate these files rather than deleting the repository. Verify the homepage, case study, contact link, and all public source/evidence links while logged out before submitting the live homepage URL.

## Attribution

Project implementation: Hamza Damlakhi. Course scaffold ownership is documented in the project case study and source README. AI assistance was used for portfolio layout, writing, and added regression tooling; claims were checked against the uploaded source and captured runs.
