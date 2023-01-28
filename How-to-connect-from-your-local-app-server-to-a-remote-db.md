Get POSTGRES_URL from Render:

* ![image](https://user-images.githubusercontent.com/3921494/215231983-972d34c7-3e36-42d8-935d-38bc8ba71d1c.png)

In packages/server/.env, replace and add ssl parameter:

* `POSTGRES_URL=postgres://gost_grants_tools_staging_db_user:<...>/gost_grants_tools_staging_db?ssl=true`

Restart your app server. You may need to get a new login link and log in again.