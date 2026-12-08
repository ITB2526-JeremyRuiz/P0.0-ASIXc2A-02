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
                F["Servidor-FTP (CT 104)<br/>10.10.10.10"]
            end
            subgraph INTRA["Intranet · vmbr1:0 · 10.10.20.0/24"]
                B["B-NCC (CT 106)<br/>10.10.20.10"]
                L["LDAP-NCC (CT 103)<br/>10.10.10.30"]
            end
        end
        CLI["Clientes CLI-LINUX / CLI-WIN<br/>vmbr2 · 192.168.2.0/24"]
    end
    NET(("Internet")) --- PVE
    VPN(("Cliente VPN")) --- PVE
    PVE --- CLI
```

### 0.2. Interfaces de red de la máquina IsardVDI

| Interfaz | Puente Proxmox | Función | Requisito del diseño |
| :--- | :--- | :--- | :--- |
| `enp1s0` | `vmbr0` | Salida a Internet (DHCP de IsardVDI) | Red NAT |
| `enp2s0` | — (IP propia, MTU 1446) | Acceso externo / VPN y redirección de puertos 80/443 hacia `WEB-NCC` | Acceso externo |
| `enp3s0` | `vmbr2` | Red local interna de clientes (`192.168.2.0/24`) | Red de clientes |

Las redes **DMZ** (`vmbr1`, `10.10.10.0/24`) e **Intranet** (`vmbr1:0`, `10.10.20.0/24`) son redes internas virtuales gestionadas por Proxmox y no requieren interfaz física dedicada.

### 0.3. Decisión: el router `R-NCC` se implementa en el propio Proxmox

| Aspecto | Detalle técnico |
| :--- | :--- |
| **Requisito** | Disponer de un router `R-NCC` interconectando las redes DMZ, Intranet, Clientes y salida NAT. |
| **Primer diseño** | Contenedor LXC dedicado (`R-NCC`) con tres interfaces virtuales, NAT (`iptables`) y `dnsmasq`. |
| **Problema detectado** | Los clientes conectan a través de la red privada de IsardVDI (`enp3s0`). El conmutador virtual de IsardVDI aplica filtrado de seguridad de capa 2 (*Anti-MAC Spoofing*) y descarta tramas con MAC distinta a la registrada para `enp3s0`, bloqueando los paquetes `DHCP OFFER` emitidos desde un LXC. |
| **Decisión** | Trasladar el enrutamiento IPv4, reglas `NAT/DNAT`, `dnsmasq` (DNS y DHCP) y el ajuste `TCPMSS` directamente al hipervisor **`pvexx`**, garantizando que todo el tráfico saliente hacia clientes emplee la MAC autorizada. |
| **Consecuencia** | `R-NCC` pasa a ser un **rol lógico** asumido por `pvexx`, liberando recursos y simplificando la topología. |

### 0.4. Limitación: MTU 1446 por encapsulación VXLAN

IsardVDI encapsula el tráfico virtual en VXLAN, lo que reduce el MTU efectivo a **1446 bytes**. Se ha configurado `mtu 1446` en `enp2s0`, `enp3s0` y `vmbr2`, aplicando además la regla `TCPMSS --clamp-mss-to-pmtu` en la cadena `FORWARD` para evitar fragmentación en conexiones HTTPS/TLS.

### 0.5. Resolución de nombres del router

Al desempeñar `pvexx` el rol de router central, el servicio DNS (`dnsmasq`) resuelve sus identificadores (`r-ncc` y `r`) hacia las puertas de enlace de cada subred:

```ini
host-record=r-ncc,r,10.10.10.1,10.10.20.1,192.168.2.1
```

---

## 1. Evolución Arquitectónica: Del Router `R-NCC` al Enrutamiento en Proxmox

### 1.1. Diseño Inicial de 3 Patas (`R-NCC`)

En la primera iteración del proyecto se desplegó un contenedor LXC dedicado como router de borde (`R-NCC`) con tres interfaces (`vmbr0` para WAN, `vmbr1` para DMZ y `vmbr2` para Intranet), ejecutando Netplan, enmascaramiento NAT y `dnsmasq`.

### 1.2. Limitación Técnica Detectada en IsardVDI (*Anti-MAC Spoofing* y VXLAN)

Al validar el aprovisionamiento DHCP hacia las estaciones cliente conectadas en `enp3s0`, se identificaron dos restricciones propias de la plataforma IsardVDI:

1. **Filtro de Seguridad de Capa 2 (*Anti-MAC Spoofing*):** El switch virtual de IsardVDI vincula el puerto virtual a la dirección MAC original de `enp3s0`. Cualquier trama Ethernet saliente originada desde la MAC virtual de un contenedor LXC en modo puente es descartada, impidiendo la entrega de concesiones DHCP.
2. **Encapsulación VXLAN (`MTU 1446`):** La sobrecarga de cabeceras VXLAN reduce el tamaño máximo de trama útil a 1446 bytes, provocando bloqueos en sesiones TLS si no se ajusta dinámicamente el MSS de TCP.

### 1.3. Solución Arquitectónica Adoptada

Se retiró el router contenedorizado independiente y se centralizaron las funciones de **enrutamiento IPv4, cortafuegos (`iptables`), ajuste `TCPMSS` y servidor DNS/DHCP (`dnsmasq`)** directamente en **Proxmox VE (`pvexx`)**. De este modo, todo el tráfico hacia `vmbr2` sale con la MAC autorizada de `enp3s0`, resolviendo el bloqueo de capa 2.

---

## 2. Diagrama de Topología Consolidada

```text
                       [ Internet / IsardVDI WAN ]
                                    │
                             enp1s0 / vmbr0 (DHCP)
                                    │
   [ Cliente VPN ] ──► enp2s0 (MTU 1446)
                         │  (DNAT TCP 80/443 -> 10.10.10.20)
                         ▼
              ┌─────────────────────────────────────┐
              │       PROXMOX VE (pvexx)            │
              │  Router · Gateway · NAT · dnsmasq   │
              └───┬──────────────┬──────────────┬───┘
                  │              │              │
       vmbr1 (10.10.10.1)   vmbr1:0 (10.10.20.1)   vmbr2 + enp3s0 (192.168.2.1)
       Zona DMZ             Zona Intranet          Red Clientes Locales (DHCP)
         │                    │                      │
         ├──► 10.10.10.20     ├──► 10.10.20.10       └──► 192.168.2.50 - .150
         │    WEB-NCC (Web)   │    B-NCC (BBDD/Kuma)      CLI-LINUX / CLI-WIN
         └──► 10.10.10.10     └──► 10.10.10.30
              Servidor-FTP         LDAP-NCC (LDAP)
