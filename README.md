# Book Management System

A server-rendered library catalogue built with Express, EJS and MongoDB. You can add authors with photos, add books with cover images, and search the collection by title and publication date.

## Features

- **Authors:** list and add authors, with a profile picture upload.
- **Books:** add books with a title, description, publish date, page count, cover image and author.
- **Search and filter:** case-insensitive title search plus *published before* and *published after* date filters.
- **Uploads:** Multer stores author photos and book covers under `public/uploads/`.
- **Keep-alive:** a `node-cron` job pings the deployed URL every 3 minutes so free hosting tiers don't put the app to sleep.

## Routes

| Path | What it does |
| --- | --- |
| `GET /` | Home page with recent books |
| `GET /authors`, `GET /authors/new`, `POST /authors` | Browse and add authors |
| `GET /books`, `GET /books/new`, `POST /books` | Browse, filter and add books |

## Running locally

You need Node.js and a MongoDB database (local or Atlas).

```bash
npm install
```

Create a `.env` file:

```env
DATABASEURL=mongodb://localhost:27017/library
APPURL=http://localhost:3000
PORT=3000
```

Then run:

```bash
npm run devStart   # with nodemon
# or
npm start
```

## Tech stack

Node.js · Express · EJS + express-ejs-layouts · MongoDB / Mongoose · Multer · node-cron
