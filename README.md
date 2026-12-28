# YouTube Interface

A calmer way to use YouTube, built with React. It shows search results without recommendations, next to a list of favourite channels and a space for notes.

## Features

- Search for videos and watch them in a cinema-style overlay
- Click a channel's name to save it as a shortcut to its latest videos
- A notes panel beside the videos
- Shortcuts and notes are saved in the browser, so no account is needed

## How it works

The app uses the YouTube Data API v3. One request finds the matching videos, and a second fetches their details such as view counts. Saved shortcuts and notes are kept in `localStorage`.

- `src/components/Search/`: the search bar
- `src/components/SideList/`: the channel shortcuts
- `src/components/Video/`: the results, paging and the video overlay

## Running it

You need Node.js and your own YouTube Data API key.

```bash
npm install
npm start
```

## Built with

React 18 (Create React App), CSS Modules, Moment.js and Firebase Hosting.
