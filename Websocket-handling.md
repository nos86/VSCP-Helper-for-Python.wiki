This page is dedicated to all classes implemented as low-level layer used to handle the communication with the [VSCP Daemon](http://www.vscp.org/docs/vscpd/doku.php?id=start) installed on server. Classes present in `vscphelper.websocket` are:<br/>
* websocket
* answer

# websocket <br/>
This class (vscphelper.websocket.websocket) is in charge to handle the websocket connection with VSCP Daemon, exchanging message and handling answers and events. <br/>
Protocol used in communication is completely described [here](http://www.vscp.org/docs/vscpd/doku.php?id=vscp_daemon_websocket_protocol_description)

`init(hostname='localhost', port=8080, debug = False, timeout=1, eventCallback=None)`