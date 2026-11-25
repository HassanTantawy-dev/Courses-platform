# Courses Platform

An e-learning web app built in **React**: browse a catalogue of courses, filter by category, open a course page, read reviews, and take it all the way to checkout.

> A team project, built together with [@hassan4366](https://github.com/hassan4366).

## What you can do

- **Browse** the course catalogue and featured / popular sections
- **Filter by category** to narrow the list
- **Open a course** to see the description, instructor, and reviews
- **Meet the instructors** section with profiles
- **Add to cart** and go through a **checkout** flow
- **Sign in / register** screens
- Responsive layout across the pages

## Built with

- **React 19** (Create React App)
- **React Router 7** for page routing
- **Axios** for data fetching
- **react-use-cart** for cart state
- **SweetAlert2** for dialogs
- **react-scroll-to-top**, plus plain CSS modules per section

## How the data works

There is no backend. Course data lives in `public/js/data.json` and is fetched with **Axios** once at startup, then shared across the app through a **React Context** (`src/Data/AllData.js`). Swapping that one file for a real API endpoint is the natural next step.

## Run it locally

```bash
git clone https://github.com/HassanTantawy-dev/Courses-platform.git
cd Courses-platform
npm install
npm start
```

Opens on `http://localhost:3000`.

Production build:

```bash
npm run build
```

## Structure

```
public/js/data.json   course data
src/App.js            app shell and routes
src/Home/             hero, categories, courses, instructors, numbers
src/Category/         category filters and course cards
src/Deatials/         course detail page and reviews
src/Cart/             cart contents
src/Checkout/         checkout and payment screens
src/Login/            sign in and register
src/Data/             the Axios context that loads the data
src/components/       navbar and footer
```

## Notes

- This is a front-end project: authentication and payment are UI only.
- Built as a team effort — the original repository lives under
  [@hassan4366](https://github.com/hassan4366).
