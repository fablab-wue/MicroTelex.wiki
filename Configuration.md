# Configuration

All configuration of the Telex state machine is placed in a Json file (telex.json).

*Note: the rules for Json must be used strictly.*

### Configuration Name

The name entry os for description of the config file

    "NAME": "ESP8266 on Wemos D1 mini",

### ESP Pinout

The ESP pins can be assigned by their GPIO number (not board number):

    "PIN": {
        "TTY_TX": { "GPIO": 5, "INVERT": true },
        "TTY_RX": { "GPIO": 0, "INVERT": false },
        "PWR_ON": { "GPIO": 4, "INVERT": false },
        "LED_ST": { "GPIO": 2, "INVERT": true },
        "SW_LIN": { "GPIO": 16, "INVERT": false }
        },

Optional the TXD and RXD pins can be inverted dependent on the electronic design.

### Baud Rate

The baud rate for the software TTY (to Telex machine) can be set with:

    "TTY_BAUD": 50,

All baud rates below 100 can be used - also float value like 45.45 baud. The precision is limited by the timer raster of 1 ms. Typical values: 50, 75, 100 and 45.45 baud

### Dial Mode

Dependent of your teletype it can dial with a number switch (pulse dial) or can dial over the TTY keyboard

    "DIAL_MODE": 0,

0 = pulse dial (TW39)
1 = key dial in Baudot-Murray-code (TWM)

> Noe: some electronic TTYs (e.g. Siemens T1000) use their keyboard for dialing but convert it internally into pulse dialing

### TTY ID

Most teletypes can send their own ID (TN, German: Teilnehmerkennung) on request. For teletypes without this capability a TN can be set in the config file, that the software can emulate the TN response.

    "FAKE_TN": "12345 abc d"
