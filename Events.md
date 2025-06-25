### Server-Side Events

These are events that can be triggered on the server.

  * `ts-prospecting:server:activateProspecting`: Activates prospecting for a player if they are not already prospecting.
  * `ts-prospecting:server:userStoppedProspecting`: Triggered when a user stops prospecting.
  * `ts-prospecting:server:userStartedProspecting`: Triggered when a user starts prospecting.
  * `ts-prospecting:server:userCollectedNode(index, x, y, z)`: Triggered when a player successfully digs up a target. Handles item giving and notifications.
  * `ts-prospecting:server:userRequestsLocations`: Sends current prospecting target locations to the requesting client.
  * `ts-prospecting:server:onCollected(player, resource, data, x, y, z)`: Custom event fired when a target is collected.
  * `ts-prospecting:server:onStart(player)`: Custom event fired when a player starts prospecting.
  * `ts-prospecting:server:onStop(player, time)`: Custom event fired when a player stops prospecting, providing the duration.

### Client-Side Events

These are events that can be triggered on the client.

  * `ts-prospecting:client:setTargetPool(pool)`: Receives the updated list of prospecting targets from the server.
  * `ts-prospecting:client:forceStart`: Forces the client-side prospecting to start.
  * `ts-prospecting:client:forceStop`: Forces the client-side prospecting to stop.
  * `ts-prospecting:client:checkPlayerInZone`: Checks if the player is in a prospecting zone and activates/deactivates prospecting accordingly.