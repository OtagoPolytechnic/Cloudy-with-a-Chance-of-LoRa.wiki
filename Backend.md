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
3. For development purposes i am using ngrok to expose my localhost for use in conjunction with the webhook to receive data from ttn. `ngrok https [API PORT]`

4. I have put together a very basic webhook while we are working with a local postgres server we will need our own webhooks the baseurl is what will change with your internet facing URL which I am getting from ngrok.
![image](https://github.com/user-attachments/assets/247a76b8-6121-4da8-956a-28a0eb16c82f)
