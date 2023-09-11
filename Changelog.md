## 2023-09-10

- Backend should use cors() to accept requests
- Frontend `/constants` should use `http://localhost:3000` for `API_URL`
- Fixed storybook bug with router not existing for components that need it. Followed [source](https://storybook.js.org/addons/storybook-addon-react-router-v6)
- Working on feature branch for home page, to list cards of all the relevant roles
- Added roles page + routing, with basic search bar
- Customizing AnimatedPage with an optional prop so that `position: absolute` is optional, to let my page expand the full width.
- Creating custom reusable dropdown menu for various role filtering options like category, education level, and location.
