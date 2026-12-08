# Análisis de Necesidades, Estudio de Mercado y Justificación Tecnológica

## 1. Planteamiento del Problema y Objetivos

### 1.1. Identificación de la Necesidad
Los departamentos de gestión educativa requieren consultar, filtrar y mantener actualizado el catálogo oficial de equipamientos educativos de la ciudad de Barcelona (**2.710 registros públicos** procedentes del portal *OpenData Ajuntament de Barcelona*). El fichero fuente original se distribuye en formato CSV codificado en **UTF-16 LE con marcas BOM (`\ufeff`)**, lo que provoca corrupción de caracteres (*mojibake*) al importarlo directamente en motores de bases de datos estándar.

Asimismo, la infraestructura debe garantizar:
1. **Segmentación estricta de red** para aislar el servidor de base de datos respecto a los servicios expuestos en la zona desmilitarizada (DMZ).
2. **Autenticación centralizada** con protección activa frente a ataques de fuerza bruta y gestión delegada de bloqueos.
3. **Acceso transparente** tanto para puestos internos mediante asignación dinámica de red como para administradores conectados remotamente sobre la plataforma **IsardVDI**.

### 1.2. Objetivos del Proyecto
- **Objetivo General:** Diseñar, desplegar, automatizar y documentar una arquitectura multicapa de alta disponibilidad sobre Proxmox VE que soporte una aplicación web segura de gestión CRUD y geolocalización de equipamientos educativos.
- **Objetivos Específicos:**
  - Implementar tres zonas de red diferenciadas (DMZ `10.10.10.0/24`, Intranet `10.10.20.0/24` y Red de Clientes `192.168.2.0/24`) con enrutamiento, reglas `DNAT`/`MASQUERADE` y resolución DNS local (`educacion.local`) mediante `dnsmasq`.
  - Desplegar una arquitectura híbrida optimizada combinando servicios nativos de baja latencia (`Nginx`, `PHP 8.3-FPM`, `OpenLDAP`) y servicios contenerizados con **Docker** (`MySQL 8.0`, `vsftpd`, `Uptime Kuma`).
  - Integrar un directorio **OpenLDAP** con el módulo de políticas `ppolicy` y gestión de desbloqueos directamente desde el panel administrativo del portal web.
  - Automatizar la ingesta limpia de datos mediante un pipeline ETL en Python (`generar_sql.py`) asegurando codificación `utf8mb4` de extremo a extremo.

### 1.3. Público Objetivo
- **Personal Técnico y Administrativo (Usuarios Finales):** Consultan centros educativos por distrito, calle o categoría, visualizan su ubicación en el mapa geolocalizado y realizan altas o modificaciones desde estaciones cliente.
- **Administradores de Sistemas (Equipo IT):** Supervisan el hipervisor Proxmox (`pvexx`), gestionan cuentas y desbloqueos en LDAP, monitorizan disponibilidad en Uptime Kuma, administran copias de seguridad (`vzdump` / `mysqldump`) y auditan el tráfico de red.

---

## 2. Estudio de Mercado y Comparativa de Tecnologías

Para seleccionar la pila tecnológica óptima dentro de un entorno virtualizado anidado con recursos de CPU y memoria acotados (IsardVDI con encapsulación VXLAN), se realizó un análisis comparativo de las principales alternativas disponibles en el mercado:

### 2.1. Plataforma de Virtualización (Hipervisor)

