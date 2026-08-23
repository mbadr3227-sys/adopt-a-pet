# Adopt a Pet 🐾

A pet adoption browser built with React and React Router v6. Users can filter pets by species, search by name, and view individual pet details — all with client-side routing and no page reloads.

Built as part of the Codecademy Full-Stack Engineer path.

## Features

- Browse all available pets or filter by species (dogs, cats, rabbits, birds)
- Search pets by name via URL query parameters
- View individual pet detail pages
- Custom 404 page for pets with missing details
- Active link highlighting in the navigation bar

## Tech Stack

- React 18
- React Router v6
- Mock Service Worker (MSW) for API mocking
- Create React App

## React Router Concepts Used

| Concept | Where |
|---|---|
| `createBrowserRouter` + `RouterProvider` | Router setup in `App.js` |
| Nested routes + `index` route | Shared layout with changing content |
| `Outlet` | Renders child routes inside the root layout |
| `useParams` | Reads dynamic segments (`/:type/:id`) |
| `useSearchParams` | Reads query strings (`/search?name=Shuri`) |
| `Link` / `NavLink` | Declarative navigation with active state |
| `useNavigate` | Programmatic navigation after form submit |
| `Navigate` | Conditional redirect on API error |

## Running Locally

```bash
npm install
npm start
```

The app runs at `http://localhost:3000`.

Note: pet data comes from a mocked API — no external API key required.

## Project Structure

src/
├── api/ # API layer
├── components/ # Navigation, Root layout, Search, Pet card
├── mocks/ # MSW handlers and mock data
└── pages/ # Home, Detail, Search, PetDetailsNotFound


---

Built by [Mohamed Badr](https://github.com/mbadr3227-sys)