# Megagame Coalition (MGC) – Public Governance Repository

Welcome to the Megagame Coalition's public governance repo. MGC is a North Dakota nonprofit (501(c)(3)) dedicated to advancing public understanding of social systems, civic processes, and collaborative problem-solving through large-scale, participatory educational games and simulations.

## Mission

Advance public understanding of collaboration, systems, and civic engagement through immersive educational games.

## Governance Overview

- Board of Directors (minimum 3)
- Staggered terms, annual officer elections
- Meetings at least quarterly

## Repository Contents

- Bylaws
- Policies
- Budgets
- IRS filings
- Summary minutes

For details, see the respective documents in this repo.

## Testing Locally

To preview the GitHub Pages site locally using Docker:

1. Build the Docker image:
   ```sh
   docker-compose build
   ```
2. Start the Jekyll server:
   ```sh
   docker-compose up
   ```
3. Visit [http://localhost:4000](http://localhost:4000) in your browser.

This uses Jekyll with the Minima v2.5.0 theme. Internal files like `README.md` and `notes.md` are excluded from the site build.

For style changes, edit `assets/css/main.scss`.
