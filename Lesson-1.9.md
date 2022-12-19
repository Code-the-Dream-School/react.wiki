This lesson will teach you the following:
* React Router

## Instructions
### Overview
When the web started, most websites consisted of a collection of HTML pages that users could navigate through by requesting and opening separate files. The location of the current file or resource was listed in the browser’s location bar. 

In a single-page-app (SPA), all of these features become problematic. 

Remember, in a single-page app, everything is happening on the same page. JavaScript is loading information and changing the UI. Features like browser history, bookmarks, and forward and back buttons will not work without a routing solution. 

Routing is the process of defining endpoints for your client’s requests. 

React doesn’t come with a standard router library. A popular routing library called React Router is commonly used. The React Router has been adopted by the community as a popular routing solution for React apps.

The router will allow you to set up routes for each section of the website. Each route is an endpoint that can be entered into the browser’s location bar. When a route is requested, we can render the appropriate content.

The React Router [documentation site](https://reactrouter.com/en/main/start/tutorial) is your best starting point.

### Now put this into action...
### Install React Router
> If you're using NPM, run `npm install react-router-dom` instead

     yarn add react-router-dom 

Read documentation: https://reactrouter.com/web/guides/quick-start

### Setup Router
- [ ] Open `src/App.js`
- [ ] Import `BrowserRouter`, `Routes`, and `Route` from `react-router-dom`
- [ ] Wrap existing JSX within new `BrowserRouter` component
- [ ] Inside `BrowserRouter`, wrap existing JSX within new `Routes` component
- [ ] Inside `Routes`, wrap existing JSX within new `Route` component with prop `path` equal to the root path (`"/"`) and prop `exact`
     - note: the `path` prop will match any url that starts with the given string, so "/" will match all other urls ("/one", "/one/two", and so on) unless we specify that it must be an exact match using the `exact` prop
- [ ] Run your application and view in browser
     - [ ] Verify that your Todo List still appears correctly
### Add New Route
- [ ] Open `src/App.js`
- [ ] Below the `Route` component, create a new `Route` with path `"/new"`
- [ ] Inside the `Route` component, create a level-one heading with text "New Todo List"
- [ ] Run your application and view in browser
     - [ ] Verify that your Todo List still appears correctly
     - [ ] Navigate to http://localhost:3000/new
     - [ ] Verify that your New Todo List heading appears