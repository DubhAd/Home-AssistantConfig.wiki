Here's a list of all the hardware I'm using, first for home automation, then in general.

## Home Automation hardware

* [Raspberry Pi3](https://www.raspberrypi.org/products/)
  * I've got half a dozen of these now. I run Plex on one, PiVPN on another, one is my backup server, one runs a Minecraft server, one manages the cameras, and obviously one runs Home Assistant
  * [Sandisk Extreme](https://www.sandisk.co.uk/home/memory-cards/microsd-cards/extreme-microsd) micro SD cards
    * Each Pi has two of these, one onboard and one in a [Kingston MicroSD reader]
(https://www.kingston.com/en/flash/readers/fcr-mrg2) so I can do bootable backups with rpi-clone.
  * [CSL Bluetooth adapter](https://www.amazon.co.uk/gp/product/B00VFT4LD2/) for the [Bluetooth device tracker](https://home-assistant.io/components/device_tracker.bluetooth_tracker/), to augment the Nmap device tracker (uses a CSR8510 A10 chip)

Z-Wave
* Z-Wave.me [Razberry](https://razberry.z-wave.me/) Z-Wave board - it has the advantage of not using a USB port, but does require that the onboard Bluetooth is disabled
  * Aeotec [MultiSensor 6](https://aeotec.com/z-wave-sensor)
  * Fibaro [motion sensor](https://www.fibaro.com/en/products/motion-sensor/) in the living room
  * Fibaro FGK10x door sensors (previous generation, superseded by the [FGDW-002](http://manuals.fibaro.com/door-window-
sensor-2/)) on the garage doors
  * Sensative [door/window strips](https://www.stripsbysensative.com/strips-guard/) on the external house doors
  * TKB [TKB TZ69E](http://www.tkbhome.com/?cn-p-d-271.html) - metering wall plugs
  * Foxx Project [Smart Switch](https://www.getfoxx.com/products) (which identifies itself as an Aeotec ZW075, aka Smart Switch Gen5). These are cheap, but there's no local switch control for the attached device. Mostly I'm using these as range extenders.
  * NodOn [Octan Remote](http://nodon.fr/en/z-wave/octan-remote_7-2) in the master bedroom to provide manual control of the Yeelight. It was originally used by the kitchen door, where the next item is now mounted.
  * NodOn [Soft Remote](https://nodon.fr/en/nodon/z-wave-soft-remote/) in the second bedroom, to also provide manual control of that room's Yeelight.
  * Z-Wave.me [WALLC-S](http://eng.z-wave.me/index.php?id=30) wall controller, to provide a wall switch for the garden lights

Lighting
* [Yeelight](https://home-assistant.io/components/light.yeelight/) component and [led strips](https://www.yeelight.com/en_US/product/pitaya), one mounted behind the headboard in the master bedroom, and one along the wall side of the bed frame in the second bedroom. These provide good enough lighting to read by at night, and also to help wake us in the morning.
* Outdoor mains [240V led strip](https://www.lightingever.co.uk/220-240-v-ac-led-strip-multicolour-5050-50m.html) which we turn on and off with one of the wall plugs

Media
* [Sonos](https://www.sonos.com/) speakers and [component](https://home-assistant.io/components/media_player.sonos/)
* [Squeezebox Radio](http://support.logitech.com/en_us/product/squeezebox-radio-black) as a smart alarm clock, and [associated component](https://home-assistant.io/components/media_player.squeezebox/)
* Samsung TVs - though one's too old to integrate

Voice Control
* [Google Home Mini](https://store.google.com/product/google_home_mini), with the [Google Assistant](https://home-assistant.io/components/google_assistant/) component

Misc
* [LaMetric](https://lametric.com/) for [notifications](https://home-assistant.io/components/notify.lametric/) "in person", and it's a clock the rest of the time

## Other hardware

* [Samsung Xpress SL-M2835DW](http://www8.hp.com/uk/en/products/samsung-printers/product-detail.html?oid=17309893) as a cheap but good laser printer
* HiWatch IPC-T140 POE camera
* XBox One
* A few USB3 hard drives (for backups)
* A couple of [RTL-SDR](https://www.rtl-sdr.com/) units, one is streaming the local radio station across the network, the other I'm experimenting with ADS-B.
* [Asus Chromebook flip](https://www.asus.com/uk/2-in-1-PCs/ASUS-Chromebook-Flip-C302CA/) because 99% of what I do doesn't need a Windows laptop
* Two Zyxel GS1900 smart switches, and two NetGear ProSafe switches. The Zyxel are far better, but they also cost more.

I expect to add Ubiquiti gear over the next year, both a Security Gateway and an AC Pro.