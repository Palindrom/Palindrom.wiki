# Starcounter Puppets and Puppeteers

If you have used MVC or MVVM frameworks in database application, it can be worth noting that Starcounter does things a little differently.

## Physical tiers

Most Starcounter applications have just two physical tiers. The client and the server.  The client is typically a browser, a PC or a smartphone or tablet.

## Logical tiers

There are typically three logical tiers in a Starcounter application. The domain model (business model), the view model and the view. All three tiers are quite different from what you might be used to.

### Tier 1 - The domain model

In most database system, the back end tier is normally a database management system (DBMS) and the next tier is a application layer that reads and writes data to the DBMS. In Starcounter, these two tiers are merged. In Starcounter, the database image master uses RAM instead of disk. As the computer resources needed to move data to and from the database image are greater than actually executing the business logic, and because all data is already in RAM, the Starcounter application layer and the database layer is one and the same. In this way, programming becomes simplified and performance gets better.

### Tier 2 - The view model

Unlike most database systems, the view-model is mirrored between the client and the server. The server is the owner of the view-model and has the single source of truth. This means that the application logic on the server can simply change the view-model locally and the view is updated accordingly. While it might sound expensive to keep a copy of each clients view on the server, all data on the server, including all the database data is already in RAM so very little new RAM needs to be allocated to keep track of what is going on. After all, more data exists in the database than is currently on screen on the clients at any given moment for most business applications.

### Tier 3 - The view

Because view-models are shared between the client and server, view rendering is performed on the client. In this way, you get better performance and as the number of users grow, so does the number of CPUs that renders the user interfaces. Also, it makes it easier to provide offline functionality as view-models can easily be created as client-only view models if need be.

## What are Starcounter view models?

Starcounter view models are JSON-Trees defined by the server. JSON-Trees is implemented to handle server side or client side object trees. Although JSON is merely a text based notation format for object trees, the JSON-Tree implementation is a dynamic runtime tree that allows you to add, remove and change objects. It supports the six data types of JSON (object, array, boolean, number, string and null). It typically have to uses. The first is to create and receive JSON messages as you would typically do in a REST style service or client. The other is to represent live view models that can be bound to a user interface (client) or a controller (server). The second use case is the main motivation to why JSON-Tree was built as JSON-Tree plays well with dynamic models and allows you to use the JSON-Patch standard (RFCXXXX) to send updates between nodes to keep the trees in sync. I.e. the view-model can be shared by a client view (using AngularJs, Polymer, etc.) and a server controller (Starcounter).

### Schema-less or schema-full

JSON-Trees allow dynamic (expando-like) creation of JSON trees, just as you normally would do it in Javascript. In addition, JSON-Trees allow you to specify schemas. This can be done in two ways. One way to create a schema is to use the JSON-Tree API. Another more innovative way is to provide an example JSON file with a sample instance of a tree. This method is referred to as JSON-by-example and provides you with an intuitive way to view you schema and share it between nodes (clients and servers).

### Data binding

In addition to allowing the developer to create object trees and assign properties one-by-one, JSON-Tree also support binding data using a special ```Data``` property. In this way, you can assign database results to populate a JSON-Tree. The data binding is bi-directional  (two-way) such that changes to the data object is reflected in the JSON-Tree and the changes to the JSON-Tree is propagated to the data object.



View-models can be the concern of the client (browser) or they can be controlled by a server. You can use regular Ajax calls to use a traditional service oriented architecture where the client sends a request to the server and the server responds according and you use Javascript to glue together the client with the server.

Another approach is to make use of the server-side JSON capabilities of Starcounter. You can create a JSON object on the server that you send to the client **and** keep on the server. This means that the server can have direct access to the view-model from its controller logic. This is a more performant and secure way to deal with application logic as the client is left only to deal with appearance logic. A complete sample application to illustrate this can be found [here](http://github.org/warpech/pmail).

### Starcounter [slang](http://en.wikipedia.org/wiki/Slang): Puppets and Puppeteers

The JSON objects created on the server to act as view-models are often referred to as "Puppets" in Starcounter. They are simply JSON objects that are stored as session data on the server. This is done by assigning them to ```Session.Data``` as [[previously discussed|Sessions and server side JSON]] in the getting started section. 

**PersonView.json**

```js
{
   Html:"",
   FirstName:"",
   LastName:"",
   Message:""
}
```

**PersonView.json.cs**

```c#
using Starcounter;

public class PersonView : Json<object> {
   static void Main() {
      Handle.GET("/persons/new-person", () => 
         var form = new PersonView();
         Session.Data = form;
         return form;
      }
   }

   public override string AsMimeType(MimeType type) {
      if (type == MimeType.Text_Html) {
         return X.GET<string>(this.Html);
      }
      return base.AsMimeType(type);
   } 
}
```

The server 'owns' the puppet and dictates its content. The client merely suggests changes by sending user input (using PATCHes). The server becomes the "Puppeteer" of the JSON object acting as the view-model inside the browser.

### Input events
Whenever the server changes the view-model, a patch is sent to the client. Whenever the client interact with the view model, a suggested patch is sent to the server. The server does not treat the patch as the truth, but rather as user input. The server decides what will really happen as the server has the controller and the business logic (the C and M in MVC).

The client interacts with the server by [[sending PATCH messages|Updating JSON using patches]] on the chared view model. The patch contains a JSON Pointer [(RFC6901)](http://tools.ietf.org/html/rfc6901) and a value. You may then catch the input patch using a ```Handle( Input )``` method in your Typed JSON class.

```c#
partial class PersonView : Json<Person> {
   void Handle( Input.FirstName input ) {
      if (input.Value == "Albert") {
          Message = "You are not allowed to enter Albert. There can be only one.";
          input.Cancel();
      }
   }
}
```


### Hack proof

This all means that the logic is automatically safe as the client no longer has any control over you application. If a malicious user manipulates the client code, you run no risk of him overriding the boundaries of your application. The application is defined on the server and the client merely controls the widgets used and the visual appearance of you application. This pattern create safe applications where client code manipulation is not a security concern.


## Implementation details

Any changes are sent to the client using the JSON-Patch standard [RFC6902](http://tools.ietf.org/html/rfc6902). In addition, the PuppetJs protocol is used to provide additional features such as built in support for partials and multiple pages in SPA applications. The protocol is defined [here](https://github.com/Starcounter-Jack/PuppetJs/wiki/Server-communication).



# Communication details

PuppeteerJs communication is based on REST principles, HTTP and JSON-patch ([RFC 6902](http://tools.ietf.org/html/rfc6902)) to provide delta updates to morph a page into another page and to allow view model interaction between browser and server.

## An example application
Let's assume that we have an email program such as Googles GMail. This application brings the both the benefits of SPA applications (speed and state) and regular hypertext application (back, forth buttons, bookmarks, etc.).

On the left side of the application page we have a list of emails. On the right side, we have the currently focused email. The URL in the browser points to a specific email. When we move the focused item in the list, the URL changes and the subpage of the email is updated. This means that each email acts as a linkable web page that can fully make use of bookmarks and the back and forward browser buttons. At the same time, the web page is not reloaded when the user moves between emails. Everything is fast and the state of the email list is retained as that part of the DOM is not updated.

## A step-by-step walkthrough of what happens under the hood

1. [[The user enters the URL in the browser (making a fresh request)|server-communication#making-a-fresh-request]]
2. [[The user navigates to a specific email (morphing a page into another page)|server-communication#morphing-a-page-into-another-page]]
3. [[The user navigates to a specific email using a fresh request (regular navigation)|server-communication#regular-navigation]]
4. [[The user enters a new recipient for the focused email (input from the user)|server-communication#input-from-the-user]]
 
### Making a fresh request

When navigating to a page the normal way (using the address bar, following a regular hyperlink or navigating to a bookmark) the browser will always make a fresh HTTP GET request and create a new DOM and initialise a new Javascript instance (i.e. a new context where all user variables are gone). 

First the browser does its regular GET for the requested web page
```http
GET /emails HTTP/1.1
Accept: text/html
```

The web server responds with the web page (in the normal way)
```http
HTTP/1.1 200 OK
Content-Type: text/html
Location: /emails

<!doctype html>
<head>
   <script src="platform.js"></script>
   <script src="puppet.js"></script>
</head>
<ul>
</ul>
```

While the page is being loaded, PuppetJs will ask the server for the JSON data pertaining to the web page (a.k.a. the page data or view model). By default, PuppetJs will use the same URL as for the web page itself, but instead of asking for HTML (i.e. ```Accept``` header set to ```text/html```) it will ask for JSON (```Accept``` header set to ```application/json```). This request is made automatically.

```http
GET /emails HTTP/1.1
Accept: application/json

```

The server (such as PuppeteerJs or Starcounter) will then return the JSON data pertaining to the URI.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Location: /emails

{"Emails":[{"Recipient":"joe@example.com","Title":"Hi there"},{"Recipient":"joe@example.com","Title":"Hi again"}]}
```

PuppetJs will assign the object parsed from the JSON data to the ```document.model``` property in the browser.

#### PuppetJs and state-full sessions

PuppetJs does not know about sessions and does not have to know about sessions. Http is a state-less protocol. However, some server create implicit sessions when receiving a browser GET request. By respecting the ```Location``` header in the response, this is not a problem for PuppetJs. If the view model is unique to the browser tab session, the ```Location``` should address a unique view model. This leaves PuppetJs agnostic to any use of sessions and allows PuppetJs to operate within the boundaries of REST principles. I.e. PuppetJs does not know or care about sessions. PuppetJs simply needs to know where the resource is located. It does not know that the resource (the view model) is bound to a particular session. As you will see, the same logic will apply as far as PuppetJs is concerned. In case the resource is unique to a session, the above response might instead look something like this:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Location: /temps/aW3dAD472hAF12Q

{"Emails":[{"Recipient":"joe@example.com","Title":"Hi there"},{"Recipient":"joe@example.com","Title":"Hi again"}]}
```

Note that the format of the URI or URL of the ```Location``` is not relevant for PuppetJs. The server might choose any kind of resource locator it chooses.

### Morphing a page into another page

Let's assume that the user wants to navigate to a certain email. The URL for that email is /emails/123 and it is perfectly fine to visit that email in the normal way. However, this would mean that the browser will create a new DOM, reset all animations and create a new Javascript instance (i.e. context). For applications this behaviour is often unwanted as it is potentially slow and as application often have state that needs to be preserved (cursor positions, widgets etc.). In a SPA application, we can instead dynamically morph the changes into the current page.

In PuppetJs, this is done by asking for a JSON-Patch array. The array contains only the changes we need to apply to morph the current page to the new page. When this is done, PuppetJs will simply use the HTML5 history API to update the URL in the browser address bar to reflect the new page. In this way we have two options to visit the new page. One is the normal (slow) way and the other is the "patch" way. In our email example, the traffic would look like this:

```http
GET /emails/123 HTTP/1.1
Referer: /emails
Accept: application/json-patch+json
```

The use of the referer header might at first be puzzling. It is needed as the patch is the delta between the current page and the page you are navigating to. I.e. it is not enough to know the page you are going to, it is also important to know where you are navigating from.

And as PuppetJs does respect the ```Location``` header, the server wanting tab unique sessions can simply do so by placing the data (view model) on a unique location. As the referer is the location of representation retrieved in the previous GET, the referer will look as follows:

```http
GET /emails/123 HTTP/1.1
Referer: /temps/aW3dAD472hAF12Q
Accept: application/json-patch+json
```

The server (such as PuppeteerJs or Starcounter) will then prepare a patch that can be used to update the view model and insert any partial HTML into the DOM.

```http
HTTP/1.1 200 OK
Content-Type: application/json-patch+json
Location: /emails/123
[
 {"op":"replace","path":"/Focused","value":{
      "Title":"Hi there",
      "Content":"How are you doing?",
      "$View":"<input value="{{Recipient}}"/><h2>{{Title}}</h2><p>{{Content}}</p>"}}
]
```

The same response for when the resource is unique to a server session:

```http
HTTP/1.1 200 OK
Content-Type: application/json-patch+json
Location: /temps/aW3dAD472hAF12Q
[
 {"op":"replace","path":"/Focused","value":{
      "Title":"Hi there",
      "Content":"How are you doing?",
      "$View":"<input value="{{Recipient}}"/><h2>{{Title}}</h2><p>{{Content}}</p>"}}
]
```

### Regular navigation

When the user enters a address in the browser address bar or when a page is linked from the web the browser always creates a new instance (a new context) for Javascript and the DOM document. This means that all state is lost. In this case, the entire page is retrieved. However, if the session cookie is kept, the same session is used. TODO!

### Input from the user

Using modern two-way binding frameworks such as Googles MDV (Polymer) or AngularJs, interacting with the application user interface means that the view-model is updated. Updates to the view-model are propagated to the server using patches.

```http
PATCH /temps/aW3dAD472hAF12Q HTTP/1.1
Content-Type: application/json-patch+json
[
 {"op":"replace","path":"/Focused/Recipient","value":"harry"}
]

TODO!

Starcounter 

View-models can be the concern of the client (browser) or they can be controlled by a server. You can use regular Ajax calls to use a traditional service oriented architecture where the client sends a request to the server and the server responds according and you use Javascript to glue together the client with the server.

Another approach is to make use of the server-side JSON capabilities of Starcounter. You can create a JSON object on the server that you send to the client **and** keep on the server. This means that the server can have direct access to the view-model from its controller logic. This is a more performant and secure way to deal with application logic as the client is left only to deal with appearance logic. A complete sample application to illustrate this can be found [here](http://github.org/warpech/pmail).

### Starcounter [slang](http://en.wikipedia.org/wiki/Slang): Puppets and Puppeteers

The JSON objects created on the server to act as view-models are often referred to as "Puppets" in Starcounter. They are simply JSON objects that are stored as session data on the server. This is done by assigning them to ```Session.Data``` as [[previously discussed|Sessions and server side JSON]] in the getting started section. 

**PersonView.json**

```js
{
   Html:"",
   FirstName:"",
   LastName:"",
   Message:""
}
```

**PersonView.json.cs**

```c#
using Starcounter;

public class PersonView : Json<object> {
   static void Main() {
      Handle.GET("/persons/new-person", () => 
         var form = new PersonView();
         Session.Data = form;
         return form;
      }
   }

   public override string AsMimeType(MimeType type) {
      if (type == MimeType.Text_Html) {
         return X.GET<string>(this.Html);
      }
      return base.AsMimeType(type);
   } 
}
```

The server 'owns' the puppet and dictates its content. The client merely suggests changes by sending user input (using PATCHes). The server becomes the "Puppeteer" of the JSON object acting as the view-model inside the browser.

### Input events
Whenever the server changes the view-model, a patch is sent to the client. Whenever the client interact with the view model, a suggested patch is sent to the server. The server does not treat the patch as the truth, but rather as user input. The server decides what will really happen as the server has the controller and the business logic (the C and M in MVC).

The client interacts with the server by [[sending PATCH messages|Updating JSON using patches]] on the chared view model. The patch contains a JSON Pointer [(RFC6901)](http://tools.ietf.org/html/rfc6901) and a value. You may then catch the input patch using a ```Handle( Input )``` method in your Typed JSON class.

```c#
partial class PersonView : Json<Person> {
   void Handle( Input.FirstName input ) {
      if (input.Value == "Albert") {
          Message = "You are not allowed to enter Albert. There can be only one.";
          input.Cancel();
      }
   }
}
```


### Hack proof

This all means that the logic is automatically safe as the client no longer has any control over you application. If a malicious user manipulates the client code, you run no risk of him overriding the boundaries of your application. The application is defined on the server and the client merely controls the widgets used and the visual appearance of you application. This pattern create safe applications where client code manipulation is not a security concern.


## Implementation details

Any changes are sent to the client using the JSON-Patch standard [RFC6902](http://tools.ietf.org/html/rfc6902). In addition, the PuppetJs protocol is used to provide additional features such as built in support for partials and multiple pages in SPA applications. The protocol is defined [here](https://github.com/Starcounter-Jack/PuppetJs/wiki/Server-communication).