# Release Notes for JusPay Safe

This wiki contains brief note on the releases, which may not be included in the integration docs. It also contains change information, on what bugs have been fixed, and what features have been added in the current version.

* [v0.6.24](#v0624)
* [v0.6.23.3](#v06233)
* [v0.6.23.2](#v06232)
* [v0.6.23.1](#v06231)
* [v0.6.23](#v0623)
* [v0.6.22](#v0622)
* [v0.6.21.1](#v06211)
* [v0.6.21](#v0621)
* [v0.6.20](#v0620)

## v0.6.24

+ Updating certificates for SSL issue on webview 53, 54
+ Javascript API updates on Android version 19 and above
+ Enhanced performance of Reload Dialog 
+ Smart Waiting Dialog Dismissal
+ Overall stability enhancements

## v0.6.23.3

+ Fatal exception fixed
+ Bug fixes

## v0.6.23.2

+ Adding merchant callbacks: onSessionCreated and onSessionRegistered

## v0.6.23.1

+ Stability enhancements

## v0.6.23

+ Html5 offline caching enabled
+ No longer asking READ_PHONE_STATE permission on Android 23 and above. Reusing the permission if already granted to the merchant app.
+ Minor issues in logging resolved
+ Otp Detection logic update
+ Reload Dialog performance enhancement
+ Bug fixes

## v0.6.22

+ Storing the customer id only for devices api >= 18 and having a screen lock.
+ Adding RSA algorithm to encrypt the customer id before storing to storage.
+ Using v1-certificates verification logic for JuspayTrustManager.
+ Bug fixes

## v0.6.21.1

+ Adding an option to close the browser from acs for the merchants who needs the endUrl to be loaded and then closed.

## v0.6.21

+ Fixed a crash caused on passing endUrlRegex during activity based integration.
+ Added onWebViewReady() callback in BrowserCallback to give merchants access to webview in activity based integration.
+ onPageStarted() and endUrlReached() callback methods of BrowserCallback also now return WebView instance.

## v0.6.20

+ Performance enhancements (w.r.t latency)
+ Few memory leaks and bugs fixed
+ Dropout analyser callback added