# Ruuvi Station Wiki

## Gateway

With this feature you can let the app act as a gateway, forwarding RuuviTag measurements to a http endpoint using POST requests.

### Setup
The app will act as a gateway when:
1. Background scanning is enabled
2. A valid url has been set in app settings or tag settings

If the 2 points are fulfilled the app will POST background scanning results to the URL.

URL set in app settings will get all the tags in one POST. URLs set per tag in tag settings will only get data for that specific tag, that way it is possible to use different backends per tag if so is desired.
Both URL is app settings and tag settings can be set at the same time.

(The app only sends measurements for tags added in the app.)


### Data format
For urls set in app settings the HTTP POST format is the following:
```
{
    time: Date,
    deviceId: String, // configurable in app settings, default is UUID generated on first start
    tags: [RuuviTag],
    eventId: String   // UUID for this request
}
```

For urls set in tag settings body looks like this:
```
{
    time: Date,
    deviceId: String, // configurable in app settings, default is UUID generated on first start
    tag: RuuviTag,
    eventId: String   // UUID for this request
}
```

The RuuviTag object is structured like this:
```
{
    id: String,     // mac adress
    url: String,    // if tag is in URL mode
    rssi: Int,
    updateAt: Date, // when the tag was last seen
    dataFormat: Int,
    name: String,   // if a name was set in tag settings
    temperature: Double,
    humidity: Double,
    pressure: Double,

    // data format 3 & 5
    accelX: Double,
    accelY: Double,
    accelZ: Double,
    voltage: Double,

    // data format 5
    txPower: Double,
    movementCounter: Int,
    measurementSequenceNumber: Int
}
```

The are more properties in the RuuviTag object but those are not relevant to the gateway feature and are planned to be removed in future versions.
