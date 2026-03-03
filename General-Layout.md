This document describes the general layout of the shore application.

## Overview

<img alt="image" src="https://github.com/user-attachments/assets/2572bf6b-3429-4e66-a0b1-ee2386720f3b" />


### Status Bar

The status bar shows basic information critical to the operation of the application. **It is set up so that during racing, when everything is OK all the bars are green.** If any bars are not green, you can easily figure out where to start troubleshooting.

**SIT Electric Boatworks**

In case you forget who we are. ;)

**CAN Bus Status**

Shows the state of the CAN bus on the boat.

| State           | Description                                                                                                                        |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| CAN BUS UNAVAIL | The state of the CAN bus is unknown, likely because the boat is not connected.                                                     |
| CAN BUS OFFLINE | There is a connection to the boat and it is reporting that the CAN bus is offline.                                                 |
| CAN BUS TEST    | Shows when running a ROS test script and fake values are being used. When trying to get real sensor data, you should not see this. |
| CAN BUS OK      | There is a connection to the boat and it reports no problems with the CAN bus.                                                     |


**System Status**

Shows the state of the alarms system.

| State           | Description                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------- |
| SYSTEMS UNAVAIL | The state of the alarms system is unknown, likely because the boat is not connected.        |
| ACTIVE ALARMS   | At least one `ERROR` type alarm is active.  |
| SYSTEMS OK      | No `ERROR` type alarms are currently active.                                                |

> [!NOTE]
> A `WARNING` type alarm will not change the status bar. Additionally, if the state is `ACTIVE ALARMS`, acknowledging the alarms will not remove this state. The alarms need to be resolved (and hence no longer considered active) for this state to reduce to `SYSTEMS OK`.

**Connection Status**

Shows the state of the connection between the shore CLIENT and the shore SERVER. This does **NOT** have anything to do with the boat, it only determines whether your machine is able to make a connection to the central shore server.


| State          | Description                                                                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CONNECTION ERR | Something has gone wrong and the client has stopped attempting connections to the shore server. Try reloading the page and checking your Internet connection. |
| CONNECTING     | The client is not currently connected but is making attempts to connect.                                                                                      |
| CONNECTION OK  | The client is connected to the shore server.                                                                                                                  |
> [!NOTE]
> When the state is `CONNECTION OK`, the status bar will also show you the round-trip time between your client and the server (aka ping) in milliseconds. If the ping is over one second, the bar will turn yellow.

**Boat Time**

Shows two things: a) the time according to the boat or your system, and b) whether the boat is connected. See the table below.

| State  | Description                                                                                                                                   |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Gray   | A packet has not been received from the boat in over 5 seconds. The time will show your client's system time.                                 |
| Yellow | A packet has not been received from the boat in over 1.5 seconds. The time is still showing the boat's time (and it probably is not ticking). |
| Green  | A packet from the boat was received in the last 1.5 seconds. The time shown is the time according to the boat.                                |

### Alarm Display

If there are any active alarms, the latest, most severe alarm will be shown on the bottom of the screen. `ERROR` type alarms are shown in red, and `WARNING` type alarms are shown in yellow. You can then acknowledge them from whatever page you are on by clicking the acknowledge button.

> [!NOTE]
> The alarm display does not show up when you are on the ACTIVE ALARMS page since you can see all alarms there.


### Buttons Bar

The buttons on the bottom of the page navigate you to other pages within the software. Some things to know:

* If there are any **unacknowledged** `ERROR` type alarms, the ACTIVE ALARMS button will flash red.