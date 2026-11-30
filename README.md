# Pengyu Wang Portfolio Website

Personal portfolio website built to showcase my software engineering, data analytics, machine learning, and full-stack development experience.

The website is designed with a modern interactive UI inspired by minimalist product interfaces, featuring animated landing pages, responsive layouts, project showcases, and detailed technical experience sections.

## Live Website

🌐 https://pengyuw007.github.io/

## Overview

This portfolio serves as a centralized platform for:

- Project showcases
- Technical skills
- Professional experience
- Resume access
- Contact information
- Interactive frontend experiments

The website was developed using pure frontend technologies without external frameworks, focusing on clean architecture, responsive design, and lightweight performance.

## Download & Clone

```sh
git clone https://github.com/PengyuW007/PengyuW007.github.io.git
cd PengyuW007.github.io
```

## Running Locally

GitHub Pages uses Jekyll to publish the files in `src/main/res/layout/` at short URLs such as `/home` and `/about`. With Ruby and Bundler installed, run these commands from the repository root.

On Windows, use RubyInstaller with Devkit so Bundler can compile native gems.

```sh
bundle install
bundle exec jekyll serve
```

Open [http://localhost:4000](http://localhost:4000) in your browser.

## Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript (Vanilla JS)

### Styling & Animation
- Flexbox
- CSS Grid
- CSS Animations
- Mouse Interaction Effects
- Transform & Perspective Effects

### Development Tools
- WebStorm
- Git
- GitHub Pages

## Project Structure

```text
PengyuW007.github.io/
├── AGENTS.md
├── README.md
├── index.html
└── src/
    └── main/
        ├── assets/
        │   └── drawable/
        ├── js/
        └── res/
            ├── css/
            └── layout/
```

## Contributing

Every new request or change, including documentation updates, starts on a dedicated branch from the latest `origin/main` and is merged into `main` through a GitHub pull request (PR). Direct commits and pushes to `main` are prohibited.

1. Fetch the latest branches and create a work branch. Replace `docs/update-readme` with a name that describes your change.

   ```sh
   git fetch origin
   git switch --no-track -c docs/update-readme origin/main
   ```

2. Make and verify your change, then commit it and push the work branch with `git push -u origin HEAD`.
3. Open a GitHub PR with `main` as the base and your work branch as the head. Describe what changed and how you verified it.
4. Merge through the PR after any required reviews and checks pass. Fetch `origin` again before starting the next request.

See [AGENTS.md](AGENTS.md) for repository instructions for coding agents.

## Deployment

The live site is hosted on GitHub Pages. Its publishing source is configured in the repository's Pages settings.

## Author

Pengyu Wang

Software Developer | Data Analyst | Machine Learning Enthusiast

- [GitHub](https://github.com/PengyuW007)
- [LinkedIn](https://www.linkedin.com/in/pengyu-wang-270a921b5/) 
- [Portfolio](https://pengyuw007.github.io/) 

## License

This project is intended for personal portfolio and educational purposes.
