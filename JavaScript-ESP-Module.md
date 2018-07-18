## General Functions

### ESP.include
Use this function to include other JavaScripts into your main JS file.

Syntax:
`ESP.include("js_identifier")`

* _js_identifier_ is the identifier that you used to create the JavaScript file in esphome.app site.


### ESP.unixTimeStamp
Returns the current time measured in the number of seconds since the Unix Epoch (January 1 1970 00:00:00 GMT). 

Syntax:
`ESP.unixTimeStamp()`


### ESP.log
Adds a message to logs.

Syntax:
`ESP.log(message)`

* _message_ is the message that will be added to log.

Logs can be seen on the app. For compatibility you can also use `console.log(message)` with same effect.


## HTTP Functions

### ESP.httpGET
Connect to web and get contents. It's equal to use Ajax on JavaScript.

Syntax:
`ESP.httpGET(url, onCompleteCallback)`

* _url_ is the full address of the page or API address on your device.
* _onCompleteCallback_ is the callback that will be called when finished. General form of the callback is: `function(isSuccess, resultString){}` where isSuccess is boolean value indicating that connection was successful and resultString is the returned value of the http connection.

ESP.httpGET returns a session_id that can be used to cancel the connection if necessary.


### ESP.httpCancel
Cancels a connection that is not yet complete.

Syntax:
`ESP.httpCancel(session_id)`

* _session_id_ is the return value of the ESP.httpGET or ESP.httpPOST functions.



## Sections/Rows Functions

### ESP.updateRow
Updates the contents of a row in app.

Syntax:
`ESP.updateRow(page_id, row_id, property, value)`

* _page_id_ is the id of the page that you defined in esphome.app website. First page ID is always "default".
* _row_id_ is the id of the row that you defined in esphome.app website.
* _property_ is the property of the row that you need to update.
* _value_ is the value that will be set for that property.

This function does not return any value.

Example:
Assume you have a row with my_status_row as ID and type of "Key Value", first line changes the key part and second line updates the value.

	ESP.updateRow("default", "my_status_row", "key", "Device Status")    
	ESP.updateRow("default", "my_status_row", "value", "ALL OK")


### ESP.getRowValue
Get property values of a row.

Syntax:
`ESP.getRowValue(page_id, row_id, property)`

* _page_id_ is the id of the page that you defined in esphome.app website. First page ID is always "default".
* _row_id_ is the id of the row that you defined in esphome.app website.
* _property_ is the property of the row that you need the value of.

This function returns the value of the requested property.


### ESP.onValueChanged
Get notified if value of the row changed by user. Basically this is used for rows with editable controls like "Key Value Picker".

Syntax:
`ESP.onValueChanged(page_id, row_id, callback)`

* _page_id_ is the id of the page that you defined in esphome.app website. First page ID is always "default".
* _row_id_ is the id of the row that you defined in esphome.app website.
* _callback_ is the function that will be called when value of a row changed. General form of the _callback_ function is `function(newValue, page_id, row_id){}` where newValue is the new value of the row.

Example:

	ESP.onValueChanged('my_picker_row', function(newValue){
	    changeOperationMode(newValue);
	});


### ESP.onRowClicked
Get notified when a row clicked.

Syntax:
`ESP.onRowClicked(page_id, row_id, callback)`

* _page_id_ is the id of the page that you defined in esphome.app website. First page ID is always "default".
* _row_id_ is the id of the row that you defined in esphome.app website.
* _callback_ is the function that will be called when user tapped on the row. General form of the _callback_ function is `function(page_id, row_id){}`.

Example:

	ESP.onRowClicked('my_clickable_row', function(){
	    doSomething();
	});


## Built-in Editor Functions

### ESP.openEditor
Opens a new page to edit one of your JavaScript or data files.

Syntax:
`ESP.openEditor(file_id)`

* _file_id_ is the identifier that you used to create the JavaScript or data file in esphome.app site.

This function does not return any value.


### ESP.onEditorFileUpdated
Get notified when file edited in app and saved.

Syntax:
`ESP.onEditorFileUpdated(file_id, callback)`

* _file_id_ is the identifier that you used to create the JavaScript or data file in esphome.app site.
* _callback_ is the function that will be called when user saved the file. General form of the _callback_ function is `function(){}`.

Example:

	ESP.onEditorFileUpdated('my_json_data', function(){
	    doSomething();
	});


## Interaction with Pages

### ESP.openPage
Opens another page and push it to navigation controller.

Syntax:
`ESP.openPage(page_id, callback)`

* _page_id_ is the id of the page that you defined in esphome.app website. First page ID is always "default".
* _callback_ is the function that will be called when page opened and ready to use. General form of the _callback_ function is `function(){}`.


## User Data Files

### ESP.getUserData
Fetch contents of a user data file.

Syntax:
`ESP.getUserData(device_id, file_id, callback)`

* _device_id_ is the id of the device that you created in esphome.app website.
* _file_id_ is the identifier that you used to create the JavaScript or data file in esphome.app site.
* _callback_ is the function that will be called when fetch process complete. General form of the _callback_ function is `function(isSuccess, data){}` where _isSuccess_ is a boolean value indicating that operation was successful and data is the contents of the file.


### ESP.setUserData
Fetch contents of a user data file.

Syntax:
`ESP.setUserData(device_id, file_id, data, callback)`

* _device_id_ is the id of the device that you created in esphome.app website.
* _file_id_ is the identifier that you used to create the JavaScript or data file in esphome.app site.
* _data_ is the content of the file that you would like to save.
* _callback_ is the function that will be called when fetch process complete. General form of the _callback_ function is `function(isSuccess, data){}` where _isSuccess_ is a boolean value indicating that operation was successful and data is the contents of the file.



