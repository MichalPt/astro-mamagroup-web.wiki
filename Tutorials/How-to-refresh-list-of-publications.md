The webpages containing lists of publications (namely [`mama-group.cz/mancal/publications`](https://mama-group.cz/mancal/publications) and [`mama-group.cz/mancal/publications`](https://mama-group.cz/maly/publications)) now provide a feature to refresh the list of publications without a need to setup a development environment and commit to GitHub to trigger a website rebuilding which inherently involves fetching the list of publications from ORCID database. 

Right below the website headline you can see a status info about the last fetching from the database&mdash;the date and time. If you wish to refresh the list (by triggering the webpage rebuilding), click on the "Refresh list" ↻ button on the right side of the screen.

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

      Locate the variable `REBUILD_PASSWORD_HASH`, press the pencil icon ✏️ ("Edit REBUILD_PASSWORD_HASH") and paste the generated hash into the input box (without " or ' around it).

    - Netlify environment variables: (**IMPORTANT**)
      
      Navigate to `Project configuration/Environment variables/Environment variables` and locate the `REBUILD_PASSWORD_HASH` variable. Click on it, select `Options`, `Edit`, and paste the copied hash into the input field named "Values: Same value for all deploy context".


