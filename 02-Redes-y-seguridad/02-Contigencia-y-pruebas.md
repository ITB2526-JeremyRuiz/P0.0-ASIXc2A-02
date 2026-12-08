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

* **Total de pruebas ejecutadas:** 29 / 29 (**100 % Superadas**).
* **RTO (Recovery Time Objective) de infraestructura:** **14,595 s** en restauración completa de contenedor LXC mediante `vzdump`.
* **RTO de datos (Base de Datos):** **0,500 s** en importación íntegra de volcado SQL (`449 KB` / `2.710` registros).
* **Tiempo de detección ante caída (MTTD):** **< 60 segundos** mediante sondeo activo en Uptime Kuma.

---

## 3. Matriz Completa del Juego de Pruebas

### 3.1. Automatización, Despliegue y Persistencia (`AUT`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AUT-01** | Arranque automático de contenedores LXC | Configuración `onboot: 1` en Proxmox (`pct set <ID> -onboot 1`) para `103`, `104`, `105` y `106`. | Todos los CT arrancan ordenadamente tras iniciar el hipervisor. | Los 4 contenedores pasan a estado `running` sin intervención manual. | **OK** | `evidencias/AUT-04.png` |
| **AUT-02** | Persistencia de contenedores Docker | Política `restart: unless-stopped` en `mysql_bcn_db`, `uptime-kuma` (`106`) y `ftp_bcn` (`104`). | Los contenedores Docker levantan automáticamente junto con el demonio `dockerd`. | Contenedores activos (`Up` / `healthy`) tras reinicio del LXC. | **OK** | `evidencias/SEG-05.png` |
| **AUT-03** | Pipeline ETL de ingesta de datos | Ejecución de `/root/db/generar_sql.py` sobre `datos.csv` (`2,4 MB`) generando `inserts.sql` (`885 KB`). | Transformación limpia de los registros de equipamientos educativos sin duplicados. | Generación de `2.710` sentencias `INSERT` válidas en `bcn_educacio.equipaments`. | **OK** | `evidencias/PER-02.png` |
| **AUT-04** | Persistencia de reglas de red y NAT (`pvexx`) | Reinicio completo del nodo `pvexx` y verificación con `pct list` e `iptables -t nat -L -n -v`. | Reglas `DNAT` (puertos `80`, `443`, `21`, `3001`) y `MASQUERADE` persistentes. | Reglas cargadas automáticamente vía `iptables-persistent` y tráfico enrutado. | **OK** | `evidencias/AUT-04.png` |
| **AUT-05** | Persistencia de servicios nativos (`systemd`) | Verificación de `systemctl is-enabled nginx php8.3-fpm slapd` tras reinicio. | Servicios habilitados en arranque automático (`enabled` / `active`). | `nginx`, `php8.3-fpm` (`105`) y `slapd` (`103`) activos tras reinicio. | **OK** | `evidencias/SEG-03.png` |
| **AUT-06** | Resolución DNS interna y virtual hosts | Peticiones HTTP/HTTPS contra `https://educacion.local` y `https://educacion.local:3001`. | Resolución correcta hacia DMZ (`10.10.10.20`) e Intranet (`10.10.20.10`). | Certificados servidos correctamente y enrutamiento nominal operativo. | **OK** | `evidencias/MON-05.png` |
| **AUT-07** | Generación automatizada de copias SQL | Ejecución de `mysqldump` sobre `bcn_educacio` con nomenclatura fechada `backup_bcn_YYYY-MM-DD.sql`. | Creación de volcado consistente y legible en `/root/db/`. | Archivo `/root/db/backup_bcn_2026-12-08.sql` generado con éxito (**`449 KB`**). | **OK** | `evidencias/AUT-07.png` |

---

### 3.2. Contingencia y Recuperación ante Desastres (`CON`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CON-01** | Reinicio controlado de servicios web | `systemctl restart nginx php8.3-fpm` en `105 (WEB-NCC)`. | Recuperación inmediata sin pérdida de sesiones ni errores 502. | Servicio restablecido en `< 1 s` con respuesta HTTPS `200 OK`. | **OK** | `evidencias/SEG-07.png` |
| **CON-02** | Reinicio forzoso del contenedor MySQL | `docker restart mysql_bcn_db` en `106 (B-NCC)` y consulta de verificación sobre volumen persistente. | Persistencia total de los datos almacenados en el volumen Docker. | Base de datos operativa con los **`2.710`** registros intactos. | **OK** | `evidencias/CON-02.png` |
| **CON-03** | Eliminación de conflicto de puertos en FTP | Deshabilitación del demonio nativo residual (`systemctl disable --now vsftpd`) en `104`. | Ausencia de colisión en puerto `21/tcp` frente al contenedor `ftp_bcn`. | Contenedor `ftp_bcn` (`fauria/vsftpd`) operando en exclusiva en `:21` y `:21000-21010`. | **OK** | `evidencias/SEG-05.png` |
| **CON-04** | Backup completo de contenedor (`vzdump`) | Generación de snapshot comprimido `zstd` del contenedor `104 (Servidor-FTP)` desde `pvexx`. | Archivo de respaldo íntegro almacenado en almacenamiento local de Proxmox. | Backup generado sin interrupción del servicio. | **OK** | `evidencias/CON-05.png` |
| **CON-05** | Restauración completa de contenedor LXC | Simulación de pérdida y restauración con `pct restore 104 ... --force` en `pvexx`. | Restauración funcional completa del contenedor y arranque posterior. | Restauración completada en **`14,595 s`** con estado final `running`. | **OK** | `evidencias/CON-05.png` |
| **CON-06** | Restauración de base de datos desde dump SQL | Importación de `/root/db/backup_bcn_2026-12-08.sql` (`449 KB`) en `mysql_bcn_db`. | Recuperación íntegra de esquema y registros tras corrupción lógica. | Importación completada en **`0,500 s` (`500 ms`)** verificando **`2.710`** registros. | **OK** | `evidencias/CON-06.png` |

---

### 3.3. Monitorización, Disponibilidad y Auditoría (`MON`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MON-01** | Panel centralizado de estado (`Uptime Kuma`) | Acceso a `https://educacion.local:3001/dashboard/2` desplegado en `106 (B-NCC)`. | Visibilidad en tiempo real de todos los nodos críticos de DMZ e Intranet. | 5 monitores activos (`BBDD-NCC`, `educacion.local`, `FTP-NCC`, `LDAP-NCC`, `SSH-NCC`). | **OK** | `evidencias/MON-05.png` |
| **MON-02** | Sondeo de servicios internos (BBDD y LDAP) | Comprobación TCP periódica cada 60 s contra `10.10.20.10:3306` y `10.10.20.30:389`. | Disponibilidad sostenida del `100 %` en servicios backend. | `BBDD-NCC` y `LDAP-NCC` marcados al `100 %` en verde. | **OK** | `evidencias/MON-05.png` |
| **MON-03** | Auditoría de bloqueos de cuenta en LDAP | Consulta `ldapsearch` sobre atributos operativos `pwdAccountLockedTime` y `pwdFailureTime`. | Registro auditable de intentos fallidos y marca temporal de bloqueo. | Atributos operativos registrados correctamente en el directorio `dc=educacion,dc=local`. | **OK** | `evidencias/SEG-03.png` |
| **MON-04** | Control de vigencia de certificados TLS | Inspección de fecha de expiración desde el monitor HTTPS de Uptime Kuma. | Alerta preventiva antes de caducidad y validación de vigencia actual. | Certificado válido hasta `2027-11-24` (**`350 días`** restantes). | **OK** | `evidencias/MON-05.png` |
| **MON-05** | Simulacro de caída y detección automática | Detención controlada del servidor web (`systemctl stop nginx` en `105 WEB-NCC`). | Detección de caída en `< 60 s` sin falsos positivos en el resto de servicios. | Monitor `educacion.local #2` marcado en rojo (**`Caído`**) mientras el resto sigue al `100 %`. | **OK** | `evidencias/MON-05.png` |

---

### 3.4. Rendimiento y Tiempos de Respuesta (`PER`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **PER-01** | Latencia de respuesta del portal HTTPS | Medición mediante `curl -w "%{time_total}"` y promedio 24 h en Uptime Kuma sobre `10.10.10.20`. | Tiempo de respuesta inferior a `100 ms` en red local/DMZ. | Respuesta directa en **`7,93 ms`** (promedio histórico 24 h: **`11,94 ms`**). | **OK** | `evidencias/PER-01.png` |
| **PER-02** | Rendimiento de consulta sobre MySQL 8.0 | Ejecución cronometrada (`time`) de `SELECT COUNT(*) FROM bcn_educacio.equipaments`. | Ejecución inferior a `500 ms` incluyendo sobrecarga de CLI Docker. | Consulta sobre **`2.710`** registros resuelta en **`0,113 s` (`113 ms`)**. | **OK** | `evidencias/PER-02.png` |

---

### 3.5. Seguridad, Control de Acceso y Segmentación (`SEG`)

| ID | Prueba | Procedimiento / Comando Ejecutado | Resultado Esperado | Resultado Obtenido | Estado | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SEG-01** | Protección contra fuerza bruta en LDAP | Realización de 3 intentos consecutivos de autenticación fallida contra `slapd`. | Bloqueo temporal automático de la cuenta tras alcanzar el umbral. | Cuenta bloqueada automáticamente al 3.er fallo consecutivo. | **OK** | `evidencias/SEG-03.png` |
| **SEG-02** | Autenticación centralizada de usuarios | Validación de credenciales de usuarios del dominio `dc=educacion,dc=local` vía LDAP. | Acceso concedido únicamente a usuarios válidos registrados en el árbol. | Autenticación exitosa para usuarios autorizados y denegada para inexistentes. | **OK** | `evidencias/SEG-03.png` |
| **SEG-03** | Verificación de política `ppolicy` en `slapd` | Consulta `ldapsearch -b "dc=educacion,dc=local" "(objectClass=pwdPolicy)"` en `103`. | Parámetros estrictos de bloqueo configurados en `cn=default,ou=policies`. | Confirmados **`pwdMaxFailure: 3`** y **`pwdLockoutDuration: 900`** (15 min). | **OK** | `evidencias/SEG-03.png` |
| **SEG-04** | Aislamiento de Intranet desde red externa | Escaneo `nc -zv -w 3 10.10.20.10 3306` desde cliente externo (`192.168.2.x`). | Bloqueo total de conexiones directas desde fuera hacia la subred Intranet. | `Connection timed out` (paquetes descartados por cortafuegos perimetral). | **OK** | `evidencias/SEG-04.png` |
| **SEG-05** | Servicio FTP aislado y puertos pasivos acotados | Verificación de `ftp_bcn` (`104`) en puerto `21` y rango pasivo controlado `21000-21010`. | Exposición mínima de puertos y ausencia de servicios heredados inseguros. | `vsftpd` nativo deshabilitado; contenedor `ftp_bcn` activo únicamente en puertos definidos. | **OK** | `evidencias/SEG-05.png` |
| **SEG-06** | Canal autorizado DMZ (`WEB-NCC`) → Intranet (`B-NCC`) | Prueba de conectividad TCP desde `105 (10.10.10.20)` hacia `106 (10.10.20.10:3306)`. | Flujo permitido exclusivamente para el servidor web de la DMZ. | Conexión establecida (`succeeded!`) permitiendo las consultas de la aplicación PHP. | **OK** | `evidencias/SEG-07.png` |
| **SEG-07** | Redirección forzada HTTP → HTTPS (`301`) | Petición `curl -I http://10.10.10.20` hacia `105 (WEB-NCC)`. | Redirección permanente hacia canal cifrado TLS (`443/tcp`). | Respuesta `HTTP/1.1 301 Moved Permanently` hacia `https://...`. | **OK** | `evidencias/SEG-07.png` |
| **SEG-08** | Principio de mínimo privilegio en MySQL | Acceso de la aplicación web mediante usuario dedicado `user_bcn` (sin `root` remoto). | Restricción de permisos a operaciones DML necesarias sobre `bcn_educacio`. | Autenticación remota de `root` bloqueada; acceso aplicativo restringido a su esquema. | **OK** | `evidencias/CON-02.png` |
| **SEG-09** | Contención de superficie de ataque en host `pvexx` | Revisión de puertos publicados en `pvexx` y aislamiento de contenedores no privilegiados. | Solo los servicios públicos (`80`, `443`, `21`) accesibles desde exterior. | Gestión Proxmox (`8006`) y bases de datos aisladas de acceso público no autorizado. | **OK** | `evidencias/AUT-04.png` |

---

## 4. Conclusiones y Mejoras Detectadas durante la Validación

1. **Resolución de conflictos entre servicios nativos y contenedores:** Durante la validación de `104 (Servidor-FTP)` tras restaurar el snapshot `vzdump`, se detectó que el demonio nativo `vsftpd` intentaba iniciar en segundo plano sin TLS (`ssl_enable=NO`), compitiendo con el contenedor Docker `ftp_bcn` (`fauria/vsftpd`). Se procedió a deshabilitar definitivamente el servicio nativo (`systemctl disable --now vsftpd`), garantizando la exclusividad del contenedor Docker en los puertos `21` y `21000-21010`.
2. **Estabilidad del stack web nativo:** La ejecución directa de `nginx` y `php8.3-fpm` en el contenedor LXC `105 (WEB-NCC)` reduce la sobrecarga de red y ofrece latencias sub-10 ms (`7,93 ms`), manteniendo compatibilidad total con la monitorización activa de Uptime Kuma.
