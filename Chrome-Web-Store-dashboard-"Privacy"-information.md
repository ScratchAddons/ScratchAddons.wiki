## Single purpose
Allows users to customize their experience on the Scratch website (scratch.mit.edu) by providing previously unavailable features, settings and themes. Many provided features make use of the "Scratch API" (api.scratch.mit.edu).

## Permission justification
| Permission                  | Justification                                                                                                                         |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| https://\*.scratch.mit.edu/* | Used to access information from, and run content scripts on the Scratch website.                                                        |
| cookies                     | Used to access the scratchcsrftoken cookie, which needs to be included as an X-CsrfToken header for Scratch API calls.                |
| webRequest                  | Necessary in order to add an artificial "Referer" header so that requests to the Scratch API from the background page correctly work. |
| webRequestBlocking          | Necessary in order to add, edit and remove headers before they are sent (see webRequest).                                                                                                                 |
| storage                     | Used to store extension settings.                                                                                                     |

#### Are you using remote code?
No, I am not using remote code