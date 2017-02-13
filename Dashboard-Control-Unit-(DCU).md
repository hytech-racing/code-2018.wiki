# Description
The Dashboard Control Unit is located on the Dashboard Board. It is responsible for controlling dashboard lights, the Ready to Drive Sound, and reading any button presses on the dashboard. It also interfaces with an XBee for sending remote telemetry.
# Buttons
When a button is pressed, the ECU should assign that press an ID. This ID can be an incrementing number that overflows. A repeating message should be sent referencing which button was pressed and including the ID assigned to the press. The ID is used by receiving ECUs to differentiate separate presses.

The Start Button is the most important button connected to the Dashboard ECU. It must be pressed to proceed during two parts of the startup sequence. The ECU should listen for messages about the state of the vehicle in order to light up the button in distinct patterns. When the Power Control Unit enters “Waiting for driver” state, the button should flash to alert the driver that it needs to be pressed. When the Throttle Control Unit enters “Waiting for driver” state, the button should also light up in a meaningful way.

A Toggle Button and Select Button may be included on the dashboard. Their purpose would be to modify what is shown on an LCD screen, or some other custom use.

# Lights
* A GLV Power Light lights up automatically when the GLV system is powered. This is not controlled by software.
    * `light_active_1[0]`
* An IMD Fault Light must light up if an IMD Fault is declared by the Power Control Unit. If this fault is declared, the light should stay on until the GLV system is restarted.
    * `light_active_1[1]`
* A BMS Fault Light must light up if a BMS Fault is declared by the Power Control Unit. If this fault is declared, the light should stay on until the GLV system is restarted.
    * `light_active_1[2]`
* A BSPD Fault Light must light up if a BSPD Fault is declared by the Throttle Control Unit. If this fault is declared, the light should stay on until the GLV system is restarted.
    * `light_active_1[3]`
* A Cooling Fault Light must light up if a Cooling Fault is declared by the Cooling Control Unit.
    * `light_active_1[4]`
* A Communication Fault Light must light up if any ECU declares a Communication Fault by sending a specific CAN message, or if the Dashboard ECU detects a loss in communication.
    * `light_active_1[5]`
* A Motor Controller Fault Light must light up if the Motor Controller declares a fault. This light should turn off if the fault is cleared.
    * `light_active_1[6]`
* A Pedal Implausibility Fault Light must light up if the Throttle Control Unit declares a Pedal Implausibility. This light should turn off if the fault is cleared.
    * `light_active_1[7]`
* A General Fault Light should light up if any other fault is declared.
    * `light_active_2[0]`
* The Start Button Light must light up per the above Buttons section.
    * `light_active_2[1]`

A row of individually addressable WS2812B RGB LEDs will be used to indicate the amount of torque the driver is requesting from the motor controller. These LEDs can also indicate information by changing color. One possible use would be to differentiate positive torque vs negative torque (regeneration). Another possible use would be to indicate the state of charge of the Accumulator, though this may be better served with a numerical display.

# Sounds 🔊
## Ready to Drive Sound
The Ready to Drive Sound (RTDS) must sound when the Inverter enables, and the car is ready to drive. The Dashboard Control Unit should listen for a CAN message indicating that the Inverter is enabled (TODO listen for message from Motor Controller, or Throttle Control Unit?), then sound the RTDS for between 1 and 3 seconds. After that, the Dashboard Control Unit should send a Ready to Drive Sound Finished message on CAN Bus that will be read by the Throttle Control Unit causing it to enter Ready to Drive state.

# Displays
## LCD
An LCD screen may be mounted on the dashboard. This may be controlled by either the Teensy or the Raspberry Pi (TODO decide).
# XBee Remote Data
An XBee transceiver should be controlled by the Teensy to send certain messages to a remote site. On the remote end, another XBee + Teensy pair will be used to receive and interpret these messages, and show them on a computer.

Not all messages should be sent. The XBee is limited to 200 Kbps throughput (or less depending on range), so the Teensy should craft an occasional message (preferably >> 1Hz) that includes lots of information about the current state of the car, including but not limited to:
* Relevant ECU states
* Throttle information
* Motor controller information
* Temperatures
* States of charge

# Accelerometer / Gyroscope
(TODO this section)

# Communications on CAN Bus
The Dashboard Control Unit should periodically send out messages on CAN Bus detailing its current state including:
* Accelerometer / Gyroscope readings
* Temperature as read by onboard thermistor
When any dashboard buttons are pressed, a single CAN message should be broadcast:
* Start Button
* Boost Button
* Mark Button
* Toggle Button
* Boost Button
When the Ready to Drive Sound (RTDS) finishes sounding, a RTDS Ended message should be broadcast.