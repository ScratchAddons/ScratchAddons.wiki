# addon.self
**Available in persistent scripts.**  
**Available in userscripts.**

Allows addons to get information about themselves or the browser.

## Getters
### addon.self.id (string)
The ID of the addon, in other words, the name of the folder.
### addons.self.dir (string)
The directory where the addon resides.
### addons.self.browser (string)
Returns either `chrome` or `firefox`, depending on the browser Scratch Addons is running at.


# addon.auth
**Available in persistent scripts.**  
**Available in userscripts.**

Allows addons to get information about the current Scratch account session.

## Getters
### addon.auth.isLoggedIn (boolean)
Returns whether the user is logged in or not. If `false`, all below return `null`.
### addon.auth.username (string)
Returns the username of the currently logged in user.
### addon.auth.userId (string)
Returns the user ID of the currently logged in user.
### addon.auth.xToken (string)
Returns the value of the `X-Token` header used in the Scratch REST API.
### addon.auth.sessionId (string)
Returns the value of the `scratchsessionsid` cookie.
### addon.auth.csrfToken (string)
Returns the value of the `scratchcsrftoken` cookie.

## Events
### change
Fires when any of the getters change.  
#### Example:
```js
addon.auth.addEventListener("change", function() {
  console.log(addon.auth.isLoggedIn);
});
```


# addon.account
**Available in persistent scripts.**  
**Available in userscripts.**

Allows addons to execute actions in the currently logged in Scratch user.

## Functions
### getMsgCount()
Returns a promise that resolves to an integer, or `null`.


# addon.fetch
**Available in persistent scripts.**  
**Available in userscripts.**

`addon.fetch` is a built-in function similar to the native browser API `globalThis.fetch`.  
It works identically except when sending a request. `addon.fetch` automatically sends any required authentication headers Scratch might look for.  
By using this API, you do not have to worry about CSRF token, the X-Token, etc.

#### Example:
```js
// Using normal globalThis.fetch, this would require specifying the X-Token header.
const res = await addon.fetch(`https://api.scratch.mit.edu/users/${addon.auth.username}/message`);
const messages = await res.json();
console.log(messages[0]);
```


# addon.browserTabs
**Available in persistent scripts.**  
**NOT available in userscripts.**

Allows addons to use the extension's [browser.tabs API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs).


# addon.browserWindows
**Available in persistent scripts.**  
**NOT available in userscripts.**

Allows addons to use the extension's [browser.windows API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/windows).


# addon.notifications
**Available in persistent scripts.**  
**NOT available in userscripts.**  
**Required permissions: `notifications`**

Allows addons to create browser notifications. This API slightly differs from the `browser.notifications` API extensions can use.

## Functions
### addon.notifications.create(optionsObject)
Returns a promise that resolves to the ID (string) of the created notification.  
Shows a notification to the user according to the options object.  
[Options object reference](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/notifications/NotificationOptions).  
Note: for your convenience, neither specifying `buttons` and `requireInteraction` throws on Firefox.
### addon.notifications.update(stringNotificationId, optionsObject)
Returns a promise that resolves to `true` if succeeded, `false` if not.  
Updates a notification, given its ID.
### addon.notifications.clear(stringNotificationId)
Returns a promise that resolves to `true` if succeeded, `false` if not.  
Clears a notification, given its ID.
### addon.notifications.getAll()
Returns a promise that resolves to all currently active notifications created by the addon.

## Events
### click
Fires when any notification by the addon is clicked.  
`event.detail.id` is provided, which specifies which notification has been clicked.
#### Example:
```js
addon.notifications.addEventListener("click", function(event) {
  console.log("User clicked notification with ID " + event.detail.id);
});
```
### close
Fires when any notification by the addon is clicked.  
`event.detail.id` is provided, which specifies which notification has been closed.
### buttonclick
Fires when a button inside a notification by the addon is clicked.  
`event.detail.id` is provided, which specifies which notification received a button click.  
`event.details.buttonIndex` returns the index of the button that was clicked (first button has index of 0).  
Registering this event on Firefox won't throw.


# addon.badge
**Available in persistent scripts.**  
**NOT available in userscripts.**  
**Required permissions: `badge`**  

Allows addons to display a badge, a bit of text that is layered over the extension icon, frequently a number.

## Getters & setters
### addon.badge.text
Allows you to set the text on the badge.  
Accepts numbers, which are automatically converted to strings.  
`null` and `0` are considered as empty strings.  
If the badge is set to an empty string, it won't be displayed.
### addon.badge.color
Allows you to set the color of the badge.
Accepts any CSS supported color.