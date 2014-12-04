## Why do we need advanced synchronization

Because of the asynchronous nature of bidirectional web communication (caused by network latency, server side push, etc), it can be assumed that client and the server are for most of the time out of sync.

> In fact it is not necessarily client and server, all following applies as well to server-server, client-client, or any peer-to-peer collaborating on JSON document.

To improve mutual view-model consistency, we introduce optional features:

1. [Sequence Versioning](#sequence-versioning)
2. [JSON Patch Operational Transformation](#json-patch-operational-transformation)

## Sequence Versioning

PuppetJS uses JSON Patch ([RFC 6902](https://tools.ietf.org/html/rfc6902)) to reduce traffic, simplify applications flow, and improve UX. We need to assure that patch operations are applied by both peers (client and server) in the same order when they were generated, without freezing the UI or disallowing server push.

Versioning solves two problems:

1. Enables sequence queuing to ensure that sequences of operations are applied in order of generating, not in the order of receiving.
2. Supports Operational Transformation, by reducing the number of transformations needed.

Since both parties uses separate copies of conceptually same JSON document, both need to track the local and the remote version number in the view-model:


> :bulb: To ensure neutrality between the client and the server standpoint, the peers in examples on this page are called Alice and Bob. They can represent the client and the server or the other way around.


```
{
  "_BobVersion": 0,
  "_AliceVersion": 0,
  /* ... */
}
```

Where:
 - `_AliceVersion` is the **local version** for Alice (the client) and the **remote version** for Bob
 - `_BobVersion` is the **local version** for Bob (the server) and the **remote version** for Alice

 :star2: Version names are customizable in PuppetJs, and may differ among server-side implementations, see [Usage](#usage) for details.

### Structure of a Versioned Sequence

To enable bi-directionally asynchronous communication, both numbers must be sent at the beginning of every sequence of operations.  

#### Theoretical (purist mode)

 * The first operation in the sequence is `test`, which value is the **sender's previous local version**, to make sure recipient will get requests in correct order.

 * The second operation in the sequence is `replace`, which value is **sender's local version**, consecutive to previous one ("bumped").

 * The third operation in the sequence is `test`, which value is the **sender's last acknowledged remote version**.


Example: 
```javascript
[
  {"op": "test", "path": "/_AliceVersion", "value": 0},
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  //...
  {"op": "replace", "path": "/some/where", "value": "something"}
]
```

#### Practical

:warning: For performance benefits (computing and tragic) we will skip the first operation. Since both peers agreed on versioning tested version is implied by second "replace" operation.

 * The first operation in the sequence is `replace`, which value is **sender's local version**, consecutive to previously sent ("bumped").

 * The second operation in the sequence is `test`, which value is the **sender's last acknowledged remote version**.

Example: 
```javascript
[
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  //...
  {"op": "replace", "path": "/some/where", "value": "something"}
]
```


### Applying a Versioned Sequence

 1. As of JSON Patch spec, the entire sequence can **only** be applied if `test` value matches **recipient local version**

  * if it is higher, it should result in error as incorrect input or hacking attempt,
  * if it is lower, it may be a result of sender acting on outdated document.

   > In regular synchronous case lower values should also be rejected. However, as we would like to keep asynchronicity, and do not buffer changes before sending to another peer (for performance and UX reasons), we need to transform JSON-Patch before application.

   :sparkles: With OT enabled lower values will not be immediately rejected, but applied only after transformation.

 2. Each peer updates **its acknowledged remote version** if, and only if other peer send valid `replace` operation (again, change is done according to common JSON Patch rules).

 :warning: Each peer should not bump **its local version** as the immediate result of  applying the remote sequence, because that would trigger a need to communicate that change to the remote peer, resulting in an infinite loop. The local version should be bumped only whenever something which was not in the sequence of operations changes in the local document.

### Responding to a Versioned Sequence and bumping versions

A response is not always assumed for a request, because versioning applies **not only** for regular HTTP client-server communication, but also WebSockets, server push, server-to-server, etc.

A peer should bump its version only for their own changes. When applying a sequence of operations from Alice, Bob should not bump its own version number unless it triggered consequent changes. 

### Example

Initial JSON view-model:

```json
{
  "_AliceVersion": 0,
  "_BobVersion": 0,
  "LastSaveDate": "2014-11-20 13:57:00Z",
  "FirstName$": "",
  "LastName$": "",
  "Save$": false
}
```

Alice sends request #A1:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/FirstName$", "value": "Alice"}
]
```

Bob acknowledges the change, but it has no consequence. The response #B1 only contains the acknowledged Alice version:

```json
[
  {"op": "test", "path": "/_AliceVersion", "value": 1}
]
```

> :bulb: Please note, that such response is optional, for example in browser-server communication, usually we do not expect browser to respond to server-push.
> However, if a peer may respond with acknowledged changed (`replace`d) version, it will reduce the possibility and size of desynchronization, and amount of transformations needed (if applicable).

Alice sends request #A2:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/LastName$", "value": "Munro"}
]
```

Again, Bob acknowledges the change, but it has no consequence. The response #B2 only contains the acknowledged Alice version:

```json
[
  {"op": "test", "path": "/_AliceVersion", "value": 2}
]
```

Alice sends request #A3 to save the changes:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 3},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Save$", "value": true}
]
```

Bob not only acknowledges the change, but also saves the data and updates `_LastSaveDate`, which causes the need to bump `_BobVersion` number. The response #B3 is:

```json
[
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "test", "path": "/_AliceVersion", "value": 3},
  {"op": "replace", "path": "/_LastSaveDate", "value": "2014-11-20 14:02:00Z"}
]
```

  > In some cases remote peer can respond with just (`"test"` plus) version bump (`"replace"`), to manifest it acknowledged and applied the change. However, it should be limited (most probably only server could send that) to avoid endless handshaking. (It's not needed in Starcounter)


## Sequence Queueing

Sequence queuing solves the problem of sequences of operations delivered in wrong order.

Since conceptual structure of Versioned JSON Patch looks as mentioned above (Theoretical (purist mode)), entire Patch sequence can be applied only if **sender's previous local version** number is equal to current **recipient's remote version** number. In another words in optimized, practical case: 

A sequence of operations can be applied only if it contains a `"replace"` operation to **sender's local version** number which is exactly greater by 1 than the last known **recipient's remote version** number.

> :bulb: :grey_exclamation: We support both structures, however by default we expect optimized ones, to enable theoretical one check [Usage](#json-patch-purity).

If sent version number is greater by more than 1 (a "version gap"), the sequence is queued until a version greater exactly by 1 arrives and all consecutive sequences are applied.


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
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Message$", "value": "Hello "}
]
```

Alice sends request #A2:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 0},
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
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
]
```

Alice sends request #A2 to remove Banana:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Items/1/Remove$", "value": true}
]
```

Assuming that Alice's requests arrive at the desired order, when Bob receives `_AliceVersion: 1` it removes Ananas from the array, and responds:

Bob sends response #B1:

```json
[
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "test", "path": "/_AliceVersion", "value": 1},
  {"op": "remove", "path": "/Items/0"}
]
```

In consequence, when #A2 with `_AliceVersion: 2` arrives, Banana is already at the array index `0` and at the requested path to array index `1` is not valid anymore.

With JSON Patch Operational Transformation, Bob's Puppet composes (applies/transforms) one operation with another. `A2' = A2 * B1`:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 1},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
]
```

> :warning: `A * B != B * A` - order of operations matters! Same as in applying JSON Patch to JSON document, as well in applying JSON Patch to JSON Patch. See JSON Patch algebra paper for more fancy details.


### Example 2 - cancelled operation object

Sometimes it may happen that transformation cannot be done, so gently, and some operation objects would be removed from sequence of operations (JSON Patch).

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
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Items/0/Remove$", "value": true}
]
```
As Alice's UX was not so well designed, user was able to change amount field, after clicking to delete it from basket, but before Bob response reached Alice.

Alice sends request #A2 to add one more Banana:

```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "/Items/1/Amount$", "value": 11}
]
```

Bob's response #B1, for removing Bananas:

```json
[
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "test", "path": "/_AliceVersion", "value": 1},
  {"op": "remove", "path": "/Items/0"}
]
```

Then #A2 arrives to Bob.
So Bob attempts to transform JSON Patch.

Bob performs **Inclusion Transformation - IT(A, B)**, which transforms operation A2 against another B2 in such a way that the impact of B2 is effectively included. We apply IT for (when transforming against) `remove` operations, as due to JSON Patch structure, we cannot invert such operation object, and we cannot restore nodes deleted from JSON document.

 > :bulb: Alternative function of Exclusion Transformation - ET(A, B) exists, in which the impact of B is effectively excluded. See the Wikipedia article on [Operational Transformation](http://en.wikipedia.org/wiki/Operational_transformation) for comparison.

In our example, when Bob composes one operation with another, A2 `{"op": "replace", "path": "/Items/1/Amount$", "value": 11}` is effectively cancelled by B2 `{"op": "remove", "path": "/Items/0"}`. `A2' = A2 * B1`:

