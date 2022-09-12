May not work. Try https://github.com/usdigitalresponse/usdr-gost/wiki/Setting-up-a-development-environment-on-Windows-using-WSL instead.

_Currently allows you to run frontend and backend servers and connect to them.  
Does not allow you to `git commit` without using `--no-verify`.  
Also does not allow running automated tests._  

*This will take a few hours (or longer if you hit errors)*  
*Requires:* git command line 

Clone repository (Powershell as yourself, e.g., non-Administrator)  
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`

Install [Postgres](https://www.postgresql.org/download/windows/)  
- Take all defaults
- Create your "postgres" user password *using just letter and number characters*
- Don't launch Stackbuilder
- Powershell as yourself
- `psql -h localhost -p 5432 -U postgres`
    - `CREATE DATABASE usdr_grants;`
    - `CREATE DATABASE usdr_grants_test;`
    - `exit`

Install nvm and node (PowerShell as Adminstrator)  
- Install nvm
    - https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows
    - Remove any existing nvm and node installations, caches, etc., as described.
- `cd *parent-directory-of-repository*\usdr-gost`
- Lookup node version in [.nvmrc](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/.nvmrc)
- Use it to install node, e.g   
    - `nvm install v16.14.0`
    - `nvm use v16.14.0`
- `npm i yarn@^1.22.4 -g`
- *You will have to run PowerShell as Administrator if you need to upgrade Node in the future.*

Configure repository (PowerShell as yourself)    
- `cd *parent-directory-of-repository*\usdr-gost`    
- `yarn run setup`
- Create .env.ps1 files from client & server .env.example files (e.g., `packages\server\.env.example`).
    - [Example client file](https://github.com/usdigitalresponse/usdr-gost/wiki/client-.env.ps1)
    - [Example server file](https://github.com/usdigitalresponse/usdr-gost/wiki/Server-.env.ps1)
- `..\server.env.ps1`
- `yarn db:migrate`
- `yarn db:seed`

Verify frontend server runs (another PowerShell session as yourself)    
- `..\client.env.ps1`
- `yarn start:client`  
- Wait for  
    - `App running at:`
    - `- Local:   http://localhost:8080/`
- If you get errors: `Expected linebreaks to be 'LF' but found 'CRLF'  linebreak-style`, try this change in [.eslint.js](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/packages/client/.eslintrc.js) (but don't check it in!):

`@@ -22,6 +22,7 @@ module.exports = {`  
`     'func-names': 'off'  ,`  
`     'vue/multi-word-component-names': 'off',`  
`     'vue/no-mutating-props': 'off',`  
`+    'linebreak-style': ["error", "windows"],` <<<<<<<<<<  
`   },`  
`   overrides: [`  

Verify backend server runs (PowerShell as yourself)  
- `.\packages\server\.env.ps1`
- `yarn start:server`
- Wait for `App running on port 3000!`

Set up connection to email server  
- Follow instructions for "Setup Gmail" in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost)
- You may want to set up a new Gmail account
- Restart backend server after editing and running `.\packages\server\.env.ps1`

Add yourself as a user
- `psql -h localhost -p 5432 -U postgres`
    - `\c usdr_grants;`
    - `insert into users (email, name, role_id, agency_id, tenant_id) values ('your.email.here’ , 'your name here', 1, 0, 1);`
    - `exit`

Login
- In browser: `http://localhost:8080/`
- You should get an email containing a login link that will get you into your local server.

*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  
