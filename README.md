# mikel-yu.github.io

Personal website of Mikel Yu: a single static page, no build step.

- `index.html`: all content
- `style.css`: styling (follows the system light/dark setting)
- `files/cv.pdf`: CV, linked from the page
- `images/`: portrait and favicon

Pushing to `master` deploys via `.github/workflows/deploy.yml`. To preview locally, run
`python3 -m http.server` in this folder and open http://localhost:8000.
