# WebSocket connection closed

Are you frequently seeing "websocket connection closed" followed by "reconnecting with delay"? 

What might be happening is that you have a stable connection but sometimes latency chokes. Either on your end, the exchange end, or somewhere in between. What you’re seeing here is a heartbeat mechanism - every 10 seconds (pingInterval) the connector sends a ws ping and gives binance 7.5 seconds to respond (pongTimeout). 

If that pong timeout is exceeded without a response, the ws is assumed dead (no more messages are arriving), it is killed and a new one is spawned at a 500ms delay (reconnectTimeout). 

All of these timers can be tweaked:
https://github.com/tiagosiebler/binance/blob/master/src/websocket-client.ts#L48-L50

If you’re confident in your environment’s connection you could increase the pongTimeout in the constructor, giving the exchange more time to reply to your heartbeat pings. You can also reduce how often the ping heartbeat is sent (pingTimeout). Just keep in mind if your connection drops for any reason, the longer you wait the longer you’re missing out on events in the meantime, so need to handle it appropriately when it finally reconnects. 

One way is to subscribe to the reconecting and reconnected events of the ws client
https://github.com/tiagosiebler/binance/blob/master/src/websocket-client.ts#L89

# Timestamp is 1000ms ahead of server time
The connector has a "time sync" mechanism that attempts to estimate drift (latency in requests) and tries to offset the timestamp for signed requested. In some environments, one unusually slow request can offset this too far. 

You can try to set `disableTimeSync: false` in the REST Client constructor if you want to try running with this mechanism disabled:
https://github.com/tiagosiebler/binance/blob/4a41148efd97dfe5541509885a56d31b97469b05/src/util/requestUtils.ts#L22