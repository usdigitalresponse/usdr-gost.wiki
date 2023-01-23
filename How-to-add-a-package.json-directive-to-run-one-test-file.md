[/home/chrisxkeith/Github/usdr-gost/packages/server/package.json](https://github.com/usdigitalresponse/usdr-gost/blob/_staging/packages/server/package.json)

In the scripts section:

    "test:xyz": "NODE_ENV=test SUPPRESS_EMAIL=true mocha --exit --bail --require __tests__/api/fixtures.js __tests__/api/userImporter.test.js",

`docker compose exec --workdir /app/packages/server app yarn test:xyz`