# JavaScript Utils

## functions


***

### httpGET
Connect to web and get contents. It's equal to use Ajax on JavaScript.

Syntax:
`httpGET(_url_, _onCompleteCallback_)`

* _url_ is the full address of the page or API address on your device.
* _onCompleteCallback_ is the callback that will be called when finished. General form of the callback is: `_onCompleteCallback_(isSuccess, resultString)` where isSuccess is boolean value indicating that connection was successful and resultString is the returned value of the http connection.
