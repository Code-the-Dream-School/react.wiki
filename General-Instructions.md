## Assignment Repo Setup

*Note*: Setup is also covered in lesson 1.1

1. In GitHub, create your own repository in GitHub with the name `react-todo`
2. Click the "Code" button and copy the URL for your repository
3. In your local development environment, open up your terminal in the location where you want your project to reside.
4. Clone this repository so that the code is available on your local machine:

```bash
git clone <url>
```

*Note*: replace `<url>` with the URL you copied in the previous step

5. Navigate to the directory you just cloned in your terminal with the following command:

```bash
cd react-todo
```

## Before each Lesson

1. On GitHub, merge your pull request on from the previous lesson into `main`. [Review this tutorial on how to merge](https://github.com/Code-the-Dream-School/common-instructions/blob/main/common/how-to-merge.md) if needed.

2. In your local development environment, checkout your main branch and pull changes:

```bash
git checkout main
git pull
```

3. Create a new branch for the lesson:

```bash
git checkout -b <branch>
```

*Note*: Replace `<branch>` with your new branch name (ex. `lesson-1-1`)

4. Open the project directory in your code editor and begin the lesson.

## After each Lesson

1. Make sure application works in browser before submission.
2. Perform code cleanup:
   - [ ] remove any private comments, commented-out code
   - [ ] ensure formatting (indentation, spaces around brackets, etc.) is consistent

3. Check the status of your local repository to double-check the changes you made:

```bash
git status
```

4. Stage the file(s) that you edited:

```bash
git add .
```

5. Check the status again and notice that the changes from before are now staged:

```bash
git status
```

6. Create a commit for the changes you made and add a message describing the changes you made:

```bash
git commit -m "<message>"
```

*Note*: Replace `<message>` with your message

1. Push your commit to the remote repository (visible in GitHub):

```bash
git push
```

8. Check the log to make sure your commit has been published:

```bash
git log --oneline
```

9. Go to the repo in GitHub and create a pull request. Review these [instructions to create PR](https://github.com/Code-the-Dream-School/common-instructions/blob/main/common/how-to-pull-request-sq2-link.md) if needed.

10. Copy the link of the pull request in the browser's URL bar and keep handy for assignment submission. The structure of the link should resemble:

```text
                  |username      |repo name          |contains "pull" in URL
https://github.com/starstudent123/ctd-react-albatross/pull/18
```

*Note*: PRs increment so the number does not represent the lesson number. The example above is the 18th PR opened on that repo.

## Common Mistakes

A common occurrence is that students open PRs on original class repo:

```text
INCORRECT: wrong repo

                  |should not contain CTD GitHub org name
https://github.com/Code-the-Dream-School/ctd-react-albatross/pull/51
```

Another common mistake is submitting links that are not to a PR:

```text
INCORRECT: wrong types of links; not PRs

https://github.com/starstudent123/ctd-react-albatross 
https://github.com/starstudent123/ctd-react-albatross/tree/main/src
https://github.com/starstudent123/ctd-react-albatross/blob/main/src/App.js

```
