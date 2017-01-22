# Description
The Throttle Control Unit is a device that will sit at the front of the car on the Pedal Box Board, near the brake and throttle pedals. It senses the angle of each pedal to determine safely how much torque the motor controller should produce with the motor. It also reads a signal from the Brake System Plausibility Device (BSPD) located on the same board to sense if the BSPD has detected a fault.

# CAN Bus Communication
The Throttle Control Unit should periodically send out messages on CAN Bus detailing its current state including:
- Raw throttle input values
- Implausibility status
- Throttle curve in use (normal or boost)
- Temperature as read by onboard thermistor
- Brake System Plausibility Device status (boolean indicating whether a fault has occurred)
- Brake Pedal Active (boolean used by Power Control Unit to control brake lights)
- The following Inverter Initialization states **(should also be sent immediately upon change of state)**:
    - Waiting for Shutdown Circuit Initialization
    - Waiting for Tractive System Active
    - Waiting for driver (start button and brake pedal haven’t been pressed)
    - Enabling inverter (sent enable command, waiting for Ready to Drive Sound)
    - Ready to Drive (vehicle responds to throttle)

# Throttle Inputs
The control unit must take in three analog voltage readings, one for each of the 3 pedal sensors on the car. The brake pedal has one sensor and the throttle pedal has two sensors. The raw values of these readings should be periodically sent on the CAN Bus.

## Error & Implausibility Checking
The analog values must be checked for implausibility. Formula Hybrid requires that torque be shut off in less than one second if an implausibility fault is detected (EV3.5.4). FSAE requires that torque be shut off if an implausibility persists for over 100 msec (EV2.3.5).
The following are considered implausibilities:
- A deviation of more than 10% pedal travel between the two throttle sensors
- A failure of position sensor wiring which can cause an open circuit, short to ground, or short to sensor power.
    - To detect an open circuit, enable the pullup resistor on the Teensy input pin, so that an open circuit will show a high signal outside of the working range of the sensor. 
    - To detect a position sensor wiring failure, find the ranges of values coming from each sensor during normal operation of the foot pedals. Any values outside of these ranges could be caused by an open circuit, short to ground, or short to sensor power.

#### What to do if an implausibility is detected?
If an implausibility is detected, an error message should be sent out on CAN Bus detailing which implausibility has been detected. **This message should be periodically sent until the implausibility ceases to exist.** 

##### What happens next?
If the implausibility ceases (or ceases to be detected):
- A corresponding message should be sent on CAN Bus. 
- Normal throttle controls should be reinstated - i.e. the vehicle does not need to be restarted to reset an implausibility fault.

# Throttle Values Communication
The Throttle Control Unit must communicate with the Rinehart PM100DX motor controller using CAN Bus. 
When the vehicle is in Ready To Drive state: 
- Calculated torque values should be sent on CAN Bus
    - using the motor controller manufacturer documented torque CAN message id.
- Send a boolean CAN Bus message of whether or not the brake pedal is pressed. 
    - This message is used by the Power Control Unit in controlling the brake light.

# Energy Regeneration
Regenerating energy is allowed when the vehicle speed is greater than 5 kph (FSAE EV2.2.7). To use regenerative braking, send a negative value for torque. (TODO finish this)

# Vehicle Startup

