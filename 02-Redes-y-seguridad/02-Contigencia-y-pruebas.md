# Plan de Contingencia, Continuidad y Juego de Pruebas (RA2)

Este documento recoge la validación integral de la infraestructura desplegada sobre el nodo **Proxmox VE (`pvexx`)**, verificando los cinco ejes críticos de calidad del sistema: **Automatización y Persistencia (`AUT`)**, **Contingencia y Recuperación (`CON`)**, **Monitorización y Alertas (`MON`)**, **Rendimiento (`PER`)** y **Seguridad y Segmentación (`SEG`)**.

---

## 1. Arquitectura Validada

| ID Contenedor | Hostname | Rol / Servicio | Entorno de Ejecución | IP / Red | Puertos Expuestos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT 103** | `LDAP-NCC` | Directorio Centralizado (`slapd` + `ppolicy`) | LXC Nativo | `10.10.20.30` (Intranet) | `389/tcp` |
| **CT 104** | `Servidor-FTP` | Transferencia de Archivos (`ftp_bcn`) | LXC + Docker (`fauria/vsftpd`) | `10.10.10.40` (DMZ) | `21/tcp`, `21000-21010/tcp` |
| **CT 105** | `WEB-NCC` | Servidor Web y Portal (`nginx` + `php8.3-fpm`) | LXC Nativo | `10.10.10.20` (DMZ) | `80/tcp`, `443/tcp` |
| **CT 106** | `B-NCC` | Base de Datos (`mysql_bcn_db`) + Monitorización (`uptime-kuma`) | LXC + Docker Compose | `10.10.20.10` (Intranet) | `3306/tcp`, `3001/tcp` |

---

## 2. Resumen Ejecutivo de Resultados

- **Total de pruebas ejecutadas:** 29 / 29 (**100 % Superadas**).
- **RTO (Recovery Time Objective) de infraestructura:** **14,674 s** en restauración completa de contenedor LXC (`1,9 GiB` a `455 MiB/s`) mediante `pct restore`.
- **RTO de datos (Base de Datos):** **0,500 s** en importación íntegra de volcado SQL (`449 KB` / `2.710` registros).
- **Tiempo de detección y sondeo activo:** **< 60 segundos** en Uptime Kuma, con latencia media de **< 1 ms** en servicios internos.

---

## 3. Matriz Completa del Juego de Pruebas

### 3.1. Automatización, Despliegue y Persistencia (`AUT`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AUT-01** | Arranque automático de contenedores LXC | Verificación del estado de los contenedores (`pct list`) en el nodo `pvexx`. | Los contenedores productivos (`103`, `104`, `105`, `106`) activos en ejecución. | Contenedores `103`, `104`, `105` y `106` en estado `running` sin intervención manual. | **OK** | `evidencias/13_proxmox_contenedores_y_dnat.png` |
| **AUT-02** | Persistencia de contenedores Docker | Política `restart: unless-stopped` en `mysql_bcn_db`, `uptime-kuma` (`106`) y `ftp_bcn` (`104`). | Los contenedores Docker levantan automáticamente junto con el demonio `dockerd`. | Contenedores activos (`Up` / `healthy`) tras reinicio del LXC. | **OK** | `evidencias/04_bbdd_contenedores_mysql_y_kuma.png` |
| **AUT-03** | Pipeline ETL de ingesta de datos | Ejecución de `/root/db/generar_sql.py` sobre `datos.csv` (`2,4 MB`) generando `inserts.sql` (`885 KB`). | Transformación limpia de los registros de equipamientos educativos sin duplicados. | Generación e ingesta de `2.710` registros válidos en `bcn_educacio.equipaments`. | **OK** | `evidencias/05_bbdd_carga_datos_2710_registros.png` |
| **AUT-04** | Reglas de red y NAT (`DNAT` / `MASQUERADE`) | Inspección de interfaces y tablas NAT en `pvexx` (`ip a show vmbr1` e `iptables -t nat -L`). | Subredes `10.10.10.1/24` y `10.10.20.1/24` activas con reglas `DNAT` y `MASQUERADE`. | Reglas `DNAT` (`80`, `443` $\rightarrow$ `10.10.10.20`) y salida `MASQUERADE` operativas. | **OK** | `evidencias/14_proxmox_redes_vmbr1_y_nat.png` |
| **AUT-05** | Enrutamiento y DNS en cliente Ubuntu | Verificación de `ip r` y `resolvectl status enp3s0` en el equipo cliente. | Ruta estática hacia `10.10.10.0/24` vía `192.168.2.1` y DNS configurado. | Ruta activa y servidor DNS apuntando correctamente a `192.168.2.1`. | **OK** | `evidencias/01_cliente_rutas_y_dns.png` |
| **AUT-06** | Resolución y caché DNS local (`dnsmasq`) | Inspección de registros de actividad en `/var/log/dnsmasq.log` en `pvexx`. | Resolución, reenvío a servidores upstream y cacheo de consultas DNS. | Consultas resueltas y cacheadas correctamente por el demonio `dnsmasq`. | **OK** | `evidencias/15_proxmox_dnsmasq_logs.png` |
| **AUT-07** | Generación automatizada de copias SQL | Ejecución de `mysqldump` sobre `bcn_educacio` con nomenclatura fechada `backup_bcn_YYYY-MM-DD.sql`. | Creación de volcado consistente y legible en `/root/db/`. | Archivo `/root/db/backup_bcn_2026-12-08.sql` generado con éxito (**`449 KB`**). | **OK** | `evidencias/12_backup_y_restore_bbdd_mysql.png` |

