# JavaScript ESP

## General Functions

### ESP.include
Use this function to include other JavaScripts into your main JS file.

Syntax:
`ESP.include("_js_identifier_")`

* _js_identifier_ is the identifier that you used to create the JavaScript file in esphome.app site.

### ESP.unixTimeStamp
Returns the current time measured in the number of seconds since the Unix Epoch (January 1 1970 00:00:00 GMT). 

Syntax:
`ESP.unixTimeStamp()`



## HTTP Functions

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



## Sections/Rows Functions

### ESP.updateRow
Updates the contents of a row in app.

Syntax:
`ESP.updateRow(_row_id_, _property_, _value_)`

* _row_id_ is the id of the row that you defined in esphome.app website.
* _property_ is the property of the row that you need to update.
* _value_ is the value that will be set for that property.

This function does not return any value.

Example:
> ESP.updateRow("my_status_row", "key", "Device Status")
> ESP.updateRow("my_status_row", "value", "ALL OK")





