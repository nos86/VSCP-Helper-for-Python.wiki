This page is dedicated to all classes implemented as low-level layer used to handle the communication with the [VSCP Daemon](http://www.vscp.org/docs/vscpd/doku.php?id=start) installed on server. Classes present in `vscphelper.websocket` are:<br/>
* [websocket](https://github.com/nos86/VSCP-Helper-for-Python/wiki/Websocket-handling#websocket)
* [answer](https://github.com/nos86/VSCP-Helper-for-Python/wiki/Websocket-handling#answer)

# websocket<br/>
This class (vscphelper.websocket.websocket) is in charge to handle the websocket connection with VSCP Daemon, exchanging message and handling answers and events. <br/>
Protocol used in communication is completely described [here](http://www.vscp.org/docs/vscpd/doku.php?id=vscp_daemon_websocket_protocol_description)<br/>

Functions are:

`init(hostname='localhost', port=8080, debug = False, timeout=2, eventCallback=None)`
* **hostname** defines the ip of server where VSCPd is installed. _Default value is localhost_
* **port** defines the listening port on server for websocket. _Default value is the VSCPd default port (8080)_
* **timeout** defines the maximum time to get an answer after a string is sent. _Default value is 2 seconds_
* **eventCallback** defines a function will be called when a streaming event is received. This parameter is **mandatory** and the callsign of function is defined as `event_callback(answer)`
<br/>

As soon as the object is initialized, websocket is opened. <br/>
If connection fails, an `VSCP_ERROR_COMMUNICATION` Exception is risen otherwise, as soon as the authentication seed is sent by server, it is stored in object variable named `seed` 

`setTimeout(self, timeout)`<br/>
This function allows to change the maximum time to get an answer from server. <br/>
Timeout is applied only for answer expected after a string is sent. Event data is **not** affected by this value.

If zero is passed as argument, ValueError will be risen

`send(self, msg)`<br/>
This function allows to send a string (`msg`) to server. It's a blocking routine that returns the answer from websocket. Returned object is `vschelper.websocket.answer`. If server do not answer in time, `VSCPException` is risen with code: _VSCP_ERROR_TIMEOUT_


Variables are:<br/>
* **connected**: boolean variable that indicates if websocket is connected or not<br/>
* **seed**: string variable that contains the seed sent by websocket for authentication


Example how-to you this class:

    def receiveEvent(self, msg):
        print(msg.message)
    
    ws = websocket(hostname='127.0.0.1', port=8080, eventCallback = receiveEvent, debug=True) 
    ws.send("C;NOOP")


# answer<br/>