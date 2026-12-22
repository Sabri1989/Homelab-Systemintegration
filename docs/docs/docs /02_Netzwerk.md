
# Netzwerkarchitektur & Topologie

Das Netzwerk ist in zwei Hauptbereiche unterteilt: Das WAN (externe Verbindung) und das interne LAN (Lab-Umgebung).

## Topologie-Diagramm
Das folgende Diagramm wird direkt von GitHub (via Mermaid) gerendert und zeigt den Aufbau der Bridges und VMs:

```mermaid
graph TD
    Internet((Internet)) -->|WAN| Router[Heimrouter / FRITZ!Box]
    Router -->|192.168.178.x| Mac[Mac Management Host]
    Router -->|192.168.178.x| ProxmoxWAN[Proxmox - vmbr0]
    
    subgraph Proxmox VE Host
        ProxmoxWAN
        ProxmoxLAN[Proxmox - vmbr1 <br> 192.168.16.2]
        ProxmoxWAN --- ProxmoxLAN
    end

    ProxmoxLAN -->|WAN Interface 192.168.16.1| pfSense[pfSense Firewall VM]
    
    subgraph Internes LAN - 192.168.16.0/24
        pfSense -->|LAN Interface| Switch[Virtueller Switch]
        Switch --> WinServer[Windows Server 2022 <br> DC & DNS <br> 192.168.16.10]
        Switch --> LinuxServer[Ubuntu Server / Docker <br> Zammad / Grafana]
    end
