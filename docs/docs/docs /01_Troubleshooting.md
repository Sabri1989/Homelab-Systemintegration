# Troubleshooting & Lessons Learned

In diesem Dokument sind die wichtigsten technischen Herausforderungen dokumentiert, die während des Aufbaus des Homelabs aufgetreten sind, sowie die entsprechenden Lösungsansätze.

## 1. Netzwerk-Isolation & Routing
*   **Problem:** Der Host (Proxmox) und der Mac konnten die VMs im internen `vmbr1`-Netz (192.168.16.0/24) nicht direkt erreichen.
*   **Ursache:** Fehlende IP-Adresse auf der Bridge `vmbr1` und fehlendes Routing zwischen WAN (vmbr0) und LAN (vmbr1).
*   **Lösung:** Zuweisung einer Management-IP (`192.168.16.2/24`) auf der `vmbr1` und Nutzung von **SSH-Tunneling / Jump Host** für den sicheren Zugriff von außen.

## 2. pfSense Boot- und Konfigurationsprobleme
*   **Problem:** pfSense bootete nicht von der virtuellen Festplatte und verlor nach einem Neustart die LAN-IP.
*   **Ursache:** Inkompatibilität von SeaBIOS mit VirtIO-SCSI und ein bekannter Bug in Version 2.7.2 bei der IP-Zuweisung über die Konsole.
*   **Lösung:** Umstellung der virtuellen Festplatte auf **IDE/SATA** und der Netzwerkkarten auf **e1000**. Manuelle Neuzuweisung der Interfaces über die Console.

## 3. DNS & Internet in der Domäne
*   **Problem:** Nach der Installation des Active Directory hatten die Clients (und der Server selbst) keinen Internetzugriff.
*   **Ursache:** Der DNS-Server zeigte auf sich selbst (`127.0.0.1`), kannte aber keine externen Domains.
*   **Lösung:** Einrichtung von **DNS-Forwardern** (8.8.8.8, 1.1.1.1) im DNS-Manager.

## 4. Docker Container Networking
*   **Problem:** Der Zammad-Container konnte nicht mit dem Windows-Server (via LDAP) kommunizieren und startete nicht korrekt.
*   **Ursache:** Container haben eine isolierte Netzwerkumgebung. `localhost` zeigte auf den Container selbst, nicht auf den Host (Mac).
*   **Lösung:** Verwendung von `host.docker.internal` für die Host-Verbindung und expliziter DNS-Eintrag (`dns: 8.8.8.8`) im Docker-Compose-File.

## 5. Hybrid Cloud & Dynamic IP
*   **Problem:** Der Site-to-Site VPN-Tunnel zu Azure konnte nicht stabil aufgebaut werden.
*   **Ursache:** Der Heimrouter (FRITZ!Box) besitzt eine dynamische öffentliche IP (Dynamic IP), was für ein statisches Site-to-Site VPN nicht geeignet ist.
*   **Entscheidung:** Anstatt ein komplexes DDNS-Setup zu erzwingen, wurde die Architektur angepasst. Der Fokus liegt nun auf **Hybrid Identity (Entra Connect)** und Cloud-Services, die keine permanente VPN-Verbindung erfordern.
