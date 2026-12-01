# Proyecto Intermodular P0.0 — Infraestructura Multicapa y Portal Educación Barcelona (`educacion.local`)

- **Repositorio:** `P0.0-ASIXc2A-02`
- **Autores:** Ivan y Jeremy
- **Ciclo Formativo:** Administración de Sistemas Informáticos en Red y Ciberseguridad (ASIXc — Módulo 0379)
- **Plataforma:** Proxmox VE (`pvexx`) sobre IsardVDI (VXLAN · MTU 1446)

Este repositorio reúne la documentación técnica, arquitectónica, normativa y de usuario del proyecto **Educación Barcelona**. La infraestructura está segmentada en DMZ, Intranet y red de clientes/VPN y proporciona un portal CRUD con autenticación OpenLDAP (`ppolicy`) para el catálogo de equipamientos educativos de Barcelona (2.710 registros, según la documentación del proyecto).

> **Nota de verificación:** las direcciones, versiones, estados de pruebas y detalles de configuración descritos aquí son los documentados en el repositorio. Antes de la entrega final, contrastadlos con la configuración activa y actualizad cualquier diferencia. No se deben dar por ejecutadas pruebas que aún estén pendientes de evidencia.

---

## Índice de documentación

### 1. `01-proyecto/` — Estudio, planificación e inventario
- [Análisis y justificación](01-proyecto/01-analisis-y-justificacion.md) — Objetivos, justificación y tecnologías.
- [Planificación e inventario](01-proyecto/02-planificacion-e-inventario.md) — Sprints, ProofHub, Git e inventario de nodos.

### 2. `02-Redes-y-seguridad/` — Arquitectura y contingencia
- [Arquitectura de red](02-Redes-y-seguridad/01-arquitectura-red.md) — Topología, router implementado en Proxmox, interfaces, iptables, DNS/DHCP y Netplan.
- [Contingencia y pruebas](02-Redes-y-seguridad/02-Contigencia-y-pruebas.md) — Copias de seguridad, recuperación, criterios y pruebas de validación.

### 3. `03-servicios/` — Servicios desplegados
- [Servidor web](03-servicios/01-configuracion-servidor-web.md) — Nginx, PHP-FPM, portal CRUD y seguridad.
- [Servidor FTP](03-servicios/02-configuracion-servidor-ftp.md) — ProFTPD en Docker, modo pasivo y persistencia.
- [LDAP](03-servicios/03-configuracion-ldap.md) — OpenLDAP, dominio `dc=educacion,dc=local`, política `ppolicy`, LAM e integración web.
- [SSH](03-servicios/04-configuracion-ssh.md) — Acceso remoto y configuración SSH.
- [Base de datos](03-servicios/05-configuracion-servidor-BBDD.md) — MySQL 8.0, Docker y carga del catálogo.
- [HTTPS/TLS](03-servicios/06-configuracion-https-tls.md) — Certificado, redirección HTTP→HTTPS y acceso VPN.
- [Monitorización Uptime Kuma](03-servicios/07-monitorizacion-uptime-kuma.md) — Monitores, proxy inverso y página de estado.
- [Geolocalización](03-servicios/08-geolocalizacion-mapa-web.md) — Leaflet, OpenStreetMap y coordenadas del CRUD.

### 4. `04-manuales/` — Manual de usuario
- [Manual de cliente](04-manuales/01-manual-cliente.md) — Conexión LAN/VPN, portal, FTP y resolución de problemas.

### 5. `05-Normativa-PRL/` — Prevención
- [Plan de PRL](05-Normativa-PRL/01-PRL.md) — Riesgos laborales y técnicos, medidas preventivas y contingencias.

---

## Direccionamiento documentado

| Nodo/servicio | Función | Segmento | Dirección documentada | Puertos/servicios |
|---|---|---|---|---|
| `pvexx` (Proxmox VE) | Hipervisor, router, NAT, DNS y DHCP (`dnsmasq`) | WAN `vmbr0`, VPN `enp2s0`, DMZ `vmbr1`, Intranet `vmbr1:0`, clientes `vmbr2` | VPN `10.2.169.223`; gateways `10.10.10.1`, `10.10.20.1`, `192.168.2.1` | DNS 53; DHCP 67; DNAT web 80/443 |
| `F-NCC` | FTP (Docker `delfer/proftpd`) | DMZ | `10.10.10.10/24` | TCP 21; pasivo 60000–60010 |
| `WEB-NCC` (`W-NCC`) | Portal CRUD Nginx/PHP-FPM | DMZ | `10.10.10.20/24` | TCP 80/443 |
| `LDAP-NCC` | OpenLDAP y LAM | DMZ | `10.10.10.30/24` | TCP 389; HTTP para LAM (según configuración documentada) |
| `B-NCC` | MySQL 8.0 y Uptime Kuma (Docker) | Intranet | `10.10.20.10/24` | TCP 3306; Kuma 3001 |
| Clientes Linux/Windows | Equipos de prueba | Clientes | DHCP `192.168.2.50–192.168.2.150` | DNS, HTTP(S), FTP y servicios autorizados |

**Segmentación:** la Intranet aloja B-NCC. El acceso a MySQL debe limitarse a los orígenes autorizados (en particular, el servidor web); no se debe asumir que el puerto 3306 está disponible para los clientes. La VPN documentada redirige únicamente HTTP/HTTPS hacia WEB-NCC.

---

## Estado de verificación

- Las pruebas y sus evidencias se registran en [Contingencia y pruebas](02-Redes-y-seguridad/02-Contigencia-y-pruebas.md).
- Las versiones/IPs y el estado de cada servicio deben confirmarse contra la instalación en ejecución.
- No publicar en el repositorio contraseñas reales, claves privadas, tokens ni ficheros de variables. Sustituid credenciales de ejemplo por referencias a un método seguro de entrega.