---

### 3.2. Contingencia y Recuperación ante Desastres (`CON`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CON-01** | Disponibilidad de servicios web | Verificación de `nginx` y `php8.3-fpm` en `105 (WEB-NCC)` mediante petición local `curl`. | Servicio activo sin errores 502 y respuesta inmediata. | Respuesta HTTPS `200 OK` en `0,0079 s`. | **OK** | `evidencias/03_web_nginx_php_y_conexion_mysql.png` |
| **CON-02** | Persistencia del volumen de MySQL | Consulta de verificación sobre `bcn_educacio.equipaments` en el contenedor `mysql_bcn_db` (`106`). | Persistencia total de los datos almacenados en el volumen Docker. | Base de datos operativa con los **`2.710`** registros intactos. | **OK** | `evidencias/05_bbdd_carga_datos_2710_registros.png` |
| **CON-03** | Eliminación de conflicto de puertos en FTP | Deshabilitación del demonio nativo residual (`systemctl disable --now vsftpd`) en `104`. | Ausencia de colisión en puerto `21/tcp` frente al contenedor `ftp_bcn`. | Contenedor `ftp_bcn` (`fauria/vsftpd`) operando en exclusiva en `:21` y `:21000-21010`. | **OK** | `evidencias/07_ftp_contenedor_docker_activo.png` |
| **CON-04** | Backup completo de contenedor (`vzdump`) | Generación de snapshot comprimido `zstd` (`vzdump 104 --mode snapshot --compress zstd`) desde `pvexx`. | Archivo de respaldo íntegro almacenado en almacenamiento local de Proxmox. | Backup `vzdump-lxc-104-2026_12_08-19_18_44.tar.zst` (**`623 MB`**) generado en `18 s`. | **OK** | `evidencias/17_backup_y_restore_contenedor_lxc_2.png` |
| **CON-05** | Restauración completa de contenedor LXC | Restauración del archivo snapshot con `pct restore 104 ... --storage local-lvm --force` y arranque. | Restauración funcional completa del contenedor y arranque posterior. | Restauración completada en **`14,674 s`** (`455 MiB/s`) con estado final `status: running`. | **OK** | `evidencias/17_backup_y_restore_contenedor_lxc2_2.png` |
| **CON-06** | Restauración de base de datos desde dump SQL | Importación de `/root/db/backup_bcn_2026-12-08.sql` (`449 KB`) en `mysql_bcn_db`. | Recuperación íntegra de esquema y registros tras corrupción lógica. | Importación completada en **`0,500 s` (`500 ms`)** verificando **`2.710`** registros. | **OK** | `evidencias/12_backup_y_restore_bbdd_mysql.png` |

---