| Criterio de Evaluación | Proxmox VE (Solución Elegida) | VMware ESXi (Broadcom) | VirtualBox / KVM puro |
| :--- | :--- | :--- | :--- |
| **Modelo de Licencia y Coste** | Software Libre (**AGPLv3**). Acceso completo a funcionalidades empresariales sin coste de licencia. | Propietario. Tras su adquisición por Broadcom, el licenciamiento por suscripción resulta costoso y la versión gratuita carece de APIs de respaldo. | Gratuito (GPL/PUEL), pero KVM puro carece de interfaz web centralizada nativa y VirtualBox no está orientado a servidores. |
| **Arquitectura de Virtualización** | **Híbrida (KVM + LXC):** Permite ejecutar máquinas virtuales completas y contenedores Linux ultracompactos sobre el mismo kernel. | **Monolítica (solo VMs):** Cada servicio requiere su propio sistema operativo completo y reserva dedicada de RAM. | **Solo VMs** en VirtualBox; gestión manual por CLI/libvirt en KVM puro. |
| **Flexibilidad de Red en IsardVDI** | Basado en Debian GNU/Linux: soporta puentes Linux (`vmbr`), ajuste fino de `MTU`, `iptables` y servicios de red directamente en el host. | Switches virtuales (`vSwitch`) cerrados; requiere desplegar vCenter para funcionalidades avanzadas de red. | Limitado en VirtualBox para enrutamiento complejo inter-subred y control granular de cortafuegos. |
| **Copias de Seguridad y Snapshots** | Integrados de forma nativa (`vzdump`, snapshots instantáneos comprimidos con `zstd` y restauración rápida). | Requiere soluciones de terceros (como Veeam Backup) mediante licencias de pago. | Snapshots manuales básicos sin programación centralizada. |

**Conclusión y Justificación de Proxmox VE:**
La elección de **Proxmox VE (`pvexx`)** resulta determinante por dos factores técnicos:
1. **Eficiencia de recursos mediante LXC:** Al desplegar `LDAP-NCC`, `Servidor-FTP`, `WEB-NCC` y `B-NCC` como contenedores LXC en lugar de máquinas virtuales completas, el consumo global de memoria RAM se reduce en más de un 65 %, manteniendo tiempos de arranque y restauración muy reducidos (`14,674 s` en recuperación completa).
2. **Resolución de restricciones de capa 2 en IsardVDI:** Gracias a su base Debian, Proxmox pudo asumir directamente las funciones de enrutamiento, cortafuegos (`iptables` con `DNAT`/`MASQUERADE`) y caché DNS (`dnsmasq`), evitando bloqueos de capa 2 en la red virtualizada.

---

### 2.2. Contenerización frente a Ejecución Nativa en LXC

| Criterio | Arquitectura Híbrida LXC + Docker (Elegida) | Instalación 100 % Nativa en SO | Kubernetes (K8s / K3s) |
| :--- | :--- | :--- | :--- |
| **Aislamiento y Rendimiento** | Óptimo: `Nginx` y `PHP 8.3-FPM` corren nativos en LXC (`7,93 ms` de latencia), mientras `MySQL 8.0`, `vsftpd` y `Uptime Kuma` se encapsulan en Docker. | Bajo: conflictos potenciales entre puertos y dependencias (como la colisión detectada entre `vsftpd` nativo y contenedorizado). | Muy alto, diseñado para clústeres multi-nodo de gran escala. |
| **Automatización e Idempotencia** | Completa mediante ficheros declarativos (`docker-compose.yml` y `Dockerfile`) y scripts ETL reproducibles. | Requiere scripts imperativos complejos y difíciles de revertir. | Sobredimensionado para una infraestructura de nodo único en laboratorio/pyme. |

---

### 2.3. Directorio de Identidades, Monitorización y Base de Datos

- **OpenLDAP frente a Active Directory / FreeIPA:** **OpenLDAP** ofrece un consumo mínimo de memoria (inferior a 50 MB), integración directa con PHP mediante `php-ldap` y soporte nativo del *overlay* `ppolicy` (`pwdMaxFailure: 3`, `pwdLockoutDuration: 900`) para el bloqueo automático de cuentas por intentos fallidos, gestionado directamente desde la interfaz administrativa del portal web.
- **MySQL 8.0 frente a PostgreSQL / MariaDB:** **MySQL 8.0** garantiza compatibilidad nativa con `utf8mb4` para almacenar caracteres catalanes y castellanos sin pérdida, integración nativa con `mysqli` (consultas preparadas) e inicialización automática de esquemas mediante `/docker-entrypoint-initdb.d/`.
- **Uptime Kuma frente a Nagios / Zabbix:** **Uptime Kuma** proporciona monitorización ligera en contenedor Docker con sondeos activos TCP/HTTPS cada 60 segundos, cálculo de disponibilidad histórica y tiempos de respuesta en tiempo real sin la complejidad de despliegue de agentes pesados.
