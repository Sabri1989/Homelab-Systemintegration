# Implementierung & Setup-Schritte

Dieses Dokument beschreibt die wichtigsten Schritte, die zum Aufbau der Infrastruktur durchgeführt wurden.

## 1. Virtualisierung (Proxmox VE)
*   Installation von Proxmox VE auf dem Bare-Metal-Server.
*   Konfiguration der Linux Bridges: `vmbr0` (WAN / Heimnetz) und `vmbr1` (Internes LAN ohne physischen Port).
*   Zuweisung einer Management-IP (`192.168.16.2/24`) für den Host auf der internen Bridge.

## 2. Firewall & Netzwerk (pfSense)
*   Erstellung einer VM mit **e1000** Netzwerkkarten und **IDE** Festplatte für maximale FreeBSD-Kompatibilität.
*   Zuweisung von WAN (`em0`) und LAN (`em1`) Interfaces.
*   Konfiguration des LAN-IP-Bereichs (`192.168.16.1/24`) und Aktivierung des DHCP-Servers.
*   Einrichtung von Firewall-Regeln zur Isolierung des Lab-Netzes.

## 3. Identity & Access Management (Windows Server 2022)
*   Installation der Rollen: **Active Directory Domain Services (AD DS)**, **DNS** und **DHCP**.
*   Promotion des Servers zum Domain Controller (Neue Gesamtstruktur: `Neuss.local`).
*   Konfiguration von **DNS-Forwardern** (8.8.8.8) für den Internetzugriff der Clients.
*   Anlegen von Organizational Units (OUs), Benutzern und Sicherheitsgruppen.
*   Implementierung von Gruppenrichtlinien (GPOs) für Passwortrichtlinien und LAPS.

## 4. Container & Linux (Ubuntu Server)
*   Installation von Ubuntu Server und Docker Engine.
*   Bereitstellung von Diensten über Docker Compose:
    *   **Zammad:** ITSM / Helpdesk.
    *   **Prometheus & Grafana:** Monitoring der Systeme.
    *   **Node Exporter & Windows Exporter:** Sammeln von Metriken.

## 5. Hybrid Identity (Microsoft Entra ID)
*   Installation von **Microsoft Entra Connect Sync** auf dem Domain Controller.
*   Konfiguration der **Password Hash Synchronization** zur Synchronisation lokaler AD-Benutzer in die Microsoft Cloud.
*   Einrichtung von **Conditional Access** und **MFA** (Multi-Faktor-Authentifizierung) im Azure Portal.
