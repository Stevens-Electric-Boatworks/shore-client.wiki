# Overview

The Active Alarms page lists all currently active alarms.

## Overview of the Alarms system:

The software on the boat features a complex, multi-layered alarm system to alert operators to dangerous or problematic conditions as soon as possible. The system monitors conditions across several key aspects of the boat, and raises alarms to operators to draw attention to the potential problem. When an alarm is raised, the boat sends that information to Waterboard (its internal display program) as well as the shore server. The alarms are then propagated to all clients that are connected for review. 

Alarms have severity levels to aid operators in determining the priority level of raised alarms. There are two types of alarms:
* A **"warning"** is an alarm raised by the system that indicates conditions are approaching their limits. In other words, a warning indicates that a higher severity alarm is likely to occur if conditions are not improved.
* An **"error"** (also called "fault") is an alarm which indicates that conditions have reached or exceeded their maximum allowed limits and the affected system may not be operating properly.

Alarms also have different states associated with them. An alarm can be:
* **ACTIVE**: The system has raised an alarm and the conditions that cause it are still present.
* **RESOLVED**: The system detects that the conditions which caused the alarm are no longer present.

There is an additional, independent state that are tracked by alarms:
* **ACKNOWLEDGED**: The alarm has been acknowledged by the operator. Acknowledgement primarily affects how the alarm is displayed to operators, and does not actually change the operating condition of the boat in any way.

## How alarms interact with the shore system:

In the alarm display, any active