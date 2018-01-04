# Release Notes for JusPay Safe

This wiki contains brief note on the releases, which may not be included in the integration docs. It also contains change information, on what bugs have been fixed, and what features have been added in the current version.

* [v0.6.24]
* [v0.6.23.3]
* [v0.6.23.2]
* [v0.6.23.1]
* [v0.6.23]
* [v0.6.22](#v0.6.22)
* [v0.6.21.1]
* [v0.6.21]
* [v0.6.20]

# v0.6.24

Removed v1 assets(acs, config, uber and dropout js files)
Adding SSL certificate for Geotrust
Javascript Insertion support added for api versions 19 and above
Enhanced performance of Reload Dialog 
Adding empty string check for sslWhiteListDomainRegex
Adding namespace for local asset files(file_name-0.6rc9-0.6.24-1.jsa)
Adding minimal logs(client_id, order_id, txn_id, session_id) at session start
Adding log lines for Activity based integration and Express checkout integration 
Fixed the “Remotes not downloading" issue
Adding new logic for waiting dialog dismissal
Catching OutOfMemoryException when reading from or writing to assets 
Godel disable with reason READ_ASSET_FAILED added
GlobalLayoutListener exception fix

----------------------- 

## v0.6.24

Removed v1 assets(acs, config, uber and dropout js files)
Adding SSL certificate for Geotrust
Javascript Insertion support added for api versions 19 and above
Enhanced performance of Reload Dialog 
Adding empty string check for sslWhiteListDomainRegex
Adding namespace for local asset files(file_name-0.6rc9-0.6.24-1.jsa)
Adding minimal logs(client_id, order_id, txn_id, session_id) at session start
Adding log lines for Activity based integration and Express checkout integration 
Fixed the “Remotes not downloading" issue
Adding new logic for waiting dialog dismissal
Catching OutOfMemoryException when reading from or writing to assets 
Godel disable with reason READ_ASSET_FAILED added
GlobalLayoutListener exception fix

## v0.6.23.3

Fixing fatal null pointer exception
BackPress dialog issue during network failures fixed

## v0.6.23.2

Adding merchant callbacks: onSessionCreated and onSessionRegistered

## v0.6.23.1

Logging can_store_customer_id
Adding try catch while extracting value from config
Using PermissionChecker for Android version >= M and PackageManager for android version < M for checking if the permission is present and granted.

# abc

asdfasdf

# v0.6.23

Html5 offline caching enabled.
Logging Device identifiers: Android Id and MAC address will be logged in all sessions. Device Id will be logged if the phone has READ_PHONE_STATE permission. If the permission is not present and the corresponding Device Id is found in shared preferences, it will be logged. Else, Device Id will be empty. 
SetNumberOfExtraParameterAllowed control transferred to config.
Missing of log numbers 76,152 issue resolved.
Otp rule case made insensitive for Group 1.
Track event added with event value "sms_permissions_present".
Reload Dialog performance enhancement.
If file is corrupted, in next session new file shall be downloaded.
Displays a cumulative "urls_excluded" log instead of separate logs for each url

# v0.6.22

Storing the customer id only for devices api >= 18 and having a screen lock.
Adding RSA algorithm to encrypt the customer id before storing to storage.
Using v1-certificates verification logic for JuspayTrustManager.
Fixed the "remotes file downloading at every alternate session" bug

## v0.6.21.1

Adding an option to close the browser from acs for the merchants who needs the endUrl to be loaded and then closed.

## v0.6.21

Fixed a crash caused on passing endUrlRegex during activity based integration.
Added onWebViewReady() callback in BrowserCallback to give merchants access to webview in activity based integration.
onPageStarted() and endUrlReached() callback methods of BrowserCallback also now return WebView instance.

## v0.6.20

Performance enhancements (w.r.t latency)
Few memory leaks and bugs fixed
Dropout analyser callback added