# Proyecto Intermodular P0.0 — Infraestructura Multicapa y Portal Educación Barcelona (`educacion.local`)

- **Repositorio:** `P0.0-ASIXc2A-02`
- **Autores:** Ivan y Jeremy
- **Ciclo Formativo:** Administración de Sistemas Informáticos en Red y Ciberseguridad (ASIXc — Módulo 0379)
- **Plataforma:** Proxmox VE (`pvexx`) sobre IsardVDI (VXLAN · MTU 1446)

Este repositorio reúne la documentación técnica, de red, de servicios, normativa PRL y de usuario del proyecto **Educación Barcelona**. La infraestructura está segmentada por funciones y seguridad —con hipervisor/router `pvexx`, DMZ, Intranet y red de clientes/VPN— y da soporte al portal web CRUD con autenticación OpenLDAP (`ppolicy`) sobre el catálogo de equipamientos educativos de Barcelona (2.710 registros).

---

## Índice de documentación

### 1. `01-proyecto/` — Estudio, planificación e inventario
- [Análisis y justificación](01-proyecto/01-analisis-y-justificacion.md) — Objetivos, justificación y tecnologías.
- [Planificación e inventario](01-proyecto/02-planificacion-e-inventario.md) — Sprints, ProofHub, Git e inventario de nodos.

### 2. `02-Redes-y-seguridad/` — Arquitectura y contingencia
- [Arquitectura de red](02-Redes-y-seguridad/01-arquitectura-red.md) — Topología, router en Proxmox, interfaces, `iptables`, DNS/DHCP y Netplan.
- [Contingencia y pruebas](02-Redes-y-seguridad/02-Contigencia-y-pruebas.md) — Copias de seguridad, recuperación, criterios y pruebas de validación.

### 3. `03-servicios/` — Servicios desplegados
- [Servidor web](03-servicios/01-configuracion-servidor-web.md) — Nginx, PHP-FPM, portal CRUD y seguridad.
- [Servidor FTP](03-servicios/02-configuracion-servidor-ftp.md) — Servicio FTP (`Servidor-FTP`), modo pasivo y persistencia.
- [LDAP](03-servicios/03-configuracion-ldap.md) — OpenLDAP, dominio `dc=educacion,dc=local`, política `ppolicy`, LAM e integración web.
- [SSH](03-servicios/04-configuracion-ssh.md) — Acceso remoto y configuración SSH.
- [Base de datos](03-servicios/05-configuracion-servidor-BBDD.md) — MySQL 8.0, Docker y carga del catálogo.
- [HTTPS/TLS](03-servicios/06-configuracion-https-tls.md) — Certificado TLS, redirección HTTP→HTTPS y acceso por VPN.
- [Monitorización Uptime Kuma](03-servicios/07-monitorizacion-uptime-kuma.md) — Monitores, proxy inverso y página de estado.
- [Geolocalización](03-servicios/08-geolocalizacion-mapa-web.md) — Leaflet, OpenStreetMap y coordenadas del CRUD.

### 4. `04-manuales/` — Manual de usuario
- [Manual de cliente](04-manuales/01-manual-cliente.md) — Conexión LAN/VPN, portal web, acceso FTP y resolución de incidencias.

### 5. `05-Normativa-PRL/` — Prevención de Riesgos Laborales
- [PRL de oficina y puesto de trabajo](05-Normativa-PRL/01-PRL.md) — Ergonomía, iluminación, orden/cableado y evidencias en puesto de trabajo.
- [Riesgos técnicos de la infraestructura](05-Normativa-PRL/02-riesgos-tecnicos-infraestructura.md) — Medidas preventivas operativas y técnicas sobre nodos, red y servicios.

---

## Direccionamiento de referencia

| Nodo / Servicio | Función | Segmento | Dirección IP | Puertos / Servicios |
|---|---|---|---|---|
| `pvexx` (Proxmox VE) | Hipervisor, router, NAT, DNS y DHCP (`dnsmasq`) | `vmbr0`, `enp2s0` (MTU 1446), `vmbr1`, `vmbr2` (MTU 1446) | `10.2.169.223/16` (`enp2s0`), `192.168.122.201/22` (`vmbr0`), gateways `10.10.10.1/24`, `10.10.20.1/24` (`vmbr1`) y `192.168.2.1/24` (`vmbr2`) | DNS `53`, DHCP `67`, DNAT web `80`/`443` |
| `Servidor-FTP` (`CT 104`) | Transferencia de archivos | DMZ (`10.10.10.0/24`) | `10.10.10.10/24` | TCP `21`, pasivo `21000–21010` |
| `WEB-NCC` (`CT 105`) | Portal CRUD Nginx / PHP-FPM | DMZ (`10.10.10.0/24`) / `eth0` (`192.168.122.0/22`) | `10.10.10.20/24` (`eth1`), `192.168.122.224/22` (`eth0`) | TCP `80`, `443` |
| `LDAP-NCC` (`CT 103`) | OpenLDAP y LAM | DMZ (`10.10.10.0/24`) / `eth0` (`192.168.120.0/22`) | `10.10.10.30/24` (`eth1`), `192.168.123.1/22` (`eth0`) | TCP `389`, LAM |
| `B-NCC` (`CT 106`) | MySQL 8.0 y Uptime Kuma | Intranet (`10.10.20.0/24`) | `10.10.20.10/24` | TCP `3306`, Kuma `3001` |
| Clientes Linux / Windows | Equipos de prueba y operación | Red de clientes (`192.168.2.0/24`) | DHCP `192.168.2.50–192.168.2.150` | DNS, HTTP/HTTPS, FTP y servicios autorizados |

### Criterios de segmentación y seguridad
- **Aislamiento de base de datos:** El acceso a MySQL (`3306`) en `B-NCC` queda restringido a los orígenes autorizados (principalmente `WEB-NCC`), sin exposición directa a los clientes.
- **Acceso externo por VPN:** La redirección desde la interfaz VPN de `pvexx` se limita a los puertos web (`80`/`443`) hacia `WEB-NCC`.
- **Gestión de secretos y evidencias:** Las credenciales, claves privadas y ficheros sensibles no se publican en el repositorio; las evidencias de pruebas y PRL quedan respaldadas en sus respectivas carpetas.
