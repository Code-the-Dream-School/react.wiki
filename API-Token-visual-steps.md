**These visual instructions will walk you through the API token creation process within Airtable.  Click the arrow/black triangle above the step number to collapse the step when you've completed it to help you keep track of where you're at through this process.**

<details open>
<summary>

**Step 1:** Navigate to [https://airtable.com/account](https://airtable.com/account) and click on "Go to developer hub"

</summary>

![Account page](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Account%20Screen.png?raw=true)

</details>

<details open>
<summary>

**Step 2:** Once on the API key page, click "Create token" to go to the Personal access token page

</summary>

![API key page](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Start%20Create%20Token.png?raw=true)

</details>

<details open>
<summary>

**Step 3:** Once on the Personal access token page, click "Create token"

</summary>

![Personal access token page](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Create%20Token%202.png?raw=true)

</details>

<details open>
<summary>

**Step 4:** On the Personal access token / Create personal access token page, enter a useful token name such as `To Do List Token` in the Name field

</summary>

![Name your token](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Give%20Token%20Name.png?raw=true)

</details>

<details open>
<summary>

**Step 5:** On the same page, under `Scopes` click "+ Add a scope", select `data.records:read`, this will add it to the list.  Click "+ Add a scope" again and select `data.records:write`

</summary>

![Add scopes](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Add%20Scopes.png?raw=true)

</details>

<details open>
<summary>

**Step 6:** On the same page, under `Access` click "+ Add a base", select your base (in this example the base was named To Do List, but you may have used a different name for your base)

</summary>

![Select your base](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Select%20Base.png?raw=true)

</details>

<details open>
<summary>

**Step 7:** On the same page, double check you have Name, Scopes, and Access accurate then click "Create token"

</summary>

![Double check and Create token](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Finish%20Create%20Token.png?raw=true)

</details>

<details open>
<summary>

**Step 8 (final step!):** On the modal that pops up, copy your token.  **_This is the only time you'll be able to copy your token so be sure you copy and paste it into your .env file.  Be sure you've copied and pasted it accurately before closing the modal!_**

</summary>

![Copy and paste your token](https://github.com/Code-the-Dream-School/react/blob/47ab89fe1687fd06ee28ce5f29d4cdf0d13d9112/images/Copy%20Token.png?raw=true)

</details>
