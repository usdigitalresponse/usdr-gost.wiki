**Note! Dependent on this code: `https://github.com/usdigitalresponse/usdr-gost/pull/854`**

* Install the Mocha Test Explorer extension in VSCode
* Open the Testing panel, hit the "debug" icon to debug tests. Under the hood, this will run the debug target that is listed in `launch.json`, which runs the relevant task in `tasks.json`. In turn, this runs the scripts in `mocha_setup`

