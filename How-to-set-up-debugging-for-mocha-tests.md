_Notes_
* Dependent on this code: `https://github.com/usdigitalresponse/usdr-gost/pull/854`
* May not work in Docker environment yet.

Instructions
* Install the Mocha Test Explorer extension in VSCode
* ![image](https://user-images.githubusercontent.com/3921494/214442034-3ddbcb6f-e7c1-447b-94a8-e6d999227694.png)
* Open the Testing panel
* ![image](https://user-images.githubusercontent.com/3921494/214442914-555d6a78-e82a-4461-9dff-b36c44dad1fb.png)
* Hit the "debug" icon to debug tests. Under the hood, this will run the debug target that is listed in `launch.json`, which runs the relevant task in `tasks.json`. In turn, this runs the scripts in `mocha_setup`