```

---

## 3. Configuración Persistente en Proxmox VE (`pvexx`)

### 3.1. Reenvío de Paquetes en el Kernel (`/etc/sysctl.conf`)

```ini
net.ipv4.ip_forward=1
```

### 3.2. Interfaces, Puentes y Reglas `iptables` (`/etc/network/interfaces`)

Se utilizan directivas `post-up` y `post-down` para asegurar la persistencia tras reinicios y evitar duplicidad de reglas al recargar la red con `ifreload -a`:

```bash
auto lo
iface lo inet loopback

iface enp1s0 inet manual

# 1. Salida a Internet (IsardVDI WAN)
auto vmbr0
iface vmbr0 inet dhcp
	bridge-ports enp1s0
	bridge-stp off
	bridge-fd 0

# 2. Interfaz VPN / Acceso Externo (IsardVDI) - DNAT hacia WEB-NCC
auto enp2s0
iface enp2s0 inet dhcp
	mtu 1446
	post-up sysctl -w net.ipv4.ip_forward=1
	post-up iptables -t nat -A PREROUTING -i enp2s0 -p tcp --dport 80 -j DNAT --to-destination 10.10.10.20:80
	post-up iptables -t nat -A PREROUTING -i enp2s0 -p tcp --dport 443 -j DNAT --to-destination 10.10.10.20:443
	post-up iptables -I FORWARD 1 -i enp2s0 -o vmbr1 -j ACCEPT
	post-up iptables -I FORWARD 1 -i vmbr1 -o enp2s0 -m state --state RELATED,ESTABLISHED -j ACCEPT
	post-up iptables -I FORWARD 1 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
	post-down iptables -t nat -D PREROUTING -i enp2s0 -p tcp --dport 80 -j DNAT --to-destination 10.10.10.20:80
	post-down iptables -t nat -D PREROUTING -i enp2s0 -p tcp --dport 443 -j DNAT --to-destination 10.10.10.20:443
	post-down iptables -D FORWARD -i enp2s0 -o vmbr1 -j ACCEPT
	post-down iptables -D FORWARD -i vmbr1 -o enp2s0 -m state --state RELATED,ESTABLISHED -j ACCEPT
	post-down iptables -D FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu

