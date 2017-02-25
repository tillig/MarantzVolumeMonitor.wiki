Helpful reference projects that also use the Marantz API:

- [Client in Node.js](https://github.com/ntotten/marantz-avr/), in particular [this file](https://github.com/ntotten/marantz-avr/blob/master/lib/avreciever.js)
- [Client in Ruby](https://github.com/stoffus/marantz-rb/), in particular [this file](https://github.com/stoffus/marantz-rb/blob/master/lib/marantz/client.rb)
- [OpenHAB parser for Marantz/Denon XML](https://github.com/openhab/openhab1-addons/blob/3785265dffe40242105d0155e5215a191f2c35da/bundles/binding/org.openhab.binding.denon/src/main/java/org/openhab/binding/denon/internal/DenonConnector.java)
- [Examples of Marantz HTTP commands](http://www.sustainablenetworks.org/CIS508/?page_id=2203)

[I have some XML responses I gathered from my own receiver](API Responses) that helped in figuring out which nodes I was going to use for display.

You get the receiver info by issuing a GET to `http://<receiver-ip-address>/goform/formMainZone_MainZoneXml.xml`. The response will be [XML](API Responses).

The Node.js project has some notes mentioning that requests should be throttled to about four per second.