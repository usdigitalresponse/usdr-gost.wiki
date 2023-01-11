Copy from Windows filesystem to WSL Ubuntu filesystem:

`cp /mnt/c/Users/chris/Downloads/testUSDRUserUploadErrors.xlsx packages/server/__tests__/db/`

Run a single test file

`docker compose exec --workdir /app/packages/server app yarn test:userimport`