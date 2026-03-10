# Overview

The Active Alarms page lists all currently active alarms.

* **Timestamp**: The timestamp indicating when the alarm was raised.
* **Category**: The severity level of the alarm. If the background of this row is blinking, then the alarm is not acknowledged. If it is solid, then the alarm is acknowledged.
* **Alarm ID**: Numerical ID that corresponds with the alarm.
* **Description**: A helpful message to the operator about the cause of the alarm.

> [!NOTE]
> The description comes from a lookup table in the ROS system that matches the numerical alarm ID with its associated message. This means that you may make the assumption that for a given alarm ID, it will **always** have the same description.

To acknowledge an individual alarm, click it in the table to select it. Then click the ACKNOWLEDGE button on the bottom of the screen.

To acknowledge all active alarms, simply click the ACKNOWLEDGE ALL button on the bottom of the screen.

> [!TIP]
> This page supports keyboard navigation. To move up and down in the table, use the arrow keys. Press the `A` key to acknowledge the selected alarm, or `Shift + A` to acknowledge all alarms.

## Overview of the Alarms system:

The software on the boat features a complex, multi-layered alarm system to alert operators to dangerous or problematic conditions as soon as possible. The system monitors conditions across several key aspects of the boat, and raises alarms to operators to draw attention to the potential problem.

Alarms have severity levels to aid operators in determining the priority level of raised alarms. There are two types of alarms:
* A **"warning"** is an alarm raised by the system that indicates conditions are approaching their limits. In other words, a warning indicates that a higher severity alarm is likely to occur if conditions are not improved.
* An **"error"** (also called "fault") is an alarm which indicates that conditions have reached or exceeded their maximum allowed limits and the affected system may not be operating properly.

Alarms also have different states associated with them. An alarm can be:
* **ACTIVE**: The system has raised an alarm and the conditions that cause it are still present.
* **RESOLVED**: The system detects that the conditions which caused the alarm are no longer present.

There is an additional, independent state that are tracked by alarms:
* **ACKNOWLEDGED**: The alarm has been acknowledged by the operator. Acknowledgement primarily affects how the alarm is displayed to operators, and does not actually change the operating condition of the boat in any way.

## How alarms interact with the shore client:

In the alarm display, any active alarms are shown. Faults are always shown before warnings and if there are multiple faults, the newest one appears first.

The shore client also features the option to play an audible tone when at least one unacknowledged fault is active. This setting can be managed in the settings dialog.

On the active alarms page, all active faults are shown. Operators can acknowledge individual alarms on this screen, or all active alarms all at once. Acknowledging an alarm on your machine propagates to all other connected clients.