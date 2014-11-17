## Why do we need advanced synchronization

Because of the asynchronous nature of bidirectional web communication (caused by network latency, server side push, etc), it can be assumed that client and the server are for most of the time out of sync.

> In fact it is not necessarily client and server, all following applies as well to server-server, client-client, or any peer-to-peer collaborating on JSON document.

To improve mutual view-model consistency, we introduce optional features:

1. [Sequence Versioning](#sequence-versioning)
2. [JSON Patch Operational Transformation](#json-patch-operational-transformation)

## Sequence Versioning

PuppetJS uses JSON Patch (RFC 6902) to reduce traffic, simplify applications flow, and improve UX. We need to assure that patch operations are applied by both peers (client and server) in the same order when they were generated, without freezing the UI or disallowing server push.

Versioning solves two problems:

1. Enables sequence queueing to ensure that sequences of operations are applied in order of generating, not in the order of receiving.
2. Supports Operational Transformation, by reducing the number of transformations needed.

Since both parties uses separate copies of conceptually same JSON document, both need to track the local and the remote version number in the view-model:

```
{
  "_ServerVersion": 0,
  "_ClientVersion$": 0,
  /* ... */
}
```

Where:
 - `_ServerVersion` is the **local version** for the server and the **remote version** for the client
 - `_ClientVersion$` is the **local version** for the client and the **remote version** for the server

### Structure of a Versioned Sequence

To enable bi-directionally asynchronous communication, both numbers must be sent at the beginning of every sequence of operations.  

The first operation in the sequence is `test`, which value is the **sender's last acknowledged remote version**. The entire sequence can **only** be applied by the recipient if:

* the value is not larger that the current **recipient's local version**
* the value is not smaller than the previous **sender's last acknowledged remote version**. Based on this assumption, the recipient can delete the earlier versions from memory.

The second operation in the sequence is `replace`, which value is sender's local version, consecutive to the previously sent ("bumped").

A response is not always assumed for a request, so versioning applies **not only** for regular HTTP client-server communication, but also WebSockets, server push, server-to-server, etc.

  > In regular synchronous case (without OT) values other than current should also be rejected, as attempting to change an outdated document. With [JSON Patch Operational Transformation](#json-patch-operational-transformation) enabled, lower version numbers will not be immediately rejected, but applied after :sparkles: transformation.

### Applying a Versioned Sequence

Each peer updates **its** (acknowledged) **remote version** if, and only if other peer send valid `replace` operation (again, change is done according to common JSON Patch rules).

Each peer should not bump **its local version** as the immediate result of  applying the remote sequence, because that would trigger a need to communicate that change to the remote peer, resulting in an infinite loop. The local version should be bumped only whenever something which was not in the sequence of operations changes in the local document.

   > In some cases remote peer can respond with just (`"test"` plus) version bump (`"replace"`), to manifest it acknowledged and applied the change. However, it should be limited (most probably only server could send that) to avoid endless handshaking. (It's not needed in Starcounter)


## Sequence Queueing

Sequence queueing solves the problem of sequences of operations delivered in wrong order.

A sequence of operations can be applied only if it contains a `"replace"` operation to **remote version** number which is exactly greater by 1 than the last known **remote version** number.

If the remote version number is greater by more than 1 (a "version gap"), the sequence is queued until a version greater exactly by 1 arrives and all consecutive sequences are applied.

> :bulb: To ensure neutrality between the client and the server standpoint, the peers in examples on this page are called Alice and Bob. They can represent the client and the server or the other way around.


### Example

Initial JSON view-model:

```json
{
  "_AliceVersion": 0,
  "_BobVersion": 0,
  "Message$": ""
}
```

Alice sends request #A1:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "replace", "path": "/Message$", "value": "Hello "}
]
```

Alice sends request #A2:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "replace", "path": "/Message$", "value": "Hello World"}
]
```

In case Bob receives operation with `_AliceVersion: 2` before `_AliceVersion: 1`, it must be queued. Only after `_AliceVersion: 1` is applied over `_AliceVersion: 0`, can `_AliceVersion: 2` be applied over `_AliceVersion: 1`.


## JSON Patch Operational Transformation

JSON Patch Operational Transformation solves the problem of a remote peer providing changes to document, that was already changed locally.
(When the **sender's remote version** is lower than current **recipient's local version**).

In such case according to [Operational Transformation principles](http://en.wikipedia.org/wiki/Operational_transformation) and using JSON Patch Operation (link to more math.-oriented paper about JSON Patches algebra - in progress by @tomalec) PuppetJS tries to transform given remote operation over operations that were already applied locally.


### Example 1 - succeeding transformation

A common scenario for that case is a purchase order items list where the client requests to remove multiple product items from the list faster than it receives the confirmation of removal from the server.

Initial JSON view-model:

```json
{
  "_AliceVersion": 0,
  "_BobVersion": 0,
  "Items": [{
      "Description": "Ananas",
      "Remove$": false
    },{
      "Description": "Banana",
      "Remove$": false
    }]
}
```

Alice sends request #A1 to remove Ananas:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
]
```

Alice sends request #A2 to remove Banana:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "replace", "path": "/Items/1/Remove$", "value": true}
]
```

Assuming that Alice's requests arrive at the desired order, when Bob receives `_AliceVersion: 1` it removes Ananas from the array, and responds:

Bob sends response #B1:

```json
[
  {"op": "test", "path": "/_AliceVersion", "value": 1},
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "remove", "path": "/Items/0"}
]
```

In consequence, when #A2 with `_AliceVersion: 2` arrives, Banana is already at the array index 0 and at the requested path to array index 1 is not valid anymore.

With JSON Patch Operational Transformation, Bob composes (applies) one operation with another. `A2' = A2 * B1`:

```json
  {"op": "test", "path": "/_BobVersion", "value": 1},
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
```

> :warning: `A * B != B * A` - order of operations matters! Same as in applying JSON Patch to JSON document, as well in applying JSON Patch to JSON Patch. See JSON Patch algebra paper for more fancy details.


### Example 2 - cancelled transformation

Sometimes it may happen that transformation cannot be done.

A common scenario for that case is when the client requests a change to an object already removed or replaced on the server.

Initial JSON view-model:

```json
{
  "_AliceVersion": 0,
  "_BobVersion": 0,
  "Items": [{
      "Description": "Banana",
      "Amount$": 10,
      "Remove$": false
    }]
}
```

Alice sends request #A1 to remove Bananas:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
]
```
As Alice's UX was not so well designed, user was able to change amount field, after clicking to delete it from basket, but before Bob response reached Alice.

Alice sends request #A2 to add one more Banana:

```json
[
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "replace", "path": "/Items/1/Amount$", "value": 11}
]
```

Bob's response #B1, for removing Bananas:

```json
[
  {"op": "test", "path": "/_AliceVersion", "value": 1},
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "remove", "path": "/Items/0"}
]
```

Then #A2 arrives to Bob.
So Bob attempts to transform JSON Patch.

Based on the premise that Bob's own version is the current source of truth for him (because it's "fresher" from his standpoint), Bob performs **Inclusion Transformation - IT(A, B)**, which transforms operation A2 against another B2 in such a way that the impact of B2 is effectively included.

 > :bulb: Alternative function of Exclusion Transformation - ET(A, B) exists, in which the impact of B is effectively excluded. See the Wikipedia article on [Operational Transformation](http://en.wikipedia.org/wiki/Operational_transformation) for comparison.

In our example, when Bob composes one operation with another, A2 `{"op": "replace", "path": "/Items/1/Amount$", "value": 11}` is effectively cancelled by B2 `{"op": "remove", "path": "/Items/0"}`. `A2' = A2 * B1`:

```json
[
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "replace", "path": "/_AliceVersion", "value": 2}
]
```

This means that by default the cancelled operations are handled "silently".

To provide optional feedback on cancelled operations, the implementation of Inclusion Transformation has a feature of counting cancelled operations in a sequence. For each sequence of operations, a  callback is fired (for Pupeteer, the hook for this callback is `/pupeteer-cancelled-operation`) with the number of cancelled operations a parameter. An application can use this callback to provide feedback on cancelled operations (such as playing a :sound: sound or displaying a :warning: warning).

Sequences of operations are considered non-atomic, meaning that if one operation gets rejected, the other operations before and after it in the sequence can still be applied. It goes against RFC 6902 but is vital in case of a stream of independent UI events.
