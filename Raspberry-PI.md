
## 1. Grundkonfiguration

Erstes sollte der Raspberry Pi konfiguriert werden.
[Grundkonfiguration](https://raspberry.tips/raspberrypi-einsteiger/raspberry-pi-einsteiger-guide-konfigurieren-teil-3/)

diese beiden Programme werden benötigt um die DashButtons später zu finden.
```
sudo apt-get install scapy tcpdump
```
Der Folgende Abschnitt sorgt für die Initialisierung der MAC-Adressen der Buttons 

````
from scapy.all import *
def arp_display(pkt):
   if pkt.haslayer(DHCP):
     print pkt[Ether].src
print "Druecken Sie den Dashbutton"
print sniff(prn=arp_display, filter="(udp and (port 67 or 68))", store=0)
````

Damit lässt sich testen