## Overview

The Data page facilitates downloading data from the boat during runs.

On the left of the screen is the data download window. Select a timeframe to select data from and then click download. A CSV file will be downloaded with data from the database.

On the right side of the screen is the Session List. This table is purely for informational purposes, showing you the start and end times for sessions. This is useful because if you want to download data for a specific session, you can use the times recorded in the Session List.

## About the Session System

**Sessions** are a system used by the shore server to keep track of the state of the boat at any given time. A session indicates a timeframe in which the boat system was turned on up to the point it was turned off. 

As soon as the boat connects to the shore server, it begins a new session. Then, any information it receives is stored into the internal buffers (and uploaded to the database). If a new client connects in the middle of a session, they will be sent all the information starting from the beginning of the session. Once the boat disconnects, the session is concluded.

> [!INFO]
>
> **Motivation for Sessions**
> 
> Before sessions, a client needed to be connected to the shore server before the boat was started in order to receive all information about the boat. If the boat was started first and then a client connected, the user could only see information that came in starting with the time that they connected. What if we wanted to see logs or alarms from before we connected?
> 
> To remove this restriction, the shore server needed to "remember" what data the boat has sent it so that it could send that data to a new client when it connects, effectively "catching them up to speed." But a new problem comes up. If the boat is cycled on and off for testing purposes, all those test runs will be shown together. This is not wrong, but to make it easier to compartmentalize data, the shore server keeps track of "sessions" which indicate a cycle.
