# Installation to ESP

1. Download the MicroPython firmware from [micropython.org](http://micropython.org/download) dependent on ESP type

2. Flash firmware to ESP as described in the link above

3. Start a tool which supports download Python files to ESP like [uPyCraft](https://github.com/DFRobot/uPyCraft) or [mpfshell](https://github.com/wendlers/mpfshell)

4. Download all Python (\*.py) and Json (\*.json) files from folder "workSpace" to ESP

5. Optional: Establish WLAN connection to use WebREPL and/or Telnet.
   E.g. use module [WiFiManager](https://github.com/tzapu/WiFiManager)

6. To use the USB connection to type and display ASCII characters import module "screen" and start it with:

        import screen
        screen.run()

    This example code gets inputs from stdin (keyboard), convert it to Baudot-Murray-code and send it to software TTY. All inputs to software TTY are converted to ASCII and put to stdout (screen).