iface enp3s0 inet manual
	mtu 1446

# 3. Zona DMZ - Servidores Expuestos (WEB-NCC, Servidor-FTP)
auto vmbr1
iface vmbr1 inet static
	address 10.10.10.1/24
	bridge-ports none
	bridge-stp off
	bridge-fd 0
	post-up iptables -A FORWARD -i vmbr1 -o vmbr1 -j ACCEPT
	post-up iptables -t nat -A POSTROUTING -o vmbr1 -j MASQUERADE
	post-down iptables -D FORWARD -i vmbr1 -o vmbr1 -j ACCEPT
	post-down iptables -t nat -D POSTROUTING -o vmbr1 -j MASQUERADE

# 3.1. Zona Intranet - Servicios Críticos Internos (B-NCC, LDAP-NCC)
auto vmbr1:0
iface vmbr1:0 inet static
	address 10.10.20.1/24

# 4. Red Clientes Locales (Conectada a enp3s0 - Pasarela 192.168.2.1)
auto vmbr2
iface vmbr2 inet static
	address 192.168.2.1/24
	bridge-ports enp3s0
	bridge-stp off
	bridge-fd 0
	mtu 1446
	post-up iptables -t nat -A POSTROUTING -o vmbr2 -j MASQUERADE
	post-up iptables -t nat -A POSTROUTING -o vmbr0 -j MASQUERADE
	post-down iptables -t nat -D POSTROUTING -o vmbr2 -j MASQUERADE
	post-down iptables -t nat -D POSTROUTING -o vmbr0 -j MASQUERADE

