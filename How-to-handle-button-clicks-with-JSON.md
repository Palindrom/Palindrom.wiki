### How to trigger action on server with PuppetJS communication?

You simply need to choose a way to represent a state of such action in your case, for example:

If action may take a bit longer, and it is not suggested to trigger it continuously.
```html
<button 
  onclick="this.templateInstance.model.Saved$ = true" 
  disabled?="{{Saved}}">
    Save
</button>
```
then once action is available again server may change `Save$` back to `false`

If it is desired to continuously repeat operation
```html
<button onclick="this.templateInstance.model.Apples$++">Add</button>
```
 > Thanks to JSON Patch OT and [Puppet JS synchronization](https://github.com/PuppetJs/PuppetJs/wiki/Server-communication:-advanced-synchronization) you can be sure that before `Apples$:= 2` reaches your server, it will  receive `Apples$:=1` first, so it can distinguish that user is adding only one more.

#### Retrieving the model

To simplify `this.templateInstance.model` you can use [Polyjuice/model-operations](http://github.com/Polyjuice/model-operations), adn write `<button onclick="getModel(this).Apples$++">Add</button>`.

> Once Polymer's Template Binding gets stable after migration to 0.8.0, we plan to create Custom Element that will simplify such binding expressions even more.