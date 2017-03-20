In many cases it is helpful to know how the official Sonos controller communicates with the players. To find out, you can use [Wireshark](www.wireshark.org). Wireshark is an application to capture network traffic and analyze it.

To capture your Sonos packets with Wireshark, you can do the following:

* [Download](www.wireshark.org/download.html) and install Wireshark if you haven't got it already.
* In the Sonos controller, go to `Help` > `About my Sonos system` and copy the IP address of your speaker. If you want to analyze traffic from music library requests, use the IP of the 'Connected ZP'.
* Open Wireshark and select the connection type you are using.
* In the 'Capture Filter' box, enter  
  `host` `[insert IP from previous step]`  
  to only capture packets to or from your speaker.
* Press enter to start capturing.
* Go to the Sonos controller and execute the action you want to investigate.
* Stop capturing by clicking the red square at the top left.

After you have captured the packets, you can analyze their content:

* Filter the view for `http.request` or just `http`.
* Right-click a packet and select `Follow` > `HTTP Stream`.
* In this window, you can see the XML exchanged by your computer and the player.

You will probably be interested in the `SOAPACTION`, which represents the called method, and the XML within `<s:Envelope>`.