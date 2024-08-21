# Backend: Development Setup

I am using a local postgres server currently we can change this in the future if we want to.

1. `npm i`
2. Create a .env file for the postgresql database details 
```
DB_PASSWORD="InputPassword"
DB_USERNAME="InputUsername"
DB_NAME="InputDBName"
DB_HOST="InputHost"
DB_PORT="InputPort"
```
3. For development purposes i am using ngrok to expose my localhost for use in conjunction with the webhook to receive data from ttn.


