Command lines were run in PowersShell as administrator.  
*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  
- Install NodeJS : [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
    - Take all defaults
- Install [Postgres](https://www.postgresql.org/download/windows/)
    - Take all defaults
    - Create your superuser password
    - **TODO** [Start server?](https://stackoverflow.com/questions/36629963/how-can-i-start-postgresql-on-windows)
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`
- `cd usdr-gost`
- `nvm install v14.19.0`
- `nvm use v14.19.0`
    - Fails with `exit status 145: The directory is not empty.`
- `npm i yarn@^1.22.4 -g`
- `yarn run setup`
    - Fails with `gyp ERR! UNCAUGHT EXCEPTION`
- **How to deal with .env files?**
