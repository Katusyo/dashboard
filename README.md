# Dashboard

An admin dashboard interface built with HTML and CSS, following The Odin Project's Intermediate HTML and CSS course. The layout is built entirely with CSS Grid, and I later refined it to be fully responsive.

**Live demo:**
https://katusyo.github.io/dashboard/

## Features

- Sidebar navigation with icon links
- Header with search bar, notifications and user profile
- Project cards grid with announcements and trending panels
- Responsive layout: the sidebar collapses and the cards reflow on tablet and phone widths instead of overflowing

 ## Built with

 - HTML and CSS (CSS Grid, Flexbox, media queries)
 - JavaScript (ES moules)
 - Webpack 5

## How it works

The page is one big CSS Grid: sidebar, header and main content are place as grid areas, and the project cards use an auto-fitting grid so they wrap naturally as the window narrows. Media queries at 1024px, 768px and 480px adjust the sidebar width, stack the header, and switch the cards to a single column on small screens.

This dashboard later became the foundation for my portfolio homepage -- I refined its responsiveness first, then forked it as the base for that project.

## Run it locally

```bash
gitclone
https://github.com/Katusyo/dashboard.git
cd dashboard
npm install
npm start
```

To create the production bundle in `dist/`, run `npm run build`.

## What I learned

- Building a complex page layout with nested CSS Grids
- Making a fixed-with design responsive with fluid tracks ( `minmax()`, `auto-fit` ) and media queries
- Deploying a webpack project to GitHub pages from a `gh-pages` branch

## About

Built as part of The Odin Project's Intermediate HTML and CSS course (Admin Dashboard project).