### 3.3. Monitorización, Disponibilidad y Auditoría (`MON`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MON-01** | Panel centralizado de estado (`Uptime Kuma`) | Acceso a `https://educacion.local:3001/dashboard/5` desplegado en `106 (B-NCC)`. | Visibilidad en tiempo real de todos los nodos críticos de DMZ e Intranet. | 5 monitores operativos en verde (`BBDD-NCC`, `educacion.local`, `FTP-NCC`, `LDAP-NCC`, `SSH-NCC`). | **OK** | `evidencias/18_monitorizacion_uptime_kuma_operativo.png` |
| **MON-02** | Sondeo de servicios internos (BBDD y LDAP) | Comprobación TCP periódica cada 60 s contra `10.10.20.10:3306` y `10.10.20.30:389`. | Disponibilidad sostenida del `100 %` y latencia mínima en servicios backend. | `BBDD-NCC` y `LDAP-NCC` al `100 %` en estado **Funcional** con ping `< 1 ms`. | **OK** | `evidencias/18_monitorizacion_uptime_kuma_operativo.png` |
| **MON-03** | Auditoría de cuentas bloqueadas en panel Admin | Inicio de sesión como `admin` en el portal web tras bloquear una cuenta LDAP. | Detección visual de cuentas bloqueadas y opción de desbloqueo inmediato. | Banner de alerta mostrando `Cuentas LDAP bloqueadas actualmente: bchecker [Desbloquear]`. | **OK** | `evidencias/10_app_admin_alerta_usuario_bloqueado.png` |
| **MON-04** | Restablecimiento de acceso tras desbloqueo | Ejecución del desbloqueo desde el panel administrativo y nuevo login con `bchecker`. | Reactivación inmediata de la cuenta en el directorio LDAP y acceso al portal. | Acceso concedido a `bchecker` con rol `Admin` y visualización de los `2.710` equipamientos. | **OK** | `evidencias/11_app_login_tras_desbloqueo_bchecker.png` |
| **MON-05** | Trazabilidad de tráfico entre puentes virtuales | Captura de paquetes con `tcpdump -ni any host 10.10.10.20 -c 15` en el nodo `pvexx`. | Confirmación de enrutamiento de paquetes entre `vmbr1`, `veth10511` y `vmbr2`. | Flujo bidireccional verificado sin pérdida de paquetes entre interfaces virtuales. | **OK** | `evidencias/02_proxmox_tcpdump_enrutamiento.jpg` |

---

### 3.4. Rendimiento y Tiempos de Respuesta (`PER`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PER-01** | Latencia de respuesta del portal HTTPS | Medición mediante `curl -w "%{time_total}"` sobre `https://127.0.0.1/index.php` en `105`. | Tiempo de respuesta inferior a `100 ms` en red local/DMZ. | Respuesta directa en **`0,007928 s` (`7,93 ms`)** con código `HTTP 200`. | **OK** | `evidencias/03_web_nginx_php_y_conexion_mysql.png` |
| **PER-02** | Rendimiento de consulta sobre MySQL 8.0 | Ejecución cronometrada (`time`) de `SELECT COUNT(*) FROM bcn_educacio.equipaments`. | Ejecución inferior a `500 ms` incluyendo sobrecarga de CLI Docker. | Consulta sobre **`2.710`** registros resuelta en **`0,113 s` (`113 ms`)**. | **OK** | `evidencias/05_bbdd_carga_datos_2710_registros.png` |

---

