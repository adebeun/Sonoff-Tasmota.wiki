## AZ7798 CO2 Meter/Datalogger (Serial)
<img src="https://raw.githubusercontent.com/wiki/adebeun/Sonoff-Tasmota/az7798-front.jpg" align=right width=240>

The AZ7798 CO2 Meter/Datalogger appears to be made by [AZ Instrument](https://www.az-instrument.com.tw), but other branded versions also exist.

The CO2 meter is already provided with a PC interface in the form of a logic-level (3V3) serial port, through a 2.5mm stereo jack on the back. The Wemos D1 Mini is connected to this serial port instead and the PC interface is no longer available.

### Connecting the AZ77898 to a Wemos D1 mini

<img src="https://raw.githubusercontent.com/wiki/adebeun/Sonoff-Tasmota/az7798-screws.jpg" align=right width=240>

The Wemos D1 mini is fitted inside the meter enclosure. This requires the enclosure to be opened. There are four screws. Two of the screws are hidden behind the type label. Use the point of a small knife to cut holes in the label. There are also two clips at the top of the enclosure. To release those, gently pry apart the bottom of the enclosure. The grey band between the two halves can now be lifted up and expose the clips at the top. A push with a flat-blade screwdriver will then release the clip.

Once the enclosure is opened, disconnect the two serial port wires from the socket on the back panel. The black wire (0V) can remain connected. Connect these two wires to TX and RX of the Wemos D1 Mini.

<img src="https://raw.githubusercontent.com/wiki/adebeun/Sonoff-Tasmota/az7798-wiring.jpg" align=right width=480>

| Wemos D1 Mini  | AZ7798 |
|---|---|
|TX   |wire with stripe|
|RX   |wire without stripe|

The power supply for the Wemos D1 Mini is taken directly from the power supply for the meter, which is a 5V external power supply. Connect two wires from the incoming power supply and connect to the Wemos D1 Mini 5V and G terminals.