> :warning: `replace` transformation is not IT, see [Example 3 - Not all operations are IT](#example-3---not-all-operations-are-it)


```json
[
  {"op": "replace", "path": "/_BobVersion", "value": 1},
  {"op": "replace", "path": "/_AliceVersion", "value": 2}
]
```

This means that by default the cancelled operations are handled "silently".

To provide optional feedback on cancelled operations, the implementation of Inclusion Transformation has a feature of counting cancelled operations in a sequence. For each sequence of operations, a  callback is fired (for Pupeteer, the hook for this callback is `/pupeteer-cancelled-operation`) with the number of cancelled operations a parameter. An application can use this callback to provide feedback on cancelled operations (such as playing a :sound: sound or displaying a :warning: warning).

Sequences of operations are considered non-atomic, meaning that if one operation gets rejected, the other operations before and after it in the sequence can still be applied. It goes against RFC 6902 but is vital in case of a stream of independent UI events.


### Example 3 - Not all operations are IT

Consider scenario with a input that updates view-model on key-stroke, and other peer doing changing the same field in response.


Initial JSON view-model:

```json
{
  "_AliceVersion": 0,
  "_BobVersion": 0,
  "Message$": ""
}
```


Alice starts typing, \#A1:
```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 1},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "Message$", "value": "f"}
]
```
then before any Bob's response, she continues, \#A2:
```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 0},
  {"op": "replace", "path": "Message$", "value": "fo"}
]
```
In not well designed app, server-side may validate and change `"Message"` in response, \#B1:
```json
[
  {"op": "replace", "path": "/BobVersion", "value": 1},
  {"op": "test", "path": "/__AliceVersion", "value": 1},
  {"op": "replace", "path": "Message$", "value": "b"}
]
```

Then \#A2 reaches Bob, and needs to be transformed `A2' = A2 * B1`:
```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2},
  {"op": "test", "path": "/_BobVersion", "value": 1},
  {"op": "replace", "path": "Message$", "value": "fo"}
]
```
So Bob, can respond with \#B2:
```json
[
  {"op": "replace", "path": "/BobVersion", "value": 2},
  {"op": "test", "path": "/__AliceVersion", "value": 2},
  {"op": "replace", "path": "Message$", "value": "ba"}
]
```

In such case we achieved [Eventual Consistency](http://en.wikipedia.org/wiki/Eventual_consistency) async JSON manipulation, even with not well designed app.

Please note, that I we would use IT for this case, transformed \#A2 would look like:
```json
[
  {"op": "replace", "path": "/_AliceVersion", "value": 2}
  {"op": "test", "path": "/_BobVersion", "value": 1},
]
```
Then Bob would have nothing to respond, the only thing he could do is bump his version. What is worse Alice and Bob will end up in different states.

Alice:
```json
{
  "_AliceVersion": 2,
  "_BobVersion": 2,
  "Message$": "fo"
}
```
Bob:
```json
{
  "_AliceVersion": 2,
  "_BobVersion": 2,
  "Message$": "b"
}
```


## Usage

#### Sequence Versioning
To enable versioning in PuppetJS you need to provide version names in constructor:
```javascript
var puppet = new Puppet(remoteUrl, callback, obj, 
                        ["browserVersion","serverVersion"]);
```
or via [`<puppet-js>`](https://github.com/PuppetJs/puppet-js) Custom Element
```html
<puppet-js versions="browserVersion serverVersion"/>
```
First one is local, second one is remote for given Puppet instance.

#### Operational Transformations
To enable OT you need versions as above, plus another optional parameter:
```javascript
var puppet = new Puppet(remoteUrl, callback, obj, 
                        ["browserVersion","serverVersion"], true);
```
```html
<puppet-js versions="browserVersion serverVersion" useOT/>
```

#### JSON-Patch purity
To support versioned sequences with additional `test` operation that stands for consecutive **senders local versions**, for example:
```javascript
[
  {"op": "test", "path": "/_AliceVersion", "value": 3},
  {"op": "replace", "path": "/_BobVersion", "value": 4},
  {"op": "test", "path": "/_BobVersion", "value": 2},
  // ...
]
```
You need to setup flag for `Puppet` instance
```javascript
var puppet = new Puppet(/*...*/);
puppet.puristMode = true;
```
or set attribute
```html
<puppet-js versions="browserVersion serverVersion" puristMode/>
```

## Known implementations

To make it work you need another peer to use same protocol, here is the list of known implementations of Sequence Versioning and JSON Patch Operational Transformations:

 - [PuppetJS](https://github.com/PuppetJs/PuppetJs) (JavaScript) - :muscle: Naturally!
 - [Starcounter](http://www.starcounter.com) (C#, ...)

    default version names: `"_ver#s"` for Starcounter's local, `"_ver#c$"` for remote.


