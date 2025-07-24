The webpages containing lists of publications (namely [`mama-group.cz/mancal/publications`](https://mama-group.cz/mancal/publications) and [`mama-group.cz/mancal/publications`](https://mama-group.cz/maly/publications)) now provide a feature to refresh the list of publications without a need to setup a development environment and commit to GitHub to trigger a website rebuilding which inherently involves fetching the list of publications from ORCID database. 

Right below the website headline you can see a status info about the last fetching from the database&mdash;the date and time. If you wish to refresh the list (by triggering the webpage rebuilding), click on the "Refresh list" ↻ button on the right side of the screen.

A dialog window will popup asking you to enter a password:

> ***NOTE (security):*** Since each rebuilding of the website by the Netlify service counts towards a limited amount of bouilding time included in the free hosting plan, I decided to make sure the rebuilding cannot be triggered by webcrawlers, random website visitors, or trolls. The password is saved as a hash using a bcrypt library and its validation as well as the consequent triggering of the publication list refresh is performed completely on the Netlify server rather than on the client side.

## How to change the password 

In order to change the password:

1. Use the JS script located at `src/scripts/generateHash.js` to generate a new password hash. You need JavaScript (Node.js) installed. You can run the script by the following command in your terminal:

   ```bash
   node src/scripts/generateHash.js NEW_PASSWORD
   ```

   and then copy the outputed hash.

2. Now you need to replace the old hashed password on all of the locations (depending on your usecase):

    - Netlify environment variables: (**IMPORTANT**)
        
        Navigate to `Project configuration/Environment variables/Environment variables` and locate the `REBUILD_PASSWORD_HASH` variable. Click on it, select `Options`, `Edit`, and paste the copied hash into the input field named "Values: Same value for all deploy context".

    - GitHub environment variables: (**RECOMMENDED**) 
        
        Some **secret** variables of the website project (like access tokens, passwords, etc.) are stored on GitHub in the following settings: `Settings/Security/Secrets and variables/Actions/Repository secrets`. Here you can see the entire list of environment variables that are used by the project.

        Locate the variable `REBUILD_PASSWORD_HASH`, press the pencil icon ✏️ ("Edit REBUILD_PASSWORD_HASH") and paste the generated hash into the input box (without " or ' around it).

    - local `.env` file: (**LOCAL DEVELOPMENT ONLY** &ndash; in limited mode operation)

        In your `.env` file, located at the project directory in your local development environment, add/edit the variable `REBUILD_PASSWORD_HASH="COPIED_HASH"`.

        > ***NOTE (local development):*** Since the validation of the password is performed on a Netlify server (in fact, it's using a special Netlify serverless approach by utilizing the [Netlify Functions](https://docs.netlify.com/functions/overview/) interface), the popout window will not be able to validate the password locally! A *Network error* will appear instead. You can though validate the password against the generated hash manually using the bcrypt library directly. 
        >
        > Here is an example of such a code (you need [`bcryptjs`](https://www.npmjs.com/package/bcryptjs) to be installed) where it is necessary, in this case only, to escape the `$` symbol (i.e. replace every occurence of `$` in your hash by `\$`):
        > 
        > ```bash
        > node -e "import bcrypt from 'bcryptjs'; const pwd = 'heslo'; const hash = '\$2a\$12\$ApEHigLP8xR4fqOMsx16ce43UGm1kXM8CmaOcEtsX33bkPXa8mczi'; console.log(bcrypt.compareSync(pwd, hash));"
        > ```
        >
        > It should return `true` value.

3. Now you can rebuild the website and test the new password.



