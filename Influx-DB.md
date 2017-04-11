Grow-IoT supports the option of storing event data in [Influx DB](https://www.influxdata.com/)

Run an instance of Influx locally or in the cloud, modify the `INFLUX_URL` environment variable accordingly (see `dev-settings.json` for an example).

Then running Meteor with your settings:

```bash
meteor --settings dev-settings.json
```

The default is `localhost`.