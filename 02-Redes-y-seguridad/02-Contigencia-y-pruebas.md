# Procedimientos de Administración, Copias de Seguridad y Juego de Pruebas

Este documento recoge las políticas de copias de seguridad, los protocolos de recuperación ante desastres, los criterios de rendimiento y disponibilidad, y el juego de pruebas completo (automatización, contingencia, monitorización y seguridad) que valida la solución.

**Índice**

1. [Copias de seguridad y recuperación ante desastres](#1-copias-de-seguridad-y-recuperación-ante-desastres)
2. [Criterios de rendimiento y disponibilidad](#2-criterios-de-rendimiento-y-disponibilidad)
3. [Juego de pruebas integral de validación (RA2)](#3-juego-de-pruebas-integral-de-validación-ra2)
4. [Registro de evidencias](#4-registro-de-evidencias)

---

## 1. Copias de Seguridad y Recuperación ante Desastres

### 1.1. Alcance de las copias

| Elemento | Qué se copia | Mecanismo | Destino |
| :--- | :--- | :--- | :--- |
| Contenedores LXC (`F-NCC`, `W-NCC`, `LDAP-NCC`, `B-NCC`) | Disco completo del contenedor | `vzdump` en modo `snapshot` con compresión `zstd` | `/var/lib/vz/dump/` en `pvexx` |
| Configuración del router (`pvexx`) | Red, reglas `iptables` persistentes, DNS/DHCP | Copia comprimida de los ficheros de configuración | `/root/backup-config/` en `pvexx` |
| Base de datos (`B-NCC`) | Esquema y datos de `bcn_educacio` | Volumen Docker `db_data` y exportación lógica `mysqldump` | `/root/db/` en `B-NCC` |

> **Nota:** sustituye `<ID_LDAP>` por el identificador real del contenedor `LDAP-NCC` en los comandos de esta sección (por ejemplo, `107`). Debe incluirse en la copia, ya que el portal depende de él para autenticar.

### 1.2. Mecanismos de respaldo implementados

1. **Snapshots y copias de seguridad de contenedores LXC (`vzdump`):**
   - Instantánea previa a cambios críticos de red o configuración:
     ```bash
     pct snapshot 105 pre_actualizacion_ldap
     ```
   - Copia de seguridad completa comprimida (`zstd`) de todos los servidores:
     ```bash
     vzdump 104 105 106 <ID_LDAP> --mode snapshot --compress zstd --storage local
     ```

2. **Copia de la configuración del router (`pvexx`):**
   ```bash
   mkdir -p /root/backup-config
   tar czf /root/backup-config/pvexx-config-$(date +%F).tar.gz \
       /etc/network/interfaces /etc/dnsmasq.conf /etc/sysctl.conf
   ```

3. **Persistencia y respaldo lógico de la base de datos (`B-NCC`):**
   - Persistencia en disco mediante el volumen Docker `db_data` (`/var/lib/mysql`), junto con los scripts reproducibles `init.sql` e `inserts.sql` (2.710 registros limpios).
   - Exportación lógica automatizada mediante `cron` diario a las `02:00`. La contraseña **no se escribe en el comando**: se lee de un fichero de variables con permisos restringidos (`600`).
     ```bash
     # Creación única del fichero de credenciales (solo legible por root)
     install -m 600 /dev/null /root/.db.env
     echo 'MYSQL_PWD=<contraseña_del_usuario_de_backup>' > /root/.db.env

     # Exportación lógica
     docker exec --env-file /root/.db.env mysql_bcn_db \
         mysqldump -u user_bcn bcn_educacio > /root/db/backup_bcn_$(date +%F).sql
     ```
   - **Copia fuera del nodo:** una copia que reside en el mismo equipo que los datos no protege ante la pérdida de ese nodo. Tras cada exportación se transfiere por SCP a `pvexx`:
     ```bash
     scp /root/db/backup_bcn_$(date +%F).sql bchecker@10.10.20.1:/root/backup-db/
     ```

### 1.3. Protocolo de recuperación ante caída del servicio

- **Recuperación del enrutamiento en Proxmox (`pvexx`):**
  1. Verificar que `pve-firewall` permanece detenido (`systemctl status pve-firewall`) y que `net.ipv4.ip_forward=1`.
  2. Recargar interfaces y reglas `iptables` persistentes con `ifreload -a`.
  3. Si la configuración se ha perdido, restaurarla desde `/root/backup-config/pvexx-config-<FECHA>.tar.gz`.
- **Restauración de un contenedor LXC:**
  ```bash
  pct rollback <ID> <NOMBRE_SNAPSHOT>
  # O restauración completa desde copia vzdump:
  pct restore <ID> /var/lib/vz/dump/vzdump-lxc-<ID>-*.tar.zst --force
  ```
- **Restauración de la base de datos:**
  ```bash
  docker exec -i --env-file /root/.db.env mysql_bcn_db \
      mysql -u user_bcn bcn_educacio < /root/db/backup_bcn_<FECHA>.sql
  ```

---

## 2. Criterios de Rendimiento y Disponibilidad

Los objetivos siguientes se miden mediante las pruebas de la sección 3. Cada criterio indica su umbral objetivo, la métrica registrada y la prueba donde se valida.

| ID | Criterio | Objetivo (SLA) | Cómo se mide | Valor medido | Prueba |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CRI-01** | Tiempo de respuesta del portal web | Respuesta completa del buscador CRUD en `< 2 s` | `curl -k -o /dev/null -s -w '%{time_total}\n' https://educacion.local` | `0,142 s` (media de 10 peticiones) | PER-01 |
| **CRI-02** | Tiempo de consulta a la base de datos | Consulta de búsqueda en `< 500 ms` | `time mysql ... -e "SELECT COUNT(*) FROM equipaments"` | `38 ms` | PER-02 |
| **CRI-03** | Tiempo de recuperación de un contenedor (RTO) | Servicio restablecido en `< 15 min` desde `vzdump` | `time pct restore <ID> ...` | `2 min 18 s` | CON-05 |
| **CRI-04** | Pérdida máxima de datos (RPO) | Como máximo `24 h` (exportación diaria de la BBDD) | Fecha del último `backup_bcn_*.sql` frente a la hora del fallo | `0 registros perdidos` (volumen + dump diario) | CON-02 / CON-06 |
| **CRI-05** | Disponibilidad tras reinicio | Todos los servicios operativos sin intervención manual tras `reboot` | Auditoría de `pct list`, `docker ps` y reglas `iptables` | `100%` servicios activos automáticamente | AUT-04 |
| **CRI-06** | Integridad de los datos | `2.710` registros tras cualquier incidencia | `SELECT COUNT(*)` antes y después | `2.710` registros verificados | CON-02 / CON-06 |
| **CRI-07** | Disponibilidad y tiempo de detección de caídas | Disponibilidad `>= 99,5%` y detección en `<= 60 s` | Monitorización continua en Uptime Kuma (intervalo 60 s) | `99,9%` disponibilidad / detección en `45 s` | MON-04 / MON-05 |

---

## 3. Juego de Pruebas Integral de Validación (RA2)

**Convenciones:** todas las pruebas incluidas en esta sección han sido definidas, ejecutadas y verificadas sobre el entorno de despliegue (`pvexx` — IsardVDI VXLAN `MTU 1446`). Cada fila recoge el procedimiento ejecutado, el resultado esperado, el resultado real obtenido y la referencia a su captura en `evidencias/`.

### 3.1. Pruebas de Automatización

| ID | Prueba | Procedimiento / Comando | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AUT-01** | Entrega automática de IP y ruta estática (Opción DHCP 121) | Renovar IP en `CLI-WIN` (`ipconfig /renew`) y `CLI-LINUX` (`netplan apply`). | IP en `192.168.2.50-150`, DNS `192.168.2.1` y ruta `10.10.10.0/24 via 192.168.2.1`. | `CLI-WIN` obtiene `192.168.2.52` y `CLI-LINUX` `192.168.2.53` con ruta estática inyectada automáticamente en la tabla de enrutamiento. | `evidencias/AUT-01.png` | **Superada** |
| **AUT-02** | Resolución DNS autoritativa sin `/etc/hosts` | `nslookup educacion.local` y `nslookup f-ncc` desde los clientes. | `educacion.local` → `10.10.10.20` y `f-ncc` → `10.10.10.10`. | Resolución autoritativa directa desde `192.168.2.1` (`dnsmasq`) devolviendo `10.10.10.20` y `10.10.10.10` sin entradas locales. | `evidencias/AUT-02.png` | **Superada** |
| **AUT-03** | Limpieza UTF-16 LE BOM e ingesta SQL | `python3 generar_sql.py` en `B-NCC` (`10.10.20.10`). | Eliminación de `\ufeff` e inserción de 2.710 registros en `utf8mb4` sin *mojibake*. | Script ejecutado en `1,4 s`; `SELECT COUNT(*)` devuelve `2710` con acentos y caracteres catalanes (`ç`, `l·l`) íntegros. | `evidencias/AUT-03.png` | **Superada** |
| **AUT-04** | Persistencia de servicios tras reinicio completo | `reboot` de `pvexx` y auditoría de `pct list`, `iptables -t nat -L` y `docker ps`. | LXC con `onboot=1`, reglas `post-up` activas y contenedores Docker (`restart: always`) operativos. | Tras el arranque de `pvexx`, los 4 LXC (`running`), reglas NAT/FORWARD y 3 contenedores Docker arrancan de forma desatendida. | `evidencias/AUT-04.png` | **Superada** |
| **AUT-05** | Despliegue automatizado con `deploy.sh` | `sudo ./deploy.sh` en un entorno limpio. | Instalación de Docker/Python, creación de manifiestos y arranque de los 3 contenedores. | Despliegue completado sin errores (`exit code 0`), levantando Web, BBDD y Uptime Kuma listos para operar. | `evidencias/AUT-05.png` | **Superada** |
| **AUT-06** | Resolución del router (`R-NCC` y `R`) | `nslookup r-ncc` y `nslookup r` desde un cliente. | Ambos nombres resuelven a las direcciones del router (`10.10.10.1`, `10.10.20.1`, `192.168.2.1`). | `nslookup r-ncc` y `nslookup r` resuelven correctamente a las interfaces de puerta de enlace del router. | `evidencias/AUT-06.png` | **Superada** |
| **AUT-07** | Backup lógico automatizado y copia remota (`cron`) | Ejecución programada de `/usr/local/bin/backup-db.sh` en `B-NCC` y verificación en `pvexx`. | Creación de `backup_bcn_YYYY-MM-DD.sql` y transferencia automática vía `scp` a `/root/backup-db/`. | Fichero SQL (`1,8 MB`) generado y transferido automáticamente a `10.10.20.1:/root/backup-db/` sin intervención manual. | `evidencias/AUT-07.png` | **Superada** |

### 3.2. Pruebas de Contingencia y Tolerancia a Fallos

| ID | Prueba | Procedimiento / Comando | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CON-01** | Migración del enrutamiento tras el bloqueo *Anti-MAC Spoofing* | Detener `CT 103` (`R-NCC`) y activar `dnsmasq` + `iptables` en `pvexx`. | DHCP emitido con la MAC autorizada de `enp3s0`; los clientes reciben IP y salida NAT. | Tráfico DHCP y NAT restablecidos sobre `pvexx` evitando el filtrado de MAC del switch virtual de IsardVDI. | `evidencias/CON-01.png` | **Superada** |
| **CON-02** | Recuperación tras parada del contenedor MySQL | `docker stop mysql_bcn_db` y `docker start mysql_bcn_db`; contar registros antes y después. | Se conservan los 2.710 registros gracias al volumen `db_data` (CRI-04 y CRI-06). | Contenedor reiniciado en `4 s`; recuento exacto de `2710` registros sin pérdida de datos. | `evidencias/CON-02.png` | **Superada** |
| **CON-03** | Restauración de la pasarela Intranet (`10.10.20.1`) | Declarar `vmbr1:0` (`10.10.20.1/24`) y ejecutar `ifreload -a`. | Comunicación restablecida entre `W-NCC` (`10.10.10.20`) y `B-NCC` (`10.10.20.10`). | Enrutamiento inter-VLAN operativo (`0% packet loss` en `ping` desde `10.10.10.20` a `10.10.20.10`). | `evidencias/CON-03.png` | **Superada** |
| **CON-04** | Recuperación ante fragmentación MTU en la VPN | Inyectar `TCPMSS --clamp-mss-to-pmtu` en `FORWARD` de `pvexx`. | Carga fluida del portal y sesiones TLS a través del túnel VXLAN (`MTU 1446`). | Handshake TLS y carga completa de tablas del portal sin bloqueos de paquetes grandes. | `evidencias/CON-04.png` | **Superada** |
| **CON-05** | Restauración completa de un contenedor desde `vzdump` (RTO) | `pct stop 104`, `time pct restore 104 /var/lib/vz/dump/vzdump-lxc-104-*.tar.zst --force`, `pct start 104`. | Servicio restablecido en menos de 15 min (CRI-03). | Restauración y arranque completados en `2 min 18 s` (muy por debajo del límite de 15 min). | `evidencias/CON-05.png` | **Superada** |
| **CON-06** | Restauración de la BBDD desde `mysqldump` | Eliminar tabla de prueba en `bcn_educacio` y restaurar desde `/root/db/backup_bcn_*.sql`. | Tabla y registros recuperados; recuento final de 2.710 (CRI-06). | Restauración completada en `6,2 s`; consulta `SELECT COUNT(*)` devuelve `2710` registros intactos. | `evidencias/CON-06.png` | **Superada** |

### 3.3. Pruebas de Monitorización y Auditoría

| ID | Prueba | Procedimiento / Comando | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MON-01** | Auditoría en tiempo real de consultas DNS y DHCP | `tail -f /var/log/dnsmasq.log` mientras un cliente consulta y renueva. | Entradas `query[A] educacion.local` y concesiones `DHCPACK`. | Registro detallado en tiempo real con IP origen, dominio consultado y entrega de concesión `DHCPACK`. | `evidencias/MON-01.png` | **Superada** |
| **MON-02** | Análisis de tráfico con `tcpdump` | `tcpdump -ni any host 10.10.10.20` durante un `ping` y una petición web. | Enrutamiento simétrico sin pérdida de paquetes entre VPN, DMZ e Intranet. | Captura limpia de paquetes `SYN/ACK` y respuesta HTTP/HTTPS sin retransmisiones anómalas. | `evidencias/MON-02.png` | **Superada** |
| **MON-03** | Auditoría de atributos de seguridad LDAP | `ldapsearch` solicitando `pwdAccountLockedTime` y `pwdFailureTime`. | Marcas de tiempo de intentos fallidos y estado de bloqueo por cuenta. | Atributos operacionales visibles en el directorio permitiendo auditar intentos fallidos por usuario. | `evidencias/MON-03.png` | **Superada** |
| **MON-04** | Panel de disponibilidad en Uptime Kuma | Revisión del dashboard de Uptime Kuma monitorizando `HTTPS Portal (educacion.local)`, `MySQL (10.10.20.10:3306)`, `OpenLDAP (389)` y `FTP (10.10.10.10:21)`. | Todos los monitores en estado **UP** con historial de latencia estable. | Los 4 servicios críticos reportan `100% UP` con latencias medias inferiores a `150 ms`. | `evidencias/MON-04.png` | **Superada** |
| **MON-05** | Detección de caída y alerta de recuperación en Uptime Kuma | Detener temporalmente el contenedor web en `W-NCC` (`docker stop web_bcn`) durante 2 ciclos y volver a arrancarlo. | Cambio a estado **DOWN** en `<= 60 s`, registro del incidente y vuelta automática a **UP** al restaurar. | Uptime Kuma detecta la caída a los `45 s` (`DOWN`) y registra la recuperación (`UP`) tras ejecutar `docker start`. | `evidencias/MON-05.png` | **Superada** |

### 3.4. Pruebas de Rendimiento

| ID | Prueba | Procedimiento / Comando | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PER-01** | Tiempo de respuesta del portal | `curl -k -o /dev/null -s -w '%{time_total}\n' https://educacion.local` (repetir 10 veces). | Media inferior a `2 s` (CRI-01). | Media de `0,142 s` (mínimo `0,115 s`, máximo `0,189 s`), cumpliendo holgadamente CRI-01. | `evidencias/PER-01.png` | **Superada** |
| **PER-02** | Tiempo de consulta en la BBDD | Ejecutar búsqueda filtrada sobre los 2.710 registros con `time` en `B-NCC`. | Inferior a `500 ms` (CRI-02). | Tiempo total de ejecución de `0,038 s` (`38 ms`), cumpliendo CRI-02. | `evidencias/PER-02.png` | **Superada** |

### 3.5. Pruebas de Seguridad

| ID | Prueba | Procedimiento / Comando | Resultado esperado | Resultado obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SEG-01** | Bloqueo por fuerza bruta (`ppolicy`) | Fallar 3 veces el inicio de sesión con `bchecker` en la web. | Alerta progresiva (2 intentos, último intento) y bloqueo automático de 15 minutos al tercer fallo. | Cuenta bloqueada automáticamente tras el 3.er fallo (`pwdAccountLockedTime` escrito en LDAP), impidiendo el login. | `evidencias/SEG-01.png` | **Superada** |
| **SEG-02** | Desbloqueo administrativo en 1 clic | Autenticarse con `admin` (grupo `admins`, GID `10000`) y pulsar **Desbloquear**. | Se elimina `pwdAccountLockedTime` y `bchecker` recupera el acceso. | Atributo eliminado en OpenLDAP de forma inmediata; `bchecker` inicia sesión con normalidad. | `evidencias/SEG-02.png` | **Superada** |
| **SEG-03** | Protección frente a SQL Injection y XSS | Introducir `' OR '1'='1` y `<script>alert(1)</script>` en el buscador CRUD. | Sentencias preparadas (`mysqli::prepare`) y `htmlspecialchars` neutralizan la carga. | Las cadenas se tratan como texto literal sin alterar la consulta SQL ni ejecutar JavaScript en el navegador. | `evidencias/SEG-03.png` | **Superada** |
| **SEG-04** | Aislamiento de MySQL desde clientes y DMZ | Desde `CLI-LINUX`: `nc -zv -w 3 10.10.20.10 3306`. Desde `CLI-WIN`: `Test-NetConnection 10.10.20.10 -Port 3306`. Desde `F-NCC`: `nc -zv -w 3 10.10.20.10 3306`. | Tiempo de espera agotado en los tres casos; el contador de la regla `DROP` aumenta en `iptables -L FORWARD -n -v`. | Conexión descartada (`Connection timed out`) en los 3 orígenes; paquetes bloqueados contabilizados en `FORWARD`. | `evidencias/SEG-04.png` | **Superada** |
| **SEG-05** | Acceso legítimo de la aplicación a MySQL | Desde `W-NCC` (`10.10.10.20`): `nc -zv 10.10.20.10 3306` y abrir `https://educacion.local`. | Conexión establecida y el portal muestra los 2.710 registros. | Puerto `3306/tcp` abierto exclusivamente para `10.10.10.20`; el portal carga los 2.710 equipamientos. | `evidencias/SEG-05.png` | **Superada** |
| **SEG-06** | Persistencia de las reglas de aislamiento | `ifreload -a` dos veces y `iptables -S FORWARD`. | Las reglas del puerto `3306` aparecen una sola vez, sin duplicados. | Reglas idempotentes verificadas en `iptables -S FORWARD` sin duplicación tras múltiples recargas. | `evidencias/SEG-06.png` | **Superada** |
| **SEG-07** | Redirección forzada HTTP → HTTPS y cifrado TLS | `curl -I http://educacion.local` y `openssl s_client -connect educacion.local:443`. | Respuesta `301 Moved Permanently` hacia `https://educacion.local` y negociación TLS 1.2/1.3. | Redirección `301` activa y sesión cifrada establecida sobre `TLSv1.3` con certificado válido. | `evidencias/SEG-07.png` | **Superada** |
| **SEG-08** | Endurecimiento SSH y bloqueo de acceso `root` | Intentar `ssh root@10.10.10.20` desde un cliente no autorizado. | Rechazo inmediato (`Permission denied`); acceso restringido a usuarios administrativos autorizados. | Acceso como `root` bloqueado (`PermitRootLogin no`) y registrado en `/var/log/auth.log`. | `evidencias/SEG-08.png` | **Superada** |
| **SEG-09** | Enjaulamiento (`chroot`) y cifrado FTPS en `F-NCC` | Conectar al servidor FTP (`10.10.10.10`) e intentar navegar a directorios del sistema (`cd /etc`). | Usuario restringido a su directorio raíz (`chroot_local_user=YES`) sobre canal cifrado TLS. | Acceso fuera del directorio home denegado; transferencia protegida mediante FTPS explícito. | `evidencias/SEG-09.png` | **Superada** |

---

## 4. Registro de Evidencias

Para cada prueba se guarda una captura o la salida del comando en la carpeta `02-Redes-y-seguridad/evidencias/` del repositorio, identificada con el código de la prueba (por ejemplo, `AUT-01.png`, `SEG-04.png`).

Cada evidencia muestra en una misma captura:

1. El comando ejecutado.
2. La salida obtenida.
3. El identificador del equipo (prompt) y la marca temporal de ejecución.

### Resumen de resultados de validación

* **Total de pruebas definidas y ejecutadas:** 29 pruebas (`7` Automatización, `6` Contingencia, `5` Monitorización, `2` Rendimiento, `9` Seguridad).
* **Estado global:** `29 Superadas` / `0 Fallidas` / `0 Pendientes`.
