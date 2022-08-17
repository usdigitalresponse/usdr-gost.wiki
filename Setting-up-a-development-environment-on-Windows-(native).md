# Not working yet.  

Command lines were run in PowerShell as administrator.  
*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  

- Install [Postgres](https://www.postgresql.org/download/windows/)
    - Take all defaults
    - Create your "postgres" user password
    - Didn't launch Stackbuilder
    - `psql -h localhost -p 5432 -U postgres`
        - `CREATE DATABASE usdr_grants;`
        - `CREATE DATABASE usdr_grants_test;`
        - `exit`

- Remove any existing nvm and node installations.
- Install nvm
    - https://docs.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-windows
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`
- `cd usdr-gost`
- `nvm install v14.19.0`
- `nvm use v14.19.0`
- `npm i yarn@^1.22.4 -g`
- `yarn run setup`
    - Fails with `gyp ERR! UNCAUGHT EXCEPTION`
    - [Full error](https://docs.google.com/document/d/1DSQzo_9nDjhKSYE8Ri_Be8otpaSzowxJjEQ42a0G9qw/edit?usp=sharing)
- **How to deal with .env files?**
