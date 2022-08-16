Command lines were run in PowersShell as administrator.  
*Modified from instructions in [Readme.MD](https://github.com/usdigitalresponse/usdr-gost).*  
- Install NodeJS : [https://nodejs.org/en/download/](https://nodejs.org/en/download/)
    - Take all defaults
- Install [Postgres](https://www.postgresql.org/download/windows/)
    - Take all defaults
    - Create your superuser password
    - **TODO** Start server
- `cd *parent-directory-of-repository*`
- `git clone https://github.com/usdigitalresponse/usdr-gost.git`
- `cd usdr-gost`
- `nvm install v14.19.0`
- `nvm use v14.19.0`
    - Fails with `exit status 145: The directory is not empty.`
- `npm i yarn@^1.22.4 -g`
- `yarn run setup`
    - Fails with `gyp info spawn args ]
gyp ERR! UNCAUGHT EXCEPTION
gyp ERR! stack Error: spawn C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\MSBuild\15.0\Bin\MSBuild.exe ENOENT
gyp ERR! stack     at Process.ChildProcess._handle.onexit (node:internal/child_process:283:19)
gyp ERR! stack     at onErrorNT (node:internal/child_process:478:16)
gyp ERR! stack     at processTicksAndRejections (node:internal/process/task_queues:83:21)
gyp ERR! System Windows_NT 10.0.19043
gyp ERR! command "C:\\Program Files\\nodejs\\node.exe" "C:\\Users\\chris\\Documents\\Github\\usdr-gost\\node_modules\\node-gyp\\bin\\node-gyp.js" "rebuild" "--verbose" "--libsass_ext=" "--libsass_cflags=" "--libsass_ldflags=" "--libsass_library="
gyp ERR! cwd C:\Users\chris\Documents\Github\usdr-gost\node_modules\node-sass
gyp ERR! node -v v16.17.0
gyp ERR! node-gyp -v v3.8.0
gyp ERR! This is a bug in `node-gyp`.




error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.`