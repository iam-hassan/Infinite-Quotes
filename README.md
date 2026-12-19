# Infinite Quotes

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Styled Components](https://img.shields.io/badge/styled--components-DB7093?logo=styledcomponents&logoColor=white)
![Create React App](https://img.shields.io/badge/Create%20React%20App-5-09D3AC?logo=react&logoColor=white)

A focused React exercise: an endless feed of quotes from [DummyJSON](https://dummyjson.com/docs/quotes) that appends the next page only when the sentinel at the bottom actually scrolls into view.

## Features

- **Infinite scroll** with `IntersectionObserver` wrapped in a reusable `useGetItems` hook
- **Paged fetching** — 30 quotes per request, using `limit` and `skip` to append new items
- **Skeleton loading rows** while a page is in flight
- **End-of-feed guard** — stops requesting once `items.length` reaches `total`
- **Error state** for failed requests
- **styled-components** for all layout and list item styling

## How it works

```text
List.js
  ├─ renders ListItem for each quote
  ├─ renders LoadingListItem while loading
  └─ sentinel div at the bottom
        │ intersects viewport
        ▼
useGetItems.fetchItems()
  └─ GET https://dummyjson.com/quotes?limit=30&skip=<items.length>
        └─ setItems([...items, ...data.quotes])
```

The hook owns `items`, `loading`, `error`, and `totalEntries`, and exposes `fetchItems` for the sentinel callback.

## Getting started

```bash
cd app
npm install
npm start
```

The app runs at `http://localhost:3000`.

### Production build

```bash
cd app
npm run build
```

## Project structure

```text
Infinite-Quotes/
├── README.md
└── app/
    ├── package.json
    ├── public/
    └── src/
        ├── App.js
        ├── index.js
        ├── components/
        │   ├── AppContainer.js
        │   ├── List.js
        │   ├── List.styled.js
        │   ├── ListItem.js
        │   ├── ListItem.styled.js
        │   └── LoadingListItem.js
        └── hooks/
            └── useGetItems.js
```

## Notes

- The feed uses DummyJSON's public demo endpoint, so no API key is required.
- A global `README.md` and a default `app/README.md` exist in the repo; this file is the canonical project guide.
