# Configuration

All configuration of the Telex state machine is placed in a Json file (telex.json).

*Note: the rules for Json must be used strictly.*

### ESP Pins

The ESP pins can be assigned by their GPIO number (not board number):

    "PIN": {
        "TXD_GPIO": 5,
        "RXD_GPIO": 0,
        "RLY_GPIO": 4,
        "LED_GPIO": 2,
        "ONS_GPIO": 16,
        "TXD_INVERT": true,
        "RXD_INVERT": true
    },

Optional the TXD and RXD pins can be inverted dependent on the electronic design.

### Baud Rate

The baud rate for the software TTY (to Telex machine) can be set with:

    "BAUD": 50,

All baud rates below 100 can be used - also float value like 45.45 baud. The precision is limited by the timer raster of 1 ms. Typical values: 50, 75, 100 and 45.45 baud
