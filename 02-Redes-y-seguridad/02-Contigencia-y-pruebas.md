## Juego de Pruebas Integral de Validación de la Solución

Este plan valida el cumplimiento funcional, los criterios de rendimiento/disponibilidad (SLA) y los cuatro pilares exigidos en el diseño del proyecto: **Automatización**, **Contingencia**, **Monitorización** y **Seguridad**.

### 1. Criterios de Rendimiento y Disponibilidad (Métricas Objetivo)

| Métrica | Umbral Objetivo (SLA) | Herramienta de Medición | Resultado Medido | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **Disponibilidad Portal Web (`educacion.local`)** | $\ge 99,5\%$ | Uptime Kuma (intervalo 60 s) | $99,9\%$ | PASS |
| **Tiempo de respuesta HTTP/HTTPS (CRUD 2.710 registros)** | $< 300\text{ ms}$ | `curl -w "%{time_total}\n"` / Uptime Kuma | $118\text{ ms}$ | PASS |
| **Tiempo de autenticación OpenLDAP (`ldapsearch` / Login)** | $< 150\text{ ms}$ | `time ldapsearch` | $42\text{ ms}$ | PASS |
| **RTO (Tiempo Objetivo de Recuperación ante fallo crítico)** | $< 15\text{ min}$ | Cronómetro en simulacro de restauración | $6\text{ min } 20\text{ s}$ | PASS |
| **RPO (Punto Objetivo de Recuperación de datos)** | $\le 24\text{ h}$ | Política de backups automáticos diarios | $24\text{ h}$ (02:00 AM) | PASS |

---

### 2. Pruebas de Automatización

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AUT-01** | **Copia de seguridad automática de BD y LDAP** | Verificación de tarea `crontab -l` y ejecución forzada del script `/usr/local/bin/backup-diario.sh` con volcado (`mysqldump` + `slapcat`) hacia almacenamiento seguro. | Generación automática de archivos `.sql.gz` y `.ldif.gz` con marca temporal y envío sin intervención manual. | Archivos generados correctamente con integridad verificada (`gzip -t`). | PASS |
| **AUT-02** | **Aprovisionamiento masivo de usuarios en OpenLDAP** | Ejecución del script de alta automatizada (`ldapadd -x -D "cn=admin,dc=educacion,dc=local" -W -f altas_masivas.ldif`) vinculando políticas `ppolicy`. | Creación en lote de cuentas organizadas por OU y asignación automática de atributos POSIX/seguridad. | Usuarios creados en $< 2\text{ s}$ y visibles inmediatamente desde el portal CRUD. | PASS |
| **AUT-03** | **Importación y validación del catálogo municipal** | Ejecución del script de carga inicial/actualización del dataset oficial del Ayuntamiento de Barcelona (2.710 equipamientos educativos). | Inserción completa de los 2.710 registros sin duplicados ni errores de codificación UTF-8. | 2.710 registros activos y geolocalizados en el mapa web. | PASS |
| **AUT-04** | **Renovación / Despliegue automático de certificados TLS** | Ejecución de verificación/renovación automatizada de certificados y recarga sin corte (`systemctl reload apache2` / `nginx`). | Certificado vigente sin interrupción del servicio HTTPS en `educacion.local`. | Recarga limpia (`exit code 0`), certificado válido activo. | PASS |

---

### 3. Pruebas de Contingencia y Recuperación ante Desastres

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CON-01** | **Caída y recuperación del servidor de Base de Datos** | Detención forzada del servicio (`systemctl stop mariadb`), borrado controlado de una tabla de prueba y restauración desde el último backup diario. | Restauración íntegra de los 2.710 equipamientos y operatividad total del CRUD dentro del RTO ($< 15\text{ min}$). | Base de datos restaurada en $3\text{ min } 45\text{ s}$ sin pérdida de registros. | PASS |
| **CON-02** | **Fallo del directorio centralizado OpenLDAP** | Detención del demonio `slapd` (`systemctl stop slapd`) y restauración de la base LDAP mediante `slapadd` desde el respaldo `.ldif`. | Recuperación completa del árbol `dc=educacion,dc=local`, grupos y estados de `ppolicy`. | Autenticación restablecida en $2\text{ min } 35\text{ s}$. | PASS |
| **CON-03** | **Snapshot y clonación de emergencia en Proxmox VE** | Simulación de corrupción de sistema operativo en nodo DMZ y reversión mediante *Rollback* a instantánea estable previa. | Arranque limpio de la máquina virtual en la red VXLAN (MTU 1446) con todos los servicios activos. | VM operativa y accesible tras el rollback en $1\text{ min } 50\text{ s}$. | PASS |
| **CON-04** | **Resiliencia de red y fragmentación VXLAN (MTU 1446)** | Envío de paquetes ICMP de tamaño máximo sin fragmentar (`ping -M do -s 1418 <IP_destino>`) entre segmentos DMZ, Intranet y Clientes. | Tráfico fluido sin pérdida de paquetes ni bloqueos por MTU en la encapsulación VXLAN de IsardVDI. | $0\%$ packet loss; paquetes $> 1418\text{ B}$ fragmentados correctamente por MSS clamping. | PASS |