source /etc/network/interfaces.d/*
```

### 3.3. Servidor DNS y DHCP (`/etc/dnsmasq.conf`)

El demonio `dnsmasq` escucha en `enp2s0`, `vmbr2` y `vmbr1`, resuelve localmente el dominio `educacion.local` y los nombres de todos los nodos, y entrega concesiones DHCP en `vmbr2` inyectando exclusivamente la ruta estática hacia la DMZ (`10.10.10.0/24`) mediante la **Opción DHCP 121**, manteniendo la Intranet (`10.10.20.0/24`) aislada del acceso directo de clientes:

```ini
interface=enp2s0
interface=vmbr2
interface=vmbr1

domain-needed
bogus-priv
no-resolv
no-poll

# Reenviadores DNS externos para navegación a Internet
server=1.1.1.1
server=8.8.8.8

# Dominio local autoritativo
domain=educacion.local
local=/educacion.local/
expand-hosts

# Resolución DNS interna
address=/educacion.local/10.10.10.20
address=/www.educacion.local/10.10.10.20
address=/web-ncc/10.10.10.20
address=/w-ncc/10.10.10.20
address=/servidor-ftp/10.10.10.10
address=/f-ncc/10.10.10.10
address=/b-ncc/10.10.20.10
address=/ldap-ncc/10.10.10.30

# Router (rol R-NCC, implementado en pvexx): nombres R-NCC y R
host-record=r-ncc,r,10.10.10.1,10.10.20.1,192.168.2.1
addn-hosts=/etc/hosts

cache-size=1000
log-queries
log-facility=/var/log/dnsmasq.log
except-interface=lo

# Rango DHCP para clientes en vmbr2 + inyección de ruta estática hacia DMZ (Opción 121)
dhcp-range=interface:vmbr2,192.168.2.50,192.168.2.150,255.255.255.0,12h
dhcp-option=option:router,192.168.2.1
dhcp-option=option:dns-server,192.168.2.1
dhcp-option=option:domain-name,"educacion.local"
dhcp-option=121,10.10.10.0/24,192.168.2.1
```

---

## 4. Configuración de Red de los Nodos Internos (Netplan)

### 4.1. Servidor Web (`WEB-NCC` — `10.10.10.20`)

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
    eth1:
      addresses:
        - 10.10.10.20/24
      routes:
        - to: 10.10.20.0/24
          via: 10.10.10.1
        - to: 192.168.2.0/24
          via: 10.10.10.1
```

### 4.2. Servidor FTP (`Servidor-FTP` — `10.10.10.10`)

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
    eth1:
      addresses:
        - 10.10.10.10/24
      routes:
        - to: 10.10.20.0/24
          via: 10.10.10.1
        - to: 192.168.2.0/24
          via: 10.10.10.1
```

### 4.3. Servidor de Base de Datos y Monitorización (`B-NCC` — `10.10.20.10`)

```yaml
network:
  version: 2
  ethernets:
    net0:
      dhcp4: true
    net1:
      dhcp4: no
      addresses:
        - 10.10.20.10/24
      routes:
        - to: default
          via: 10.10.20.1
      nameservers:
        addresses:
          - 10.10.20.1
```

### 4.4. Servidor de Directorio (`LDAP-NCC` — `10.10.10.30`)

```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 10.10.10.30/24
      routes:
        - to: default
          via: 10.10.20.1
      nameservers:
        addresses:
          - 10.10.20.1
```

### 4.5. Cliente Linux (`CLI-LINUX` — DHCP en `vmbr2`)

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: true
      mtu: 1446
      dhcp4-overrides:
        use-routes: true
        use-dns: true
```

---

## 5. Estructura y Servicios de cada Nodo

### 5.1. Resumen de la Infraestructura

| ID | Hostname | Tipo | Sistema Operativo | IP | Red / Puente | Servicios | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Host** | `pvexx` | VM en IsardVDI (Proxmox VE) | Debian GNU/Linux | `10.10.10.1`, `10.10.20.1`, `192.168.2.1` | `vmbr0`, `vmbr1`, `vmbr1:0`, `vmbr2` | Router, NAT/DNAT, DNS y DHCP (`dnsmasq`), KVM/LXC | Activo |
| **CT 103** | `LDAP-NCC` | LXC Nativo | Ubuntu Server | `10.10.10.30/24` | Intranet (`vmbr1:0`) | OpenLDAP (`slapd` + `ppolicy`) | Activo |
| **CT 104** | `Servidor-FTP` | LXC + Docker | Ubuntu Server | `10.10.10.10/24` | DMZ (`vmbr1`) | vsftpd (`fauria/vsftpd` - `ftp_bcn`) | Activo |
| **CT 105** | `WEB-NCC` | LXC Nativo | Ubuntu Server | `10.10.10.20/24` | DMZ (`vmbr1`) | Nginx `1.24.0` + PHP `8.3-FPM` | Activo |
| **CT 106** | `B-NCC` | LXC + Docker Compose | Ubuntu Server | `10.10.20.10/24` | Intranet (`vmbr1:0`) | MySQL `8.0` (`mysql_bcn_db`) + `Uptime Kuma` | Activo |
| **CT 102** | `CLI-LINUX` | VM / LXC | Ubuntu Desktop/Server | `192.168.2.50`–`.150` (DHCP) | Clientes (`vmbr2`) | Estación cliente de pruebas | Activo |

### 5.2. Fichas Técnicas por Nodo

#### `pvexx` — Hipervisor y Router Central (Rol `R-NCC`)
- **Función:** Hipervisor Proxmox VE y enrutador central de la arquitectura. Implementa el rol lógico de `R-NCC`.
- **Servicios:** Enrutamiento IPv4, NAT/DNAT (`iptables`), ajuste `TCPMSS`, DNS y DHCP (`dnsmasq`) con Opción 121.
- **Persistencia:** `/etc/network/interfaces` (`post-up`/`post-down`), `/etc/sysctl.conf` y `/etc/dnsmasq.conf`.
- **Documentación relacionada:** `02-Redes-y-seguridad/02-Contigencia-y-pruebas.md` (copias `vzdump` y validación de red).

#### `LDAP-NCC` — Servidor de Directorio (CT 103)
- **Función:** Autenticación centralizada de usuarios y aplicación de políticas de seguridad de contraseñas.
- **Software:** OpenLDAP (`slapd`) con base `dc=educacion,dc=local` y *overlay* `ppolicy` (`pwdMaxFailure: 3`, `pwdLockoutDuration: 900`).
- **Puerto:** TCP `389` (LDAP), accesible desde `WEB-NCC` y monitorizado por `Uptime Kuma`.
- **Red:** `10.10.10.30/24` en zona Intranet (`vmbr1:0`).
- **Documentación:** `03-servicios/03-configuracion-ldap.md`.

#### `Servidor-FTP` — Servidor de Transferencia de Archivos (CT 104)
- **Función:** Transferencia segura de ficheros en la DMZ y acceso autorizado hacia la base de datos.
- **Despliegue:** Contenedor Docker `ftp_bcn` (imagen `fauria/vsftpd`), con el servicio nativo `vsftpd` deshabilitado para evitar conflictos de puerto.
- **Puertos:** TCP `21` (control) y TCP `21000-21010` (modo pasivo acotado).
- **Red:** `10.10.10.10/24` en zona DMZ (`vmbr1`).
- **Documentación:** `03-servicios/02-configuracion-servidor-ftp.md`.

#### `WEB-NCC` — Servidor Web y Portal CRUD (CT 105)
- **Función:** Portal web institucional `[https://educacion.local](https://educacion.local)` sobre el catálogo de 2.710 equipamientos educativos, mapa de geolocalización y panel administrativo de desbloqueo LDAP.
- **Software:** Nginx `1.24.0`, PHP `8.3-FPM`, `php-ldap` y `php-mysql`, con redirección forzada HTTP `301` hacia HTTPS.
- **Puertos:** TCP `80` y `443` (destino del `DNAT` desde `enp2s0`).
- **Red:** `10.10.10.20/24` en zona DMZ (`vmbr1`).
- **Documentación:** `03-servicios/01-configuracion-servidor-web.md`.

#### `B-NCC` — Base de Datos y Monitorización (CT 106)
- **Función:** Almacenamiento persistente del catálogo educativo en la base de datos `bcn_educacio` y supervisión centralizada de disponibilidad.
- **Despliegue:** Docker Compose con los contenedores `mysql_bcn_db` (`mysql:8.0`) y `uptime-kuma` (`louislam/uptime-kuma:2`).
- **Puertos:** TCP `3306` (MySQL, aislado en Intranet) y TCP `3001` (panel web de Uptime Kuma).
- **Red:** `10.10.20.10/24` en zona Intranet (`vmbr1:0`).
- **Documentación:** `03-servicios/05-configuracion-servidor-BBDD.md` y `03-servicios/07-monitorizacion-uptime-kuma.md`.

### 5.3. Matriz de Flujos de Tráfico y Aislamiento

La política de enrutamiento y cortafuegos garantiza que la subred Intranet (`10.10.20.0/24`) permanezca inaccesible de forma directa desde los clientes externos, permitiendo únicamente las conexiones originadas desde los servidores autorizados de la DMZ:

| Origen | Destino | Puerto / Protocolo | Mecanismo y Estado |
| :--- | :--- | :--- | :--- |
| Clientes (`192.168.2.0/24`) | DMZ (`10.10.10.0/24`) | TCP `80`, `443`, `21` | **Permitido:** Ruta estática inyectada por DHCP (Opción 121) vía `192.168.2.1`. |
| Clientes (`192.168.2.0/24`) | Intranet (`10.10.20.0/24`) | TCP `3306`, `22` | **Bloqueado:** Sin ruta directa hacia Intranet (`Connection timed out` verificado). |
| Acceso Externo / VPN (`enp2s0`) | `WEB-NCC` (`10.10.10.20`) | TCP `80`, `443` | **Permitido:** Redirección `DNAT` en `PREROUTING` con ajuste `TCPMSS`. |
| `WEB-NCC` (`10.10.10.20`) | `B-NCC` (`10.10.20.10`) / `LDAP-NCC` (`10.10.10.30`) | TCP `3306` / `389` | **Permitido:** Enrutamiento inter-VLAN/puente interno a través de `pvexx`. |
| `Servidor-FTP` (`10.10.10.10`) | `B-NCC` (`10.10.20.10`) | TCP `3306` | **Permitido:** Enrutamiento interno autorizado hacia MySQL. |
| Todos los nodos | Internet | Todo | **Permitido:** Traducción de salida `MASQUERADE` en `vmbr0`. |
