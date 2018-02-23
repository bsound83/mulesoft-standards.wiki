Issues may arise within MuleSoft. These issues have been seen by multiple users within the community. This page is a collection of those known issues with work arounds or resolutions.

***

## TITLE:"WARNING: GRIZZLY0005: Can not set SO_KEEPALIVE to true" displayed on the logs
**SOURCE**: [https://support.mulesoft.com/s/article/WARNING-GRIZZLY0005-Can-not-set-SO-KEEPALIVE-to-true-displayed-on-the-logs](https://support.mulesoft.com/s/article/WARNING-GRIZZLY0005-Can-not-set-SO-KEEPALIVE-to-true-displayed-on-the-logs)

**SYMPTOM**:
You see a message like the following in your logs
```
May 02, 2017 4:19:16 PM org.glassfish.grizzly.nio.transport.TCPNIOTransport$DefaultChannelConfigurator postConfigure 
WARNING: GRIZZLY0005: Can not set SO_KEEPALIVE to true 
java.net.SocketException: Invalid argument: no further information
```
**CAUSE**:
This only appears when running on Windows based systems and is caused by a known Grizzly bug.
The Grizzly code is setting the socket options once the TCP connection has completed but before any data has been sent, however, due to this [known bug](http://bugs.java.com/view_bug.do?bug_id=7014244) it's not able to do that on Windows family operating systems.

**SOLUTION**:
These warning messages are only informational and don't affect the well behavior of your application, you may safely ignore them. If you want to prevent these from swelling the log, can change the logging level for org.glassfish.grizzly.nio.transport.TCPNIOTransport to ERROR, like the following in log4j2.xml: 
```
<AsyncLogger level="ERROR" name="org.glassfish.grizzly.nio.transport.TCPNIOTransport"/>
```

***