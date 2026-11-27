# SafeSphere – Landing Page

**Safety Beyond Boundaries.**

SafeSphere is a citizen reporting platform that lets people report everyday civic and safety issues, such as faulty street lighting, faulty pipes, potholes and other general safety concerns, so they can be recorded clearly and followed through to resolution.

This repository contains the landing page that introduces SafeSphere, explains what the website is about, the services it provides, and the impact it aims to create.

## Features of the page
- Glassmorphism design using the SafeSphere logo colours (navy, teal, green)
- Sections: Hero, Problem, How it works, Value, Impact, About Us
- Fully responsive (desktop, tablet, mobile)
- Single self-contained `index.html`, with no build step or dependencies

## Project structure
```
safesphere-landing/
├── index.html        # The landing page
├── assets/
│   ├── logo-full.jpeg
│   └── logo-icon.png
├── .nojekyll         # Tells GitHub Pages to serve files as-is
├── .gitignore
├── LICENSE
└── README.md
```

## Run locally
Open `index.html` in any browser. No installation is needed.

## Deploy with GitHub Pages
1. Push this project to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.
5. After a minute, your site will be live at `https://<your-username>.github.io/<repository-name>/`.

## License
Released under the MIT License. See `LICENSE`.
