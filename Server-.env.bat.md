$Env:POSTGRES_URL="postgresql://postgres:_**PASSWORD_HERE**_@localhost:5432/usdr_grants"
$Env:POSTGRES_TEST_URL="postgresql://postgres:_**PASSWORD_HERE**_@localhost:5432/usdr_grants_test"

$Env:COOKIE_SECRET="itsasecretsecretsecret"

$Env:API_DOMAIN="http://localhost:3000"
$Env:WEBSITE_DOMAIN="http://localhost:8000"

$Env:STATE_NAME="Nevada"

$Env:ENABLE_GRANTS_SCRAPER="true"
$Env:GRANTS_SCRAPER_DATE_RANGE="7"
$Env:GRANTS_SCRAPER_DELAY="1000"
$Env:NODE_OPTIONS="--max_old_space_size=4076"
$Env:NODE_ENV="development"
$Env:TEST_EMAIL_RECIPIENT=""