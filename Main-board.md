Main board contains all necessary parts to control the ROV.
- Mosfets, acting as ESC of the four motors.
- Mosfet for the external powerfull light.
- Microcontroller.
- Voltage regulators and wireless battery disconnector.
- RS485-UART converter.

You can download the PCB gerber here:
You can see some issues with the first model, that should have been solved on that final gerber.

# OTA (wireless updates)
Since USB-C connector is inside resin, i used a REED switch to trigger OTA update mode at board start-up.

# System start-up
Since battery it is always connected to main board, i used a REED switch to trigger a latch mosfet module that turns on/off system with a single pulse.