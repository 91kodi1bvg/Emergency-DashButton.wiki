# 1. Wlan
Internetzugang fand über einen TP-LINK 450Mbps Wireless N Router: TL-WR940N <br> 
Linkadresse zu der Bedienungseinleitung findet man hier:
[[TL-WR940N(EU)_V6_User Guide | http://static.tp-link.com/1910012105_TL-WR940N(EU)_V6_UG.pdf]]

# 2. Dash Button

Für das Einrichten des Dash Buttons braucht man lediglich ein Smartphone mit der Amazon-App für iOS oder Android. Der Dash Button ist daher bei der erste Einrichtung über Bluetooth mit der App zu verbinden. Anschließend folgt über die App-Eingabe Einrichtung der Wlan-Zugangsdaten für den Dush-Button, dadurch ist die direkte Verbindung mit dem Internet möglich. Detaillierte Anleitung finden Sie hier: https://www.amazon.de/gp/help/customer/display.html?nodeId=201746340

# 3. Philips Hue
Im Projekt benutze integrative Lösung von Home Assistant hat uns ermöglicht die Bedienung der Hue-Lampe mit Python mit wenig Code zu Testen.

Einzuschalten: 
````
import homeassistant.remote as remote
from homeassistant.const import STATE_ON

api = remote.API('192.168.1.188:8123', '')
remote.set_state(api, 'light.hue_color_lamp_1', new_state=STATE_ON)
````
oder auszuschalten: 
````
import homeassistant.remote as remote
from homeassistant.const import STATE_OFF

api = remote.API('192.168.1.188:8123', '')
remote.set_state(api, 'light.hue_color_lamp_1', new_state=STATE_OFF)
````

![Persönliche kabellose Beleuchtung](https://images.philips.com/is/image/PhilipsConsumer/8718291241737-IMS-de_DE?wid=494&hei=435&$pnglarge$)

Für weitere Implementierung könnte betrachtet werden die bestimmten Farbtöne, Kontraste oder ein Spektrum an verschiedenen Farben, einzusetzen um die ideale Beleuchtung für evtl. bestimmte Zeiten zu integrieren. 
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
sudo apt-get install python- scapy tcpdump 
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
### 5.5 E-Mail mit IFTTT
Die folgende Methode ruft die IFTT URL mittels Post-Requests auf und löst dadurch das Event (E-Mail) aus. 
````
def ifttt_post(value):
    #IFTT URL mit dem E-Mail Event, kann direkt von der IFTTT Seite kopiert werden.
    url = 'https://maker.ifttt.com/trigger/Patient/with/key/1ZtlOAudE_eoCRCU0UVsa'
    #Hier übergeben wir Parameter an die URL. Diese werden direkt beim Aufruf uebergeben (Value)
    query = {'value1': value}
    #Hier wird die URL zusammengebaut und der Request ausgelöst. 
    res = requests.post(url, data=query)
    #Hier wird die Antwort auf der Konsole ausgegeben
    print(res.text)
````
### 5.4 GoogleTabellen mit IFTTT

```
def 2google(name):
    url = 'https://maker.ifttt.com/trigger/2google/with/key/1ZtlOAudE_eoCRCU0UVsa'
    lt = localtime()
    wochentag = strftime("%A",lt)
    query = {'value1': wochentag , 'value2' : name}
    res = requests.post(url, data=query)
    print(res.text)
```
### 5.5 GoogleTabellen mit Python
Für die Nutzung der GoogleDocs müssen folgende programme installiert werden
```
sudo pip install gspread
sudo pip install --upgrade oauth2client
```
Um in die Google Tabellen schreiben zu können wird folgender 2google.py benötigt. 

```
from scapy.all import *
import subprocess
import requests
import time
import gspread
import locale
from time import *
from oauth2client.service_account import *

def 2google(message = ''):
  scope = ['https://spreadsheets.google.com/feeds']
  #Die Credentials sollten als erstes angelget werden und der Pfad angepasst
  credentials = ServiceAccountCredentials.from_json_keyfile_name('/home/pi/credentials.json', scope)
  gspeadcreds = gspread.authorize(credentials)
  # Der Schlüssel sollte von der GoogleTabelle übernommen werden
  wkeys = gc.open_by_key("1Y34234pudshjalhJHDSAHLdhjknsaSADAioe").sheet1
  lotime = localtime()
  uhrzeit = strftime("%-H:%M",lt)
  wochentag = strftime("%A",lt)
  print wochentag
  print uhrzeit
  wkeys.append_row([,wochentag,uhrzeit,message])
  
2google("DK")  
```
weiter Infos: 
[GIT- Spreadsheets](https://github.com/burnash/gspread)
[Spreadsheets](https://www.mattcutts.com/blog/write-google-spreadsheet-from-python/)
https://docs.google.com/spreadsheets/d/1bOYdlPPzAJKU_jrCtBR7uPHkmb8aE35SGqCPvQSsuRM/edit?usp=sharing