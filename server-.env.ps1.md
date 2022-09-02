$Env:POSTGRES_URL="postgresql://postgres:_**POSTGRES_USER_PASSWORD_HERE**_@localhost:5432/usdr_grants"  

\# integration tests will use this postgres url  
$Env:POSTGRES_TEST_URL="postgresql://postgres:_**POSTGRES_USER_PASSWORD_HERE**_@localhost:5432/usdr_grants_test"  

$Env:COOKIE_SECRET="itsasecretsecretsecret"

$Env:API_DOMAIN="http://localhost:3000"  
$Env:WEBSITE_DOMAIN="http://localhost:8080"  

$Env:ENABLE_GRANTS_SCRAPER="true"  
$Env:GRANTS_SCRAPER_DATE_RANGE="7"  
$Env:GRANTS_SCRAPER_DELAY="1000"  
$Env:NODE_OPTIONS="--max_old_space_size=4076"  
$Env:NODE_ENV="development"  
$Env:TEST_EMAIL_RECIPIENT=""  

\# There are two alternate paths for sending emails (primarily used for login): Amazon SES and Nodemailer.  
\# You only need one of them configured at a time; in dev, you probably want to use Nodemailer, which uses a  
\# regular SMTP server (e.g. from Gmail). See README.md for more advice on how to configure this.  

\# AWS SES:  
$Env:AWS_ACCESS_KEY_ID=""  
$Env:AWS_SECRET_ACCESS_KEY=""  
$Env:AWS_DEFAULT_REGION="us-east-1"  
$Env:SES_REGION="us-east-1"  
$Env:NOTIFICATIONS_EMAIL="grants-identification@usdigitalresponse.org"  

\# Email Server:  
$Env:NODEMAILER_HOST="smtp.gmail.com"  
$Env:NODEMAILER_PORT="465"  
$Env:NODEMAILER_EMAIL="_**EMAIL_ADDRESS_OF_YOUR_ACCOUNT_FOR_LOCAL_SERVER_TO_USE**_"  
$Env:NODEMAILER_EMAIL_PW="_**APP_PASSWORD_FOR_THAT_ACCOUNT**_"  