# Not working yet.  

Most command lines were run in PowerShell as administrator.  
- Exceptions?
     - `git clone...`  

*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  

Install [Postgres](https://www.postgresql.org/download/windows/)  
- Take all defaults
- Create your "postgres" user password *using just letter and number characters*
- Didn't launch Stackbuilder
- `psql -h localhost -p 5432 -U postgres`
    - `CREATE DATABASE usdr_grants;`
    - `CREATE DATABASE usdr_grants_test;`
    - `exit`

Install nvm and node  
- Remove any existing nvm and node installations, caches, etc. (see link below)
- Install nvm
    - https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows

Set up repository  
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`
- `cd usdr-gost`
- `nvm install v14.19.0`
- `nvm use v14.19.0`
- `npm i yarn@^1.22.4 -g`
- `yarn run setup`
- Create .env.bat files from client & server .env.example files.
- `cd packages\server`
- Modify the packages\server\knexfile.js as described [here](https://stackoverflow.com/questions/43300661/is-there-any-alternative-to-putting-the-password-in-the-knexfile), EXCEPT that you must put your actual password instead of the Javascript variable. Don't commit/push this file!
- `yarn db:migrate`
- `yarn db:seed`
- `yarn start:server` **FAIL**