[**See Google Doc for diagram**](https://docs.google.com/document/d/1P6u3YTCQn9NFeNZMx39_NKAdLOIr1kBXL8xD6fvI6Rs/edit#bookmark=id.p2ldf54ytkzy)

## Inverter Initialization (AKA _Enabling Inverter_ in diagram) and Ready to Drive State
Entering _Tractive System Active_ state takes place:
- Immediately after the Shutdown Circuit Initialization by the Power Control Unit
- The most common reasons for reverting to this state of the startup sequence is if the Cockpit BRB is pressed then reset 
- Also common is if the Tractive System Master Switch is removed then replaced
**It can reoccur any number of times afterwards without restarting the car.** See the Startup Sequence section of this document for a state diagram of the Inverter Initialization (AKA entering _Tractive System Active_ state).

## Startup Sequence
1. Wait for the Power Control Unit to send a CAN Bus message showing that it has entered the Shutdown Circuit Initialized state
2. Check if the Tractive System is really active. There will be a periodic message on the CAN Bus indicating if the Tractive System is active. This message may originate from the motor controller **or** a HyTech ECU (via the CAN Bus). When the Tractive System is active, proceed to the _Tractive System Active_ state. 
    - If the Tractive System never activates or becomes inactive:
        - The Throttle Control Unit should enter the _Tractive System Not Active_ state.
3. The driver must press the Start Button on the dashboard, and press the brake pedal simultaneously to proceed. Wait for a CAN Bus message showing the Start Button is pressed, along with detecting that the brake pedal is simultaneously pressed. The brake pedal threshold should be the same required to light up the brake lights.
4. Send the Inverter Enable command to the Rinehart PM100DX motor controller. Then wait for the motor controller to return a message that the inverter is enabled.
5. If the inverter successfully enables, send a Ready to Drive Sound (RTDS) Enable message on CAN Bus for the Dashboard Control Unit to read.
6. The Dashboard Control Unit will read the RTDS Enable message and sound the RTDS. After the RTDS, the Dashboard ECU will send a Ready to Drive Sound Finished message onto CAN Bus. The Throttle Control Unit should wait for this message, then enter Ready to Drive state, sending torque commands to the motor controller.
7. If after timeout periods the inverter does not successfully enable or RTDS does not sound, send an inverter disable message then proceed back to step 3 and wait for the driver to press the start button and brake pedal (TODO maybe this should declare a fault; any thoughts about sending inverter disable message?)

> If there is a Software Fault, BMS Fault, or IMD Fault, the Power Control Unit will enter a Fatal Fault state. Since the tractive system will be disabled, the Throttle Control Unit should enter the Tractive System Not Active State outlined in Step 2. (TODO maybe revert this to entering a fatal fault state)

When the Throttle Control Unit is in each state of the Inverter Enable process, a CAN Bus message should be sent out periodically that says what state the vehicle is in. A new message should be sent as soon as a new state is entered. See Communications on CAN Bus below.
Signal to Torque Translation
The analog voltage readings must be translated into torque values to be sent to the motor controller. The higher value of the two throttle control readings should be ignored. The team must decide on or create a throttle curve. This curve will be approximated by a function that takes in the lesser of the two throttle control readings, and outputs a torque value. That torque value will be transmitted onto CAN Bus for the motor controller to read. Torque should be adjusted using data from the motor controller in order to not draw more than 80 kW of power from the batteries in the FSAE competition [EV 2.2.1].
Boost Control
Boost Control is an optional feature that allows the driver to enable a temporary state of higher vehicle performance. Normally, the vehicle will operate within its nominal limits, but for short periods of time, extra torque may be useful. The basis of Boost Control is that after pressing a button, the throttle torque curve will change for ten seconds, during which more torque will be available to the driver.

Steps:
The driver will have the ability to press a boost button on the dashboard or steering wheel. When this button is pressed, a message will be sent over CAN Bus and read by the Throttle Control Unit. The Throttle Control Unit must ignore a boost button press message if there was one received within the previous 20 seconds.
For ten seconds after the message is received, a secondary ‘boosted’ throttle curve can be used that approaches the maximum ratings of the tractive system. After ten seconds, the Throttle Control Unit must switch back to using the normal throttle curve.
A valid boost button request should be acknowledged by a message on the CAN Bus. The message should be periodically sent until the boost is complete, followed by a message conveying that the boost is complete.
Boost Control should be ended immediately if any motor or motor controller thermal limits are exceeded.
Brake System Plausibility Device (BSPD)
The BSPD will be located on the same circuit board as the Throttle Control Unit. In the case of a fault, it will act via hardware to open the shutdown circuit. The Throttle Control Unit should read a signal from the BSPD and send out a message immediately on CAN Bus if the signal drops, indicating a BSPD fault. This message will be read by the Power Control Unit causing it to enter a Fatal Fault state. In order to make things easier in hardware and software, if a BSPD fault occurs, the vehicle must be completely turned off to clear the fault. Therefore, the software does not need to support a BSPD fault being cleared.
