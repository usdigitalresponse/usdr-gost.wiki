# Not working yet.  

*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  

Clone repository (Powershell as yourself, e.g., non-Administrator)  
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`
- Use a PowerShell as non-Admin for git command line in the future.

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
    - Remove any existing nvm and node installations, caches, etc. (see link below)
- `cd *parent-directory-of-repository*\usdr-gost`    
- `nvm install v14.19.0`
- `nvm use v14.19.0`
- `npm i yarn@^1.22.4 -g`

Configure repository (PowerShell as yourself ???)    
- `cd *parent-directory-of-repository*\usdr-gost`    
- `yarn run setup`
- Create .env.bat files from client & server .env.example files (e.g., `packages\server\.env.example`).
    - [Example client file](https://github.com/usdigitalresponse/usdr-gost/wiki/client-.env.bat)
    - [Example server file](https://github.com/usdigitalresponse/usdr-gost/wiki/Server-.env.bat)
- Modify `packages\server\knexfile.js` as described [here](https://stackoverflow.com/questions/43300661/is-there-any-alternative-to-putting-the-password-in-the-knexfile), EXCEPT that you must put your actual password instead of the Javascript variable. Don't commit/push this file!
- `yarn db:migrate`
- `yarn db:seed`

Verify backend server runs (PowerShell as yourself ???)  
- `yarn start:server`
- Wait for `App running on port 3000!`

Verify frontend server runs (another PowerShell session as yourself ???)    
- `yarn client:start` _**FAIL**_  
- Wait for `... to come...`

_**TODO**_ Set up connection to email server