# 1. Wlan
Internetzugang findet über einen TP-LINK 450Mbps Wireless N Router: TL-WR940N <br> 
Einrichtung: http://tplinkwifi.net

# 2. Dash Button

Für das Einrichten des Dash Buttons braucht man lediglich ein Smartphone mit der Amazon-App für iOS oder Android. Der Dash Button ist daher bei der erste Einrichtung über Bluetooth mit der App zu verbinden. Anschließend folgt über die App-Eingabe Einrichtung der Wlan-Zugangsdaten für den Dush-Button, dadurch ist die direkte Verbindung mit dem Internet möglich. Detaillierte Anleitung finden Sie hier: https://www.amazon.de/gp/help/customer/display.html?nodeId=201746340

# 3. Philips Hue

# 4. IFTTT
Im Folgenden werden zwei Beispiele näher erläutert:

> 1. Eintrag in GoogleDocs
> 1. Versenden einer Email mit vordefinierten Text und Empfänger



![IFTTT](https://github.com/91kodi1bvg/Emergency-DashButton/blob/master/Presentation/Process/IFTTT-Eevent.png?raw=true)
![eMail](https://github.com/91kodi1bvg/Emergency-DashButton/blob/master/Presentation/Process/IFTT-E-Mail.png?raw=true)






# 5. Raspberry Pi
Im zweiten Schritt erfolgt die Einrichtung des RaspberryPi, dies ist notwendig um die Kommunikation zwischen den BashButton und der Anwendungen zu gewährleisten.
### 5.1 RPi Grundkonfiguration

Erstes sollte der Raspberry Pi konfiguriert werden.
[Grundkonfiguration](https://raspberry.tips/raspberrypi-einsteiger/raspberry-pi-einsteiger-guide-konfigurieren-teil-3/)

### 5.2 DashButton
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

### 5.3 GoogleDocs
Für die Nutzung der GoogleDocs müssen folgende programme installiert werden
```
sudo pip install gspread
sudo pip install --upgrade oauth2client
```

https://docs.google.com/spreadsheets/d/1bOYdlPPzAJKU_jrCtBR7uPHkmb8aE35SGqCPvQSsuRM/edit?usp=sharing