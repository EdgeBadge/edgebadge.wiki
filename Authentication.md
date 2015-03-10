Authentication for EdgeBadge is implemented by using the [Mozilla Persona](https://www.mozilla.org/en-US/persona/) service. This is required due to the restrictions of the Open Badges Infrastructure. This article focuses on how the various functions are implemented.

##Technology
Mozilla Persona is a decentralized authentication system developed by the Mozilla Foundation. The system origins from the BrowserID protocol which was developed by Mozilla too. The basic concept of Persona is to identify the user by its email address with focus on privacy. (Who doesn't love good privacy, mh?)

##Verification
In order to verify the user, Persona creates a so called _assertion_ which is basically a cryptographically signed email address. In order to get the plain text data (email address, etc) the website needs to verify the data by sending a POST request to Persona's verification server.

##Implementation
The auth page includes the Persona Javascript library by using a default HTML script tag.

    <script src="https://login.persona.org/include.js"></script>

Using the `navigator.id.watch` function, the browser listens for login or logout events on the page and reacts to them by calling the `onlogin`and `onlogout` callback functions.
These callbacks start AJAX requests to the backend server for further processing and verification.

