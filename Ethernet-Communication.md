# MAC Address

The [Ethernet shield](https://www.arduino.cc/en/Guide/ArduinoEthernetShield) needs a MAC address, assigned via software, to get on the network. Some shields come with stickers that have MAC addresses; mine didn't. I tweaked the MAC address as seen in the examples so it was different.

# Pin Conflict with LCD Shield

The Ethernet shield I got uses pins 10-13 based on the [V1 specs](https://www.arduino.cc/en/Main/ArduinoEthernetShieldV1). The LCD shield I have uses pin 10 as the backlight enable/disable pin. ☹️ To fix this conflict I wired pin 3 of the Arduino to pin 10 of the LCD shield. I use the backlight enable/disable to "turn on/off" the display. Some folks just clip pin 10 off the LCD shield; I didn't go that route.

# UDP Multicast and UPnP Discovery

I wanted to have the Arduino use [SSDP](https://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol) to discover the receiver UPnP information but you need to be able to do UDP multicast for that. However, [it looks like my Ethernet shield has UDP multicast disabled](http://forum.arduino.cc/index.php?topic=19693.0) and I can't find anyone who has multicast working with the Ethernet shield. Examples are always with the wifi shield, which has different specs.

I did find [this one example](https://tkkrlab.nl/wiki/Arduino_UDP_multicast) of multicast with the Ethernet shield but after messing with it for quite some time and failing to get it to function, I moved on.

To avoid getting hung up on that and get the job done, I changed my plan so you have to configure the receiver IP address directly.

This PowerShell script can do that discovery/enumeration using the Windows `UPnPDeviceFinder` API.

``` powershell
$finder = New-Object -ComObject UPnP.UPnPDeviceFinder;
$devices = $finder.FindByType("upnp:rootdevice", 0)
foreach($device in $devices)
{
    Write-Host -ForegroundColor Red ---------------------------------------------
    Write-Host -ForegroundColor Green Device Name: $device.FriendlyName
    Write-Host -ForegroundColor Green Unique Device Name: $device.UniqueDeviceName
    Write-Host -ForegroundColor Green Description: $device.Description
    Write-Host -ForegroundColor Green Model Name: $device.ModelName
    Write-Host -ForegroundColor Green Model Number: $device.ModelNumber
    Write-Host -ForegroundColor Green Serial Number: $device.SerialNumber
    Write-Host -ForegroundColor Green Manufacturer Name: $device.ManufacturerName
    Write-Host -ForegroundColor Green Manufacturer URL: $device.ManufacturerURL
    Write-Host -ForegroundColor Green Presentation URL: $device.PresentationURL
    Write-Host -ForegroundColor Green Type: $device.Type
}
```

You'll get back a list of devices with each looking like this:

```
Device Name: Marantz SR5010
Unique Device Name: uuid:ffffffff-ffff-ffff-ffff-ffffffffffff
Description: AV SURROUND RECEIVER
Model Name: *SR5010
Model Number: 5010
Serial Number: 000123456789
Manufacturer Name: Marantz
Manufacturer URL: http://www.marantz.com/
Presentation URL: http://192.168.1.16/
Type: urn:schemas-upnp-org:device:MediaRenderer:1
```

You want the "presentation URL" field - that's the IP address of the receiver.