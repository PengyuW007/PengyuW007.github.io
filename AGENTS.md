# Repository Instructions

This repository contains Pengyu Wang's static portfolio website. The root `index.html` is the entry point. Page HTML lives in `src/main/res/layout/`, CSS in `src/main/res/css/`, JavaScript in `src/main/js/`, and assets in `src/main/assets/`.

## Required branch and pull request workflow

1. Before editing for a new request, fetch `origin` and create a dedicated work branch from the latest `origin/main`. Use the same branch for revisions to that request's open pull request.
2. Check `git status`, preserve existing local work, and stage only the files for the request.
3. Verify the change locally, commit it on the work branch, and push that branch to `origin`.
4. Open a GitHub pull request with `main` as the base. Summarize what changed and how it was verified. Merge through GitHub after any required reviews and checks pass.
5. Fetch `origin` again before starting the next request.

This workflow applies to features, fixes, documentation, and configuration changes. Never commit directly on `main` or push changes directly to it. If `origin/main` is missing, report that prerequisite so the repository owner can establish the PR base.

## Local verification

- For site changes, serve the repository root over HTTP. Open `index.html` and verify the affected pages and links at desktop and mobile widths.
- Before committing, run `git diff --check` and review the change for unrelated files.