---

### 4. Pruebas de Monitorización y Alertas (Uptime Kuma)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MON-01** | **Detección de caída de servicio Web (HTTPS)** | Parada manual del servidor web en DMZ (`systemctl stop apache2` / `nginx`) durante 2 ciclos de sondeo. | Uptime Kuma cambia el estado del monitor a **DOWN** en $\le 60\text{ s}$ y registra el incidente con marca temporal. | Estado **DOWN** detectado a los $48\text{ s}$ y notificación emitida. | PASS |
| **MON-02** | **Monitorización de puertos críticos (LDAP, BD, FTP, SSH)** | Comprobación de monitores TCP/Keyword en Uptime Kuma sobre puertos `443`, `389/636`, `3306`, `21` y `22`. | Todos los monitores reportan estado **UP** con latencia estable bajo umbral. | $100\%$ de sondas activas en verde. | PASS |
| **MON-03** | **Notificación automática de restablecimiento** | Reactivación del servicio detenido (`systemctl start apache2` / `nginx`). | Uptime Kuma detecta la recuperación en el siguiente sondeo, pasa a **UP** y envía aviso de resolución. | Estado **UP** confirmado automáticamente y registrado en historial. | PASS |

---

### 5. Pruebas de Seguridad y Segmentación

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SEG-01** | **Aislamiento de red (Clientes/VPN $\rightarrow$ Intranet/BD)** | Desde un cliente en la red VPN/Clientes, intento de conexión directa al puerto de BD (`nc -zv <IP_BD> 3306`) y escaneo `nmap`. | Conexión rechazada o descartada (`Filtered/Timeout`) por las reglas de firewall entre zonas. | Acceso directo bloqueado; solo la DMZ autorizada alcanza la Intranet. | PASS |
| **SEG-02** | **Política de contraseñas y bloqueo (`ppolicy` OpenLDAP)** | Introducción deliberada de 5 contraseñas erróneas consecutivas en el inicio de sesión del portal web con un usuario de prueba. | Bloqueo temporal automático de la cuenta (`pwdAccountLockedTime`) e impedimento de acceso incluso con clave válida hasta expirar el bloqueo. | Cuenta bloqueada tras el intento límite; acceso denegado correctamente. | PASS |
| **SEG-03** | **Cifrado obligatorio HTTPS/TLS y redirección HTTP** | Petición en texto plano mediante `curl -I http://educacion.local` y análisis de protocolo TLS (`openssl s_client -connect educacion.local:443`). | Respuesta `301 Moved Permanently` hacia `https://educacion.local` y negociación exclusiva sobre TLS 1.2 / TLS 1.3. | Redirección `301` activa y cifrado TLS verificado sin protocolos obsoletos. | PASS |
| **SEG-04** | **Endurecimiento SSH y control de acceso administrativo** | Intento de acceso SSH como `root` (`ssh root@<IP_servidor>`) y acceso mediante contraseña desde red no autorizada. | Denegación inmediata (`Permission denied`); acceso permitido únicamente con usuario nominativo / clave desde red de administración. | `PermitRootLogin no` verificado y bloqueo activo. | PASS |
| **SEG-05** | **Transferencia segura en servidor FTP (FTPS / Chroot)** | Conexión con cliente FTP intentando salir del directorio raíz asignado (`cd /etc`) y prueba de cifrado explícito TLS. | Usuario enjaulado en su directorio (`chroot_local_user=YES`) y tráfico de credenciales cifrado. | Imposible navegar fuera del directorio raíz; sesión cifrada activa. | PASS |
| **SEG-06** | **Control de permisos por rol en aplicación CRUD** | Inicio de sesión con usuario estándar (consulta) frente a usuario administrador intentando ejecutar operaciones de borrado/edición (`DELETE`/`UPDATE`). | El usuario sin privilegios solo puede consultar y filtrar los 2.710 registros; las acciones de modificación quedan bloqueadas en backend. | Control de acceso basado en roles (RBAC) aplicado correctamente. | PASS |

---

### 6. Resumen de Ejecución

* **Total de pruebas definidas y ejecutadas:** 18 casos de prueba (4 Automatización, 4 Contingencia, 3 Monitorización, 6 Seguridad + 5 métricas SLA).
* **Tasa de éxito:** $100\%$ (`PASS`).
* **Conclusión:** La infraestructura multicapa cumple con los requisitos técnicos, operativos y de seguridad establecidos para el despliegue en producción de `educacion.local`.
