# Quick Guide

In case you want to share a link to e.g. an unlisted YouTube video, or a private document, you can create a password-protected link. This link will be accessible only to those who know the password.

This feature is implemented using the `SecuredLink` component. It takes the following parameters:

| PARAMETER | DESCRIPTION | EXAMPLE |
| :--- | :--- | :--- |
| `pwdVariable` | *mandatory, string:* the environment variable name storing the hashed password | `"EXAMPLE_PASSWORD_HASH"` |
| `urlVariable` | *mandatory, string:* the environment variable name storing the URL that is wished to be protected | `"EXAMPLE_HIDDEN_URL"` |
| `buttonId` | *optional (default `"auth-btn"`), string:* the id of the button for accessing the password-protected link, needs to be specified only if there are multiple password-protected links on a single webpage ... it needs to be unique | `"auth-btn"` |

> ***NOTE (security):*** For security reasons, the password is saved as a hash using a bcrypt library and its validation is performed completely on the Netlify server rather than on the client side. After the password is validated, the server sends the hidden URL to the client and it gets opened in a new window.

## How to set up the password-protected link 

In order to create a password-protected link, you need to follow these steps:

1. Use the JS script located at `src/scripts/generateHash.js` to generate a new password hash. You need JavaScript (Node.js) installed. You can run the script by the following command in your terminal:

   ```bash
   node src/scripts/generateHash.js NEW_PASSWORD
   ```

   and then copy the outputed hash.

2. Now you need to create the environment variables storing the hashed password and the URL you want to protect. It has to be done on all of the following locations (depending on your usecase):

    - Netlify environment variables: (**IMPORTANT**)
        
        Navigate to `Project configuration/Environment variables/Environment variables`. Select `Add a variable`, `Add a single variable`. Enter the hash variable name by your choice (it's a good practice to make it capitalized with underscore as a word separator, if needed), e.g. `EXAMPLE_PASSWORD_HASH` (the name of the variable will be passed to the component in the following steps so it's only up to you how you name it; just remember it). Then copy the hash generated in previous step into the field "Values: Same value for all deploy context".

    - GitHub environment variables: (**RECOMMENDED**) 
        
        Some **secret** variables of the website project (like access tokens, passwords, etc.) are stored on GitHub in the following settings: `Settings/Security/Secrets and variables/Actions/Repository secrets`. Here you can see the entire list of environment variables that are used by the project. 
        
        Click on `New repository secret`. Enter the environment variable name (identical with the one you created on Netlify website) into the "name" field, paste the copied hash generated in the previous step to the field "Secret" (without " or ' around the hash), and click on `Add secret`.

    - local `.env` file: (**LOCAL DEVELOPMENT ONLY** &ndash; in limited mode operation)

        In your `.env` file, located at the project directory in your local development environment, add the variable `EXAMPLE_PASSWORD_HASH="COPIED_HASH"`.

        > ***NOTE (local development):*** Since the validation of the password is performed on a Netlify server (in fact, it's using a special Netlify serverless approach by utilizing the [Netlify Functions](https://docs.netlify.com/functions/overview/) interface), the popout window will not be able to validate the password locally! A *Network error* will appear instead. You can though validate the password against the generated hash manually using the bcrypt library directly. 
        >
        > Here is an example of such a code (you need [`bcryptjs`](https://www.npmjs.com/package/bcryptjs) to be installed) where it is necessary, in this case only, to escape the `$` symbol (i.e. replace every occurence of `$` in your hash by `\$`):
        > 
        > ```bash
        > node -e "import bcrypt from 'bcryptjs'; const pwd = 'heslo'; const hash = '\$2a\$12\$ApEHigLP8xR4fqOMsx16ce43UGm1kXM8CmaOcEtsX33bkPXa8mczi'; console.log(bcrypt.compareSync(pwd, hash));"
        > ```
        >
        > It should return `true` value.

3. Repeat the previous step for the URL you want to protect. So instead of the the variable name "EXAMPLE_PASSWORD_HASH", you will use e.g. "EXAMPLE_HIDDEN_URL" (the name of the variable will be passed to the component in the next step so it's only up to you how you name it). And instead of pasting the password hash, you will paste the URL you want to protect (e.g. `https://www.youtube.com/watch?v=EXAMPLE_VIDEO_ID`).

4. In your webpage you are creating (either `.astro` or `.mdx` file), import the `SecuredLink` component and use it like this, for example:

    ```astro
    ---
    import { SecuredLink } from '@/components/SecuredLink.astro';
    ---

    <SecuredLink 
        pwdVariable="EXAMPLE_PASSWORD_HASH" 
        urlVariable="EXAMPLE_HIDDEN_URL" 
        buttonId="auth-btn"
    >
        Click here to access the protected link.
    </SecuredLink>
    ```

    or this way in `.mdx` file:

    ```mdx
    ---

    ... Markdown header ...

    ---

    import { SecuredLink } from '@/components/SecuredLink.astro';

    <SecuredLink 
        pwdVariable="EXAMPLE_PASSWORD_HASH" 
        urlVariable="EXAMPLE_HIDDEN_URL" 
        buttonId="auth-btn"
    >
        Click here to access the protected link.
    </SecuredLink>
    ```

    > **IMPORTANT:** `pwdVariable` is the name of environment variable storing the password hash you created in preceding steps, **not** the hash itself! And `urlVariable` is the name of the environment variable storing the URL you want to protect, **NOT** the URL itself!

    Thats it! Now the link is protected by a password only you know. Netlify server knows only the hash and the protected URL.