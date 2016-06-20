# Atlas Scientific pH Sensor

* [Product page](https://www.atlas-scientific.com/product_pages/kits/ph-kit.html)
* [Documentation](http://atlas-scientific.com/_files/_datasheets/_circuit/pH_EZO_datasheet.pdf)

### Johnny-Five + Grow.js example
Note: for this to work, the circuit needs to be I2C mode. Instructions for this can be found in the [documentation](http://atlas-scientific.com/_files/_datasheets/_circuit/pH_EZO_datasheet.pdf).

```javascript
// Require the Grow.js build and johnny-five library.
var GrowInstance = require('Grow.js');
var five = require('johnny-five');
var ascii = require('ascii-codes');

// Create a new board object
var board = new five.Board();

// When board emits a 'ready' event run this start function.
board.on('ready', function start() {
    // This must be called prior to any I2C reads or writes.
    this.i2cConfig();

    var pH_reading;

    // Create a new grow instance.
    var grow = new GrowInstance({
        name: 'pH sensor', // The display name for the thing.
        desription: 'Atlas Scientific pH sensor',
        username: 'YOURUSERNAMEHERE', // The username of the account you want this device to be added to.
        properties: {},
        actions: {
            log_ph_data: {
                name: 'pH sensor', 
                template: 'sensor',
                type: 'pH', // Currently needed for visualization component... HACK.
                schedule: 'every 1 second',
                function: function () {
                    // Request a reading
                    board.i2cWrite(0x63, [0x52, 0x00]);
                    // Read response.
                    board.i2cRead(0x63, 0x00, 7, function (bytes) {
                        var bytelist = [];
                        if (bytes[0] === 1) {
                            for (i = 0; i < bytes.length; i++) {
                                if (bytes[i] !== 1 && bytes[i] !== 0) {
                                    bytelist.push(ascii.symbolForDecimal(bytes[i]));
                                }
                            }
                            pH_reading = bytelist.join('');
                        }
                    });

                    // // Send value to Grow-IoT
                    grow.sendData({
                      type: 'pH',
                      value: pH_reading
                    });
                }
            }
        },
        events: {
            check_ph_data: {
                name: 'Check ph data',
                on: 'log_ph_data', // Adds Listener for action event.
                function: function () {
                    return;
                }
            }
        }
    });
});
```
