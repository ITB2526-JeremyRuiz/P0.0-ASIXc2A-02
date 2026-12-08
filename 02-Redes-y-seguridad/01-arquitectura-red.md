# Arquitectura de Red Centralizada, Reglas Persistentes y Evolución desde `R-NCC`

Este documento especifica la topología de red desplegada sobre **Proxmox VE (`pvexx`)** en **IsardVDI**, explica la migración técnica desde el contenedor router inicial **`R-NCC`** hacia el hipervisor, describe la estructura de cada nodo de la infraestructura y detalla la configuración persistente de interfaces, cortafuegos (`iptables`), DNS y DHCP (`dnsmasq`).

**Índice**

0. [Contexto del entorno y decisiones de diseño](#0-contexto-del-entorno-y-decisiones-de-diseño)
1. [Evolución arquitectónica: del router `R-NCC` al enrutamiento en Proxmox](#1-evolución-arquitectónica-del-router-r-ncc-al-enrutamiento-en-proxmox)
2. [Diagrama de topología consolidada](#2-diagrama-de-topología-consolidada)
3. [Configuración persistente en Proxmox VE (`pvexx`)](#3-configuración-persistente-en-proxmox-ve-pvexx)
4. [Configuración de red de los nodos internos (Netplan)](#4-configuración-de-red-de-los-nodos-internos-netplan)
5. [Estructura y servicios de cada nodo](#5-estructura-y-servicios-de-cada-nodo)

---

## 0. Contexto del entorno y decisiones de diseño

### 0.1. Entorno de despliegue (virtualización anidada)

La infraestructura no se ejecuta sobre hardware físico, sino sobre **IsardVDI**, que ofrece una máquina virtual con tres interfaces de red. Dentro de esa máquina se instala **Proxmox VE (`pvexx`)**, que a su vez aloja los contenedores LXC y Docker del proyecto en un esquema de **virtualización anidada**:

```mermaid
flowchart TB
    subgraph ISARD["IsardVDI (virtualizador de la plataforma)"]
        subgraph PVE["Proxmox VE - pvexx (rol de router R-NCC + hipervisor)"]
            subgraph DMZ["DMZ · vmbr1 · 10.10.10.0/24"]
                W["WEB-NCC (CT 105)<br/>10.10.10.20"]
                F["Servidor-FTP (CT 104)<br/>10.10.10.40"]
            end
            subgraph INTRA["Intranet · vmbr1:0 · 10.10.20.0/24"]
                B["B-NCC (CT 106)<br/>10.10.20.10"]
                L["LDAP-NCC (CT 103)<br/>10.10.20.30"]
            end
        end
        CLI["Clientes CLI-LINUX / CLI-WIN<br/>vmbr2 · 192.168.2.0/24"]
    end
    NET(("Internet")) --- PVE
    VPN(("Cliente VPN")) --- PVE
    PVE --- CLI
