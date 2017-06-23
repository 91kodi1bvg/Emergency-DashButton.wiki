
## 1. RPi Grundkonfiguration

Erstes sollte der Raspberry Pi konfiguriert werden.
[Grundkonfiguration](https://raspberry.tips/raspberrypi-einsteiger/raspberry-pi-einsteiger-guide-konfigurieren-teil-3/)

## 2. DashButton
diese beiden Programme werden benötigt um die DashButtons später zu finden.
```
sudo apt-get install scapy tcpdump
```

Mit dem folgende Abschnitt [DashFinder.py](https://github.com/91kodi1bvg/Emergency-DashButton/blob/master/dashfinder.py) lassen sich die MAC-Adressen der jeweiligen DashButtons erkennen. 
````
from scapy.all import *
def arp_display(pkt):
   if pkt.haslayer(DHCP):
     print pkt[Ether].src
print "Druecken Sie den Dashbutton"
print sniff(prn=arp_display, filter="(udp and (port 67 or 68))", store=0)
````

## 3. GoogleDocs
Für die Nutzung der GoogleDocs müssen folgende programme installiert werden
```
sudo pip install gspread
sudo pip install --upgrade oauth2client
```

https://docs.google.com/spreadsheets/d/1bOYdlPPzAJKU_jrCtBR7uPHkmb8aE35SGqCPvQSsuRM/edit?usp=sharing