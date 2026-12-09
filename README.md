# VibeNote — Microblogging App

A lightweight server-rendered microblogging application for practicing Express routing, CRUD operations and EJS templates.

## Features

- Create posts with a username and content.
- Browse all posts or view an individual post.
- Edit and delete posts using method override.
- Assign unique IDs with UUID and render views with EJS.

## Tech stack

Node.js, Express, EJS, UUID, method-override, CSS and SweetAlert2.

## Getting started

```bash
git clone https://github.com/AnupPandey04/VibeNote.git
cd VibeNote
npm install
node index.js
```

Open http://localhost:3000/post.

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /post | List posts |
| GET | /post/new | New post form |
| POST | /posts | Create post |
| GET | /post/:id | View post |
| GET | /post/:id/edit | Edit form |
| PATCH | /post/:id | Update content |
| DELETE | /post/:id | Delete post |

## Structure

- `index.js` — Express application, routes and in-memory posts.
- `views/` — list, detail, create and edit EJS templates.
- `public/style.css` — interface styling.

## Limitations

Posts are stored in memory and reset when the server restarts. Authentication, persistent storage and production-grade validation are not implemented.

Built by [Anup Pandey](https://github.com/AnupPandey04).
