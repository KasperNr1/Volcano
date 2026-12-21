Unterschied zwischen ‘Forwarding’ und 'Routing’
- Analogie Autofahren: Routing = Schilder Aufstellen, Forwarding = Anhand der Schilder Abbiegen und Navigieren

Aufbau von Weiterleitungstabellen in `Datagramm Transmission Mode` vs in `Virtual Circuit Mode` (2 Eingträge vs. 4 Einträge + Namen der Einträge)

IP-Adressbereiche
0.0.0.0
Loopback 127/8
locale
- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

IP-Multicast
224.0.0.0/8 - 239.0.0.0/8

Local Broadcast
255.255.255.255 

Reservierte Adressbereiche nicht (224.0.0.0/8-239.0.0.0/8)


IP / ARP Adressauflösung
Foliensatz 2, Seite 30
Aufgaben ähnlich zu den Beispielen im video


Pseudocode für Algorithmen wie Dijkstra

Folie 33 in Foliensatz 2 (Network Layer) Erklären können 
![](GdISlideScreenshot.png)
Time To Live erklären können (Handling von loops)

IPv6 Adressen verstehen

IPv4 und IPv6 Vergleichen.
Z.B. Aufbau der Header und Features der Standards (was fällt weg / kommt dazu / bleibt)
- Fragmentierung
- Checksumme
- Time To Live
- ...

Extension headers (IPv6)
Konzept erklären und wichtige Kennen
- Encrypted Security Payload
- Source-Routing
- Destination Options


Gateway Protokolle Abkürzungen
- BGP
- IGP
- EGP
- ...

Count to $\infty$ Problem grundlegend erklären können.

Bellman-Ford Algorithmus kennen und Zusammenhang zu Routing erklären

Bellman-Ford Und Dijkstra Erklären + Pseudocode

Inter- vs. Intradomain Routing
Wann wird was eingesetzt?


> [!DANGER] Philosophie
> verstehen, nicht auswendig


Fusionieren von BGP und IGP Routing-Tabellen zu einer Forwarding-Tabelle


LISP

TCP:
- Besonders Congestion Control
- Flow Control

UPD
- Source-Port
- Dest-Port
- Checksum
- noch ein viertes im Header



Connectionless and Connection-Oriented Multiplexing

Stop-And-Wait
- Einsatz und Schwachstellen
- Einsatz in Bluetooth, schlecht bei Hoher RoundTripTime und großen Datenmengen

Go-Back-N
Zustandsautomat-Darstellung lesen können

Historie aus gesendeten Nachrichten / Acks / Timeouts und vervollständigen unter der Annahme verschiedener Algorithmen (GoBackN / Selective Repeat...)


`BDP` Bandwith Delay Product

`DCCP` und `SCTP` kennen und ihre Unterschiede

`mpTCP` Multipath TCP Konzeptionell kennen

`LEDBAT` Konzept Kennen


Unterschiede zwischen 6to4 (IPv6 Knoten Kommunizieren durch Ipv4 Network)
und Nat64 Um ipv4 Host im Ipv6 Netz erreichbar zu machen


# Neuer Stoff
VPN ist neu im Skript, aber nicht für die Klausur relevant

Reverse-Proxy sind ebenfalls neu, aber durchaus relevant.

