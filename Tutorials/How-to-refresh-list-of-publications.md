The webpages containing lists of publications (namely [`mama-group.cz/mancal/publications`](https://mama-group.cz/mancal/publications) and [`mama-group.cz/mancal/publications`](https://mama-group.cz/maly/publications)) now provide a feature to refresh the list of publications without a need to setup a development environment and commit to GitHub to trigger a website rebuilding which inherently involves fetching the list of publications from ORCID database. 

Right below the website headline you can see a status info about the last fetching from the database&mdash;the date and time. If you wish to refresh the list (by triggering the webpage rebuilding), click on the "Refresh list" <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 16 16"><path fill="currentColor" d="M11.228 2.942a.5.5 0 1 1-.538.842A5 5 0 1 0 13 8a.5.5 0 1 1 1 0a6 6 0 1 1-2.772-5.058M14 1.5v3A1.5 1.5 0 0 1 12.5 6h-3a.5.5 0 0 1 0-1h3a.5.5 0 0 0 .5-.5v-3a.5.5 0 1 1 1 0"/></svg> button on the right side of the screen.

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

      Locate the variable `REBUILD_PASSWORD_HASH`, press the pencil icon <svg aria-hidden="true" viewBox="0 0 16 16" width="16" height="16" fill="currentColor" display="inline-block" overflow="visible" style="vertical-align:text-bottom"><path d="M11.013 1.427a1.75 1.75 0 0 1 2.474 0l1.086 1.086a1.75 1.75 0 0 1 0 2.474l-8.61 8.61c-.21.21-.47.364-.756.445l-3.251.93a.75.75 0 0 1-.927-.928l.929-3.25c.081-.286.235-.547.445-.758l8.61-8.61Zm.176 4.823L9.75 4.81l-6.286 6.287a.253.253 0 0 0-.064.108l-.558 1.953 1.953-.558a.253.253 0 0 0 .108-.064Zm1.238-3.763a.25.25 0 0 0-.354 0L10.811 3.75l1.439 1.44 1.263-1.263a.25.25 0 0 0 0-.354Z"></path></svg> ("Edit REBUILD_PASSWORD_HASH") and paste the generated hash into the input box (without " or ' around it).

    - Netlify environment variables: (**IMPORTANT**)
      
      Navigate to `Project configuration/Environment variables/Environment variables` and locate the `REBUILD_PASSWORD_HASH` variable. Click on it, select `Options`, `Edit`, and paste the copied hash into the input field named "Values: Same value for all deploy context".


