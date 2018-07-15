# JavaScript ESP

## functions


***

### ESP.include
Use this function to include other JavaScripts into your main JS file.

Syntax:
`ESP.include("_js_identifier_")`

* _js_identifier_ is the identifier that you used to create the JavaScript file in esphome.app site.



### ESP.httpGET
Connect to web and get contents. It's equal to use Ajax on JavaScript.

Syntax:
`ESP.httpGET(_url_, _onCompleteCallback_)`

* _url_ is the full address of the page or API address on your device.
* _onCompleteCallback_ is the callback that will be called when finished. General form of the callback is: `_onCompleteCallback_(isSuccess, resultString)` where isSuccess is boolean value indicating that connection was successful and resultString is the returned value of the http connection.

ESP.httpGET returns a session_id that can be used to cancel the connection if necessary.


### ESP.httpCancel
Cancels a connection that is not yet complete.

Syntax:
`ESP.httpCancel(_session_id_)`

* _session_id_ is the return value of the ESP.httpGET or ESP.httpPOST functions.






