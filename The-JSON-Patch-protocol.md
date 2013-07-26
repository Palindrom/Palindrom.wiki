PuppeteerJs uses the JSON-patch standard to provide small delta updates instead of complete new documents. 

### An example application
Let's assume that we have an email program such as Googles GMail. This application brings the both the benefits of SPA applications (speed and state) and regular hypertext application (back, forth buttons, bookmarks, etc.).

On the left side of the application page we have a list of emails. On the right side, we have the currently focused email. The URL in the browser points to a specific email. When we move the focused item in the list, the URL changes and the subpage of the email is updated. This means that each email acts as a linkable web page that can fully make use of bookmarks and the back and forward browser buttons. At the same time, the web page is not reloaded when the user moves between emails. Everything is fast and the state of the email list is retained as that part of the DOM is not updated.

### A step-by-step walkthrough of what happens under the hood

1. The user enters the URL in the browser
2. The user navigates to a specific email within the session
3. The user navigates to a specific email without a session
[[The-JSON-Patch-protocol#a-step-by-step-walkthrough-of-what-happens-under-the-hood test|The user navigates to a specific email without a session]]