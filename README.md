<p align="center"><img src=".github/icon.png" alt="FinalProject icon" width="120"></p>

# FinalProject (User Avatar front end)

React single-page client for the User Avatar app: a Trello-style task board with comments, user profiles and an admin panel. It talks to a hosted REST API (`https://user-avatar-5xjpz.ondigitalocean.app/api/v1/`, set in `src/config/API.js`).

## Features (from the code)

- Login and registration; JWT token kept in `localStorage` and sent as a Bearer header
- Boards panel: list, add, edit and delete boards
- Board view with cards and card comments (add, edit, delete) and board members
- User profile and progress bar
- Admin panel: user list/search, user info, balance history and events

## Structure

```
public/            static HTML, manifest, favicon
src/API/           axios calls (boards, comments, users)
src/components/    Admin-panel, Auth, BoardsPanel, ErrorMessage, Header, NavBar, Trello, UserIcon, UserProfile, UserProgressBar
src/config/        API base URL and error descriptions
src/helpers/       PrivateRoute
src/hooks/         custom hooks
src/selectors/     reselect selectors
src/store/         Redux ducks and root reducer
```

## Tech stack

React 17, Redux + redux-thunk + reselect, React Router 5, Formik + Yup, axios, Bootstrap 4, SCSS modules (node-sass), react-select, react-spring, Jest / Enzyme / React Testing Library. Built with Create React App (react-scripts 4.0.3).

## Run

```
npm install
npm start      # dev server
npm test       # tests
npm run build  # production build
```

## Context

Part of the User-Avatar-BackEnd organization; the back end lives in the UserAvatar repository.
