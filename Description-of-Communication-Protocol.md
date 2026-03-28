## How to use this document.

* Anywhere you see the word "Const" in a type definition, that means that the parameter should be set to that EXACT value. For example, data messages sent to the shore server from the boat MUST have the `type` parameter set to the EXACT string `data` and nothing else. Not `Data` or `data `. This is especially important for any constant numbers, which should be set as a JSON number, and not a number inside a string (unless otherwise indicated).

## Connection Services

**Client/Boat Identification**
Identifies the connected client to the shore server as either an observer client (i.e. the shore client) OR the boat.
* Shore client sends this message to server.
* Server responds with all alarms and logs from the current session.

| Parameter | Type         | Contents           |
| --------- | ------------ | ------------------ |
| `type`    | Const string | `ident`            |
| `message` | Const string | `boat` OR `client` |

Example Message
```json
{
	"type": "ident",
	"message": "client"
}
```


**Session Initialization**
Begin a new session. Indicates to shore clients that they should clear their alarms and logs from memory.
* Server sends this message to shore clients.

| Parameter   | Type         | Contents                                      |
| ----------- | ------------ | --------------------------------------------- |
| `type`      | Const string | `session`                                     |


**Ping/Pong**
Test connection to the shore server and get round trip time.
* Any client sends this message to server.
* Server replies with response as detailed below.

| Parameter   | Type         | Contents                                      |
| ----------- | ------------ | --------------------------------------------- |
| `type`      | Const string | `ping`                                        |
| `timestamp` | String       | Current time since UNIX epoch in milliseconds |

Server Response:

| Parameter   | Type         | Contents                                           |
| ----------- | ------------ | -------------------------------------------------- |
| `type`      | Const string | `pong`                                             |
| `timestamp` | String       | The exact same String provided to it by the client |


## Alarms Services

**Set/Latch An Alarm**
* Boat sends this message to server.
* Server propagates message to shore clients.

| Parameter | Type           | Contents        |
| --------- | -------------- | --------------- |
| `type`    | Const string   | `alarm`         |
| `action`  | Const string   | `set`           |
| `payload` | `Alarm` object | Described below |

`Alarm` object:

| Parameter        | Type         | Contents                             |
| ---------------- | ------------ | ------------------------------------ |
| `id`             | Number       | Numeric ID of the alarm              |
| `type`           | Const string | `ERROR` OR `WARNING` OR `UNKNOWN`    |
| `message`        | String       | Alarm description                    |
| `raisedAt`       | Date         | Datetime when alarm was raised       |
| `acknowledgedAt` | Date         | Datetime when alarm was acknowledged |
| `resolvedAt`     | Date         | Datetime when alarm was resolved     |


Acknowledge An Alarm
* Boat sends this message to server.
* Server propagates message to shore clients.

| Parameter | Type         | Contents                                    |
| --------- | ------------ | ------------------------------------------- |
| `type`    | Const string | `alarm`                                     |
| `action`  | Const string | `acknowledge`                               |
| `id`      | Number       | The numeric ID of the alarm to acknowledge. |


Resolve/Unlatch An Alarm
* Boat sends this message to server.
* Server propagates message to shore clients.

| Parameter | Type         | Contents                                |
| --------- | ------------ | --------------------------------------- |
| `type`    | Const string | `alarm`                                 |
| `action`  | Const string | `resolve`                               |
| `id`      | Number       | The numeric ID of the alarm to resolve. |

> [!TIP]
> You may look at this API and find yourself asking, "If I can change the acknowledged and resolved state with the `set` action, why do I need to use the separate actions?" Good question! You *could* and it might all be just fine, but since it is possible sometimes for multiple alarms to end up on the shore side and/or desync with the boat, right now I recommend using the actions since they will do all the computation for you. The reason it is even possible to set all those times with the `set` action is because when a shore client connects, we need to set those times for alarms that happened before they joined.
> 
> Keep in mind that this API is subject to change (and this part of it almost certainly will).

## Data Services

**Set Data Variables**
* Boat sends this message to server.
* Server propagates message to shore clients.

| Parameter | Type         | Contents               |
| --------- | ------------ | ---------------------- |
| `type`    | Const string | `data`                 |
| `payload` | Unknown[]    | The data to be updated |

Upon receiving a `data` message, the shore client keeps a record of every data variable and when it received it. It also flattens the `payload` object so that all values live at the top level. For example, the following message:
 
 ```json
{
	"payload": {
			"server" : {
					"memory": {
						"total": 1024,
						"active": 512,
						...
					}
			}
	}
}
 ```
is turned into:
```json
{
	"payload": {
			"server.memory.total" : 1024,
			"server.memory.active": 512,
			...
	}
}
```
 
This configuration makes it easier to access variables that are nested in complex structures, but it requires some care when designing the structures.

Additionally, the neither the shore client or server enforce any strict rules as to what the contents of the `payload` object are, and therefore it may be any valid JSON. As long as the widgets on the shore client are programmed to read the values at the keys that the boat sends, the underlying infrastructure is none the wiser.

You also do not need to send all data values at the same time. Data values are only updated when they are received. The shore client will use its internal store of last updated values to determine when it is appropriate to call a data value stale.