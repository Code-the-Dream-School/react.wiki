This lesson will teach you the following:

- Hello React
- Project Setup
- React components
- JSX in React
- Lists in React

***

## Overview

This first lesson is an introduction to React. We are going to be setting up our development environment, learning what React components and JSX are and then finally creating a list component.

## Instructions

### Project Setup

- [ ] Create am empty repository in GitHub called "react-todo". It does not matter if include a readme, gitignore, or a license at this time. The create-react-app script will make a gitignore if it is missing.

- [ ] Select a working directory on your computer for your project and open that folder with your terminal. Use the command `pwd` to confirm that you are in the correct location **BEFORE** you install your project.

- [ ] Clone the empty repo into that location. (See general instructions in this wiki)

- [ ] Navigate your terminal into the new project directory.

- [ ] Create the todo application using the command:

`npx create-react-app . --template minimal`

*This runs the create-react-app script which scaffolds a basic Create-React-App (CRA is how it is commonly referred to) and installs all software dependencies.*

*The **`.`** specifies that the app should be created in the same directory and the `--template` specifies what project template to use*

- [ ] Start the project locally using the command:

`npm run start`

*This command starts the application and can take several moments...*

Once the project starts up, your browser should open and show a window containing the text:

>Edit `src/App.js` and save to reload.
>[Learn React](https://reactjs.org/)

#### ⚠️ Some details to note ⚠️

- If a browser window does not open automatically, open a browser window with <http://localhost:3000/>
- If you see a dark page with a rotating React logo, you forgot the minimal template flag in the installation command above. Please delete the entire contents of the directory and ensure you use the command `npx create-react-app . --template minimal` and not just `npx create-react-app .`
- If you have tried all of the above and are getting an error, please reach out to a mentor or Cohort Instruction Lead for assistance. *Do not proceed with the lesson until you get assistance!*

### Commit project and create working branch

- [ ] Commit the installed project
- [ ] Push changes to GitHub repo
- [ ] Create and checkout a working branch with the name of `lesson_1_1`
- [ ] Publish that branch to GitHub and start coding!

### Create the beginnings of the todo list

#### React Components and JSX

- [ ] Open the `src/App.js` file
- [ ] Remove the existing JSX from the component
- [ ] Create a level-one heading that says "Todo List"
- [ ] Create an unordered list (`<ul>`)

#### Lists in React

- [ ] Above the `App()` function, create an empty Array and store it in a variable named `todoList`
- [ ] Inside the Array, create at least 3 Objects with the following properties:
  - `id`: unique identifier (ex. `1`, `2`, `3`)
  - `title`: summary of the todo item (ex. `"Complete assignment"`)
- [ ] Inside your unordered list, insert a JavaScript expression
  - hint: `{}`
- [ ] Inside the JavaScript expression, map over your `todoList` array
- [ ] For each Object in the Array, return a list item (`<li>`) with the following:
  - `key` attribute with value of `id` property
  - inner text content with value of `title` property