### 3.5. Seguridad, Control de Acceso y Segmentación (`SEG`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SEG-01** | Aviso preventivo previo al bloqueo en portal | Realización de intentos consecutivos de autenticación fallida en `https://educacion.local/index.php`. | Notificación al usuario antes de alcanzar el límite de bloqueos de `ppolicy`. | Mensaje de advertencia: *«Contraseña incorrecta. ¡Último intento!»*. | **OK** | `evidencias/09_app_login_aviso_ultimo_intento.png` |
| **SEG-02** | Autenticación centralizada de usuarios | Validación de credenciales de usuarios del dominio `dc=educacion,dc=local` vía LDAP. | Acceso concedido únicamente a usuarios válidos registrados en el árbol. | Autenticación exitosa para `admin` y `bchecker` tras validación en `slapd`. | **OK** | `evidencias/11_app_login_tras_desbloqueo_bchecker.png` |
| **SEG-03** | Verificación de política `ppolicy` en `slapd` | Consulta `ldapsearch -b "dc=educacion,dc=local" "(objectClass=pwdPolicy)"` en `103`. | Parámetros estrictos de bloqueo configurados en `cn=default,ou=policies`. | Confirmados **`pwdMaxFailure: 3`** y **`pwdLockoutDuration: 900`** (15 min). | **OK** | `evidencias/06_ldap_servicio_y_politica_bloqueo.png` |
| **SEG-04** | Aislamiento de Intranet desde red externa | Prueba de conexión `nc -zv -w 3 10.10.20.10 3306` y `ssh root@10.10.20.10` desde Ubuntu. | Bloqueo total de conexiones directas hacia la subred privada `10.10.20.0/24`. | `Connection timed out` en puertos `3306` y `22` (acceso directo bloqueado). | **OK** | `evidencias/16_seguridad_aislamiento_subred_bbdd.png` |
| **SEG-05** | Servicio FTP aislado y puertos pasivos acotados | Verificación de `ftp_bcn` (`104`) en puerto `21` y rango pasivo controlado `21000-21010`. | Exposición mínima de puertos y ausencia de servicios heredados inseguros. | `vsftpd` nativo deshabilitado; contenedor `ftp_bcn` activo únicamente en puertos definidos. | **OK** | `evidencias/07_ftp_contenedor_docker_activo.png` |
| **SEG-06** | Canal autorizado DMZ (`WEB-NCC`) → Intranet (`B-NCC`) | Prueba de conectividad TCP desde `105 (10.10.10.20)` hacia `106 (10.10.20.10:3306)`. | Flujo permitido exclusivamente para el servidor web de la DMZ. | Conexión establecida (`succeeded!`) permitiendo las consultas de la aplicación PHP. | **OK** | `evidencias/03_web_nginx_php_y_conexion_mysql.png` |
| **SEG-07** | Redirección forzada HTTP → HTTPS (`301`) | Petición `curl -I http://127.0.0.1/` en `105 (WEB-NCC)`. | Redirección permanente hacia canal cifrado TLS (`443/tcp`). | Respuesta `HTTP/1.1 301 Moved Permanently` servida por `nginx/1.24.0`. | **OK** | `evidencias/03_web_nginx_php_y_conexion_mysql.png` |
| **SEG-08** | Conectividad autorizada FTP → Intranet (`B-NCC`) | Verificación TCP `nc -zv -w 3 10.10.20.10 3306` desde `104 (Servidor-FTP)`. | Flujo permitido hacia el servidor de base de datos en puerto `3306`. | Conexión establecida (`Connection to 10.10.20.10 3306 port [tcp/mysql] succeeded!`). | **OK** | `evidencias/08_ftp_conectividad_hacia_bbdd.png` |
| **SEG-09** | Contención de superficie de ataque en host `pvexx` | Revisión de reglas `PREROUTING` (`iptables -t nat -L PREROUTING -n`) en `pvexx`. | Publicación estricta de puertos web (`80`, `443`) hacia `10.10.10.20`. | Únicamente las reglas `DNAT` autorizadas publicadas en la cadena `PREROUTING`. | **OK** | `evidencias/13_proxmox_contenedores_y_dnat.png` |

---

## 4. Anexo de Evidencias Gráficas (19 Capturas)

### 4.1. Arquitectura de Red, Enrutamiento y Cortafuegos
![Configuración de rutas y DNS en cliente Ubuntu](evidencias/01_cliente_rutas_y_dns.png)
*Figura 1: Tabla de rutas hacia la subred `10.10.10.0/24` y servidor DNS `192.168.2.1` en el equipo cliente.*

![Trazabilidad de tráfico con tcpdump en Proxmox](evidencias/02_proxmox_tcpdump_enrutamiento.jpg)
*Figura 2: Captura de paquetes en el nodo `pvexx` evidenciando el enrutamiento entre `vmbr1`, `veth10511` y `vmbr2`.*

![Contenedores activos y reglas DNAT en Proxmox](evidencias/13_proxmox_contenedores_y_dnat.png)
*Figura 3: Estado de los contenedores LXC (`pct list`) y redirección de puertos `80` y `443` hacia `10.10.10.20` (`PREROUTING`).*

![Interfaces del puente vmbr1 y reglas MASQUERADE](evidencias/14_proxmox_redes_vmbr1_y_nat.png)
*Figura 4: Segmentación de subredes `10.10.10.1/24` y `10.10.20.1/24` en `vmbr1` y traducción de salida `MASQUERADE`.*

![Registros de resolución y caché DNS en dnsmasq](evidencias/15_proxmox_dnsmasq_logs.png)
*Figura 5: Actividad del servicio `dnsmasq` en `pvexx` resolviendo, reenviando y cacheando peticiones DNS.*

![Aislamiento de la subred privada de base de datos](evidencias/16_seguridad_aislamiento_subred_bbdd.png)
*Figura 6: Bloqueo de conexiones directas (`Connection timed out`) hacia `10.10.20.10` (`3306` y `22`) desde el cliente externo.*

### 4.2. Despliegue de Servicios Base (Web, BBDD, LDAP y FTP)
![Estado de Nginx, PHP-FPM y conexión con MySQL](evidencias/03_web_nginx_php_y_conexion_mysql.png)
*Figura 7: Validación del servidor web `WEB-NCC` (`105`), conexión con MySQL (`3306`), latencia HTTPS `200 OK` (`7,93 ms`) y redirección HTTP `301`.*

![Contenedores Docker activos en el nodo B-NCC](evidencias/04_bbdd_contenedores_mysql_y_kuma.png)
*Figura 8: Ejecución de `docker ps` en el contenedor `106 (B-NCC)` mostrando `uptime-kuma` (`healthy`) y `mysql_bcn_db`.*

![Validación de carga de 2.710 registros en MySQL](evidencias/05_bbdd_carga_datos_2710_registros.png)
*Figura 9: Estructura de scripts ETL en `/root/db/` y consulta SQL confirmando los `2.710` registros en `0,113 s`.*

![Servicio OpenLDAP y política de bloqueo ppolicy](evidencias/06_ldap_servicio_y_politica_bloqueo.png)
*Figura 10: Demonio `slapd` escuchando en el puerto `389` y consulta `ldapsearch` verificando `pwdMaxFailure: 3` y `pwdLockoutDuration: 900`.*

![Contenedor Docker FTP activo y servicio nativo deshabilitado](evidencias/07_ftp_contenedor_docker_activo.png)
*Figura 11: Deshabilitación de `vsftpd` nativo en `104` y despliegue exclusivo del contenedor `ftp_bcn` en puertos `21` y `21000-21010`.*

![Verificación de conectividad desde FTP hacia MySQL](evidencias/08_ftp_conectividad_hacia_bbdd.png)
*Figura 12: Prueba de conectividad TCP desde `104 (Servidor-FTP)` hacia `10.10.20.10:3306` con resultado exitoso.*

### 4.3. Seguridad LDAP en la Aplicación Web
![Aviso preventivo de último intento en el login](evidencias/09_app_login_aviso_ultimo_intento.png)
*Figura 13: Alerta de seguridad en `https://educacion.local/index.php` advirtiendo del bloqueo inminente de la cuenta.*

![Alerta de cuenta bloqueada en el panel de administración](evidencias/10_app_admin_alerta_usuario_bloqueado.png)
*Figura 14: Vista de administrador (`admin`) detectando el bloqueo de `bchecker` y habilitando su desbloqueo.*

![Acceso restablecido y mapa de geolocalización](evidencias/11_app_login_tras_desbloqueo_bchecker.png)
*Figura 15: Sesión iniciada tras el desbloqueo (`bchecker Admin`) mostrando el buscador y los 50 centros geolocalizados.*

### 4.4. Copias de Seguridad, Recuperación y Monitorización
![Copia de seguridad y restauración lógica de MySQL](evidencias/12_backup_y_restore_bbdd_mysql.png)
*Figura 16: Generación de volcado `mysqldump` (`449 KB`) y restauración verificada en `0,500 s` manteniendo los `2.710` registros.*

![Creación de copia snapshot vzdump del contenedor 104](evidencias/17_backup_y_restore_contenedor_lxc_2.png)
*Figura 17: Ejecución de `vzdump 104 --mode snapshot --compress zstd` generando un respaldo de `623 MB` en `18 s`.*

![Restauración completa del contenedor LXC 104](evidencias/17_backup_y_restore_contenedor_lxc2_2.png)
*Figura 18: Restauración mediante `pct restore` sobre `local-lvm` en `14,674 s` y arranque posterior en estado `running`.*

![Panel operativo de Uptime Kuma](evidencias/18_monitorizacion_uptime_kuma_operativo.png)
*Figura 19: Monitorización centralizada en Uptime Kuma con los 5 servicios críticos operativos en estado **Funcional**.*

---

## 5. Conclusiones y Mejoras Detectadas durante la Validación

1. **Resolución de conflictos entre servicios nativos y contenedores:** Durante la validación de `104 (Servidor-FTP)` tras restaurar el snapshot `vzdump`, se detectó que el demonio nativo `vsftpd` intentaba iniciar en segundo plano sin TLS (`ssl_enable=NO`), compitiendo con el contenedor Docker `ftp_bcn` (`fauria/vsftpd`). Se procedió a deshabilitar definitivamente el servicio nativo (`systemctl disable --now vsftpd`), garantizando la exclusividad del contenedor Docker en los puertos `21` y `21000-21010`.
2. **Aislamiento efectivo de la subred de datos:** Las pruebas desde el exterior confirman que las reglas de enrutamiento y cortafuegos de `pvexx` bloquean cualquier intento de conexión directa hacia `10.10.20.0/24`, permitiendo únicamente el tráfico interno autorizado desde los contenedores de la DMZ (`104` y `105`).
3. **Estabilidad y bajo tiempo de respuesta del stack web:** La ejecución directa de `nginx` y `php8.3-fpm` en el contenedor LXC `105 (WEB-NCC)` ofrece latencias sub-10 ms (`7,93 ms`), manteniendo estabilidad total en los sondeos de disponibilidad de Uptime Kuma.