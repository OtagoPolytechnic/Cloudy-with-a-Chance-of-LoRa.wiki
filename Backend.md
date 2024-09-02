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


```
app.post('/receive-data', async (req, res) => {
    try {
      const device_id = req.body.end_device_ids.device_id;
      const humidity = req.body.uplink_message.decoded_payload.humidity;
      const temperature = req.body.uplink_message.decoded_payload.temperature;

      if (!device_id || typeof temperature !== 'number' || typeof humidity !== 'number') {
        return res.status(400).send('Invalid data');
      }
  
      await pool.query(
        'INSERT INTO sensor_data (device_id, temperature, humidity) VALUES ($1, $2, $3)',
        [device_id, temperature, humidity]
      );
  
      res.status(200).send('Data received');
    } catch (err) {
      console.error(err);
      res.status(500).send('Server Error');
    }
  });
```
Our current method of receiving data is setup for use with our Temperature and Humidity Sensors

1. Is from the req.body we can get humidity, device and temperature
2. We then validate the data and if it fails we will return and invalid data msg.
3. Then we will query the data into the database.

We will need to setup a datacleanup after a set time (Discussed likely data wont be a large amount so wont be an issue for a while But we are discussing ways so prune and maybe keep some historic data).

Webhook:
The webhook takes in all the data from the weather station so the recieve_data block will need to be updated to check what data is given so it can decide where its sending the data.