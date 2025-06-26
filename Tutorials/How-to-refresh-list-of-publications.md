The webpages containing lists of publications (namely [`mama-group.cz/mancal/publications`](https://mama-group.cz/mancal/publications) and [`mama-group.cz/mancal/publications`](https://mama-group.cz/maly/publications)) now provide a feature to refresh the list of publications without a need to setup a development environment and commit to GitHub to trigger a website rebuilding which inherently involves fetching the list of publications from ORCID database. 

Right below the website headline you can see a status info about the last fetching from the database&mdash;the date and time. If you wish to refresh the list (by triggering the webpage rebuilding), click on the "Refresh list" ![refresh icon](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgdmlld0JveD0iMCAwIDE2IDE2Ij48cGF0aCBmaWxsPSJjdXJyZW50Q29sb3IiIGQ9Ik0xMS4yMjggMi45NDJhLjUuNSAwIDEgMS0uNTM4Ljg0MkE1IDUgMCAxIDAgMTMgOGEuNS41IDAgMSAxIDEgMGE2IDYgMCAxIDEtMi43NzItNS4wNThNMTQgMS41djNBMS41IDEuNSAwIDAgMSAxMi41IDZoLTNhLjUuNSAwIDAgMSAwLTFoM2EuNS41IDAgMCAwIC41LS41di0zYS41LjUgMCAxIDEgMSAwIi8+PC9zdmc+) button on the right side of the screen.

A dialog window will popup asking you to enter a password:

> ***NOTE (security):*** Since each rebuilding of the website by the Netlify service counts towards a limited amount of bouilding time included in the free hosting plan, I decided to make sure the rebuilding cannot be triggered by webcrawlers, random website visitors, or trolls. The password is saved as a hash using a bcrypt library and its validation as well as the consewuent triggering of the publication list refresh is performed completely on the Netlify server rather than on the client side.

## How to change the password 

In order to change the password:

1. Use the JS script located at `src/scripts/generateHash.js` to generate a new hash.

   ```bash
   node src/scripts/generateHash.js NEW_PASSWORD
   ```

   and copy the outputed hash.

2. Now you need to replace the old hashed password on all of the places where it may be occurring (depending on your intentions):

   - GitHub environment variables: (**RECOMMENDED**) 
      
      Some **secret** variables of the website project (like access tokens, passwords, etc.) are stored on GitHub in the following settings: `Settings/Security/Secrets and variables/Actions/Repository secrets`. Here you can see the entire list of environment variables that are used by the project.

      Locate the variable `REBUILD_PASSWORD_HASH`, press the pencil icon ![pencil icon](data:image/svg+xml;base64,PHN2ZyBhcmlhLWhpZGRlbj0idHJ1ZSIgZm9jdXNhYmxlPSJmYWxzZSIgY2xhc3M9Im9jdGljb24gb2N0aWNvbi1wZW5jaWwiIHZpZXdCb3g9IjAgMCAxNiAxNiIgd2lkdGg9IjE2IiBoZWlnaHQ9IjE2IiBmaWxsPSJjdXJyZW50Q29sb3IiIGRpc3BsYXk9ImlubGluZS1ibG9jayIgb3ZlcmZsb3c9InZpc2libGUiIHN0eWxlPSJ2ZXJ0aWNhbC1hbGlnbjp0ZXh0LWJvdHRvbSI+PHBhdGggZD0iTTExLjAxMyAxLjQyN2ExLjc1IDEuNzUgMCAwIDEgMi40NzQgMGwxLjA4NiAxLjA4NmExLjc1IDEuNzUgMCAwIDEgMCAyLjQ3NGwtOC42MSA4LjYxYy0uMjEuMjEtLjQ3LjM2NC0uNzU2LjQ0NWwtMy4yNTEuOTNhLjc1Ljc1IDAgMCAxLS45MjctLjkyOGwuOTI5LTMuMjVjLjA4MS0uMjg2LjIzNS0uNTQ3LjQ0NS0uNzU4bDguNjEtOC42MVptLjE3NiA0LjgyM0w5Ljc1IDQuODFsLTYuMjg2IDYuMjg3YS4yNTMuMjUzIDAgMCAwLS4wNjQuMTA4bC0uNTU4IDEuOTUzIDEuOTUzLS41NThhLjI1My4yNTMgMCAwIDAgLjEwOC0uMDY0Wm0xLjIzOC0zLjc2M2EuMjUuMjUgMCAwIDAtLjM1NCAwTDEwLjgxMSAzLjc1bDEuNDM5IDEuNDQgMS4yNjMtMS4yNjNhLjI1LjI1IDAgMCAwIDAtLjM1NFoiPjwvcGF0aD48L3N2Zz4=|alt=pencil-icon) ("Edit REBUILD_PASSWORD_HASH") and paste the generated hash into the input box (without " or ' around it).

    - Netlify environment variables: (**IMPORTANT**)

