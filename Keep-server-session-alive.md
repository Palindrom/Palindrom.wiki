Server side session expires after some time if there is no communication between Server and Client. To keep session alive PuppetJs can send empty patches with a certain interval. 

To enable this feature you have to set `PuppetJs.pingInterval` to a positive number. The value is provided in seconds.

Examples:

```js
var puppet = new PuppetJs({
    pingInterval: 10 // Send an empty patch to server every 10 seconds
});
```

```js
var puppet = new PuppetJs({
    pingInterval: 60 // Send an empty patch to server every minute
});
```

```js
var puppet = new PuppetJs({
    pingInterval: 0 // Do not send empty patches. This is by default
});
```

Example of empty patch sent by PuppetJs

```json
[{"op":"replace","path":"/_ver#c$","value":1},{"op":"test","path":"/_ver#s","value":1}]
```

Server response:

```json
[{"op":"replace","path":"/_ver#s","value":2},{"op":"test","path":"/_ver#c$","value":1}]
```