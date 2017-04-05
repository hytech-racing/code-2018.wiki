# Description 
The Power Control Unit sits at the back of the car on the Power Board. It latches the shutdown circuit, and has the ability to cut off the shutdown circuit via software. It also monitors voltages of the GLV battery and other signals. Each relay on the board has an indicator LED on the switching side, for use in troubleshooting.

# Vehicle Startup
## At teensy boot
The Inverter SSR `Pin D6` needs to come on when board is started
## Shutdown Circuit Initialization
The shutdown circuit begins on this board and travels through a number of safety systems on the car before powering the tractive system relays. The software requirements to close these relays and make the car enter the “Ready to Drive” state is a multistep process of which the Power Control Unit is responsible for only the first few steps. The following process is required for Shutdown Circuit initialization and occurs once at vehicle startup and never again. See the Startup Sequence of TCU for state diagram of this transition.

1. Check that both the IMD OKHS signal and the BMS DISCHARGE_OK signal is high. These can be checked via the resistor dividers on the board. If either signal is low, the shutdown circuit will not enable (which is not dependent upon software).
2. The driver must press the start button on the dashboard to continue the startup process. When the button is pressed, a message will be sent out on CAN  Bus that this ECU will read. After that, it can proceed with enabling the shutdown circuit.
3. Close the Software Switch SSR. In the case of a fault discovered by software, a message will be sent on CAN Bus. This ECU must read that message and open the software switch SSR. If the Software Switch SSR is opened at any point after its initial close during startup, it must not be closed again without fully turning off the GLV system.
4. Briefly (1 second is fine) close the software latch SSR. While the OKHS and DISCHARGE_OK signals stay high, and the software switch SSR is closed, the latch relay will stay closed, powering the shutdown circuit. The Software Latch SSR must only operate once, after which the GLV system must be powered off before it can be operated again.
    - Software SSRs are changed by turning on IMD SSR `Pin 11` and BMS SSR `Pin 10` when VCC Air state is reached

> When the Power Control Unit is in each state of the Shutdown Circuit Initialization process, a CAN Bus message should be sent out periodically that says what state the vehicle is in. A new message should be sent as soon as a new state is entered. See Communications on CAN Bus below.

# Voltage Monitoring
There are four resistor dividers that can be utilized to sense the voltage of the OKHS signal, DISCHARGE_OK signal, GLV battery, and Shutdown Circuit. The value of these resistors are R1=43kΩ and R2=12kΩ which means that the voltage computing function should be:
`voltage = analogRead() / 67.7;`
> The calculated real OKHS signal, DISCHARGE_OK signal, GLV battery, and Shutdown Circuit voltages should be periodically transmitted on the CAN Bus.

## Software Fault Shutdown
There are a number of reasons the tractive system should be shut off. Many of these are controlled in hardware, but there may be reasons for the Power Control Unit to open the Software Switch SSR. A CAN Bus message id should be chosen which if sent on the CAN Bus will be read by the Power Control Unit and cause it to open the Software Switch SSR and enter the Fatal Fault state. It would be useful to have this message also contain information about what error caused it.
IMD, BMS, or BSPD Fault

The OKHS and DISCHARGE_OK signals should be constantly monitored by the Power Control Unit. If either signal drops, a Fatal Fault state must be entered, and a message indicating this state must be sent out on CAN Bus.

The BSPD fault status will be monitored by the Throttle Control Unit. In the case that such a fault exists, the Throttle Control Unit will send a message on CAN Bus. The Power Control Unit should read this message and enter the Fatal Fault state.

In order to make things easier in hardware and software, if an IMD, BMS, or BSPD fault occurs, the vehicle must be completely turned off to clear the fault. Therefore, the software does not need to support an IMD, BMS, or BSPD fault being cleared.

# Communications on CAN Bus
The Power Control Unit should periodically send out messages on CAN Bus detailing its current state including:
- Calculated voltage of OKHS
- Calculated voltage of DISCHARGE_OK
- Calculated voltage of GLV battery
- Calculated voltage of Shutdown Circuit
- Calculated temperature as read by onboard thermistor
- Fault status of OKHS (boolean)
- Fault status of DISCHARGE_OK (boolean)


The following Shutdown Circuit Initialization states should be sent in a CAN Bus message periodically as well as immediately upon change of state.
- Waiting for IMD or BMS (if OKHS signal is low or DISCHARGE_OK signal is low)
- Waiting for driver (start button hasn’t been pressed)
- Latching VCCAIR (while the SSR is closed - this is when the AIRs close in a nominal situation)
- Shutdown Circuit Initialized (stays here unless an IMD, BMS, or Software fault occurs)
- Fatal Fault (stays here until GLV is restarted)
