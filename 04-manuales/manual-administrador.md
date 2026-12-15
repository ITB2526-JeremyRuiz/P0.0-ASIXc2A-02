# Manual de Administración del Sistema (`P0.0.ASIXC2A-G02`)

Este documento recoge los procedimientos técnicos de operación, mantenimiento, seguridad y diagnóstico de incidencias para todos los nodos y contenedores que integran la plataforma web de gestión de equipamientos educativos (`https://educacion.local`), desplegada sobre Proxmox VE (`pvexx`).

---

## 1. Inventario de nodos y contenedores en Proxmox VE

La infraestructura está dividida en dos subredes internas (`10.10.10.0/24` para servicios frontales e infraestructura y `10.10.20.0/24` para persistencia de datos), interconectadas mediante el nodo enrutador y los servicios centrales de red.

| ID Proxmox | Tipo | Hostname / Rol | Dirección IP | Servicio principal | Puertos | Documentación asociada |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `VM 101` / `102` | KVM / LXC | `R-NCC` / DNS / DHCP | `10.10.10.1` / `10.10.20.1` | Enrutamiento inter-VLAN, NAT, `bind9`, `isc-dhcp-server` | `53`, `67-68/UDP` | Infraestructura de Red |
| `CT 103` | LXC | `LDAP-NCC` | `10.10.10.30` | OpenLDAP `slapd` (RBAC + `ppolicy`) | `389/TCP`, `636/TCP` | `03-configuracion-ldap.md` |
| `CT 104` | LXC | `Servidor-FTP` | `10.10.10.40` | Transferencia de archivos (`vsftpd` / SFTP) | `21/TCP`, `22/TCP` | `02-configuracion-servidor-ftp.md` |
| `CT 105` | LXC | `WEB-NCC` | `10.10.10.20` | Nginx (HTTPS/TLS), PHP 8.3-FPM, Portal SaaS | `80/TCP`, `443/TCP` | `01-configuracion-servidor-web.md` |
| `CT 106` | LXC | `B-NCC` | `10.10.20.10` | MariaDB / MySQL (`bcn_educacio`) | `3306/TCP` | `05-configuracion-servidor-BBDD.md` |
| `CT 107` | LXC | Monitorización | `10.10.10.50` | Uptime Kuma (supervisión de servicios) | `3001/TCP` | Documentación Uptime Kuma |

---

## 2. Administración global desde Proxmox VE (`pvexx`)

Todas las operaciones de arranque, parada, inspección y copias de seguridad a nivel de contenedor se ejecutan desde la consola del nodo anfitrión `pvexx` mediante las utilidades `pct` (contenedores LXC) y `qm` (máquinas virtuales KVM).

### 2.1. Control de estado y recursos

```bash
# Listar todos los contenedores LXC (103, 104, 105, 106, 107) y máquinas virtuales
pct list
qm list

# Iniciar, detener o reiniciar un contenedor concreto (ejemplo CT 105)
pct start 105
pct shutdown 105
pct reboot 105

# Consultar consumo de disco y memoria de los contenedores en producción
pct df 103 && pct df 104 && pct df 105 && pct df 106
pct exec 105 -- free -h

# Ejecutar un comando puntual sin abrir consola interactiva
pct exec 105 -- systemctl status nginx php8.3-fpm

# Transferir archivos desde Proxmox hacia un contenedor
pct push 105 /ruta/origen /ruta/destino
```

### 2.2. Gestión de instantáneas (*Snapshots*)

Antes de actualizar paquetes, modificar reglas de red o desplegar cambios en la aplicación web, se debe crear una instantánea del contenedor afectado:

```bash
# Crear snapshot previo a mantenimiento
pct snapshot 105 pre-cambio-$(date +%Y%m%d) --description "Estado estable previo a mantenimiento"

# Listar snapshots disponibles
pct listsnapshot 105

# Restaurar estado anterior en caso de fallo
pct rollback 105 pre-cambio-YYYYMMDD

# Eliminar snapshots antiguos
pct delsnapshot 105 pre-cambio-YYYYMMDD
```

---

## 3. Administración detallada por nodo y contenedor

### 3.1. Nodo Enrutador y Servicios Core (`R-NCC`, DNS y DHCP — `VM 101` / `102`)

Gestiona el enrutamiento entre `10.10.10.0/24` y `10.10.20.0/24`, la salida NAT a Internet, la resolución DNS interna de `educacion.local` y la asignación dinámica de direcciones IP.

* **Archivos clave:**
  * Enrutamiento y firewall: `/etc/network/interfaces`, `/etc/sysctl.conf` (`net.ipv4.ip_forward=1`), `/etc/iptables/rules.v4`.
  * DNS (`bind9`): `/etc/bind/named.conf.local`, `/etc/bind/db.educacion.local`, `/etc/bind/db.10.10`.
  * DHCP (`isc-dhcp-server`): `/etc/dhcp/dhcpd.conf`, `/var/lib/dhcp/dhcpd.leases`.
* **Operaciones habituales:**

```bash
# Verificar reenvío de paquetes IPv4 y reglas activas de NAT/Firewall
sysctl net.ipv4.ip_forward
ip route show
iptables -L -n -v
iptables -t nat -L -n -v

# Validar sintaxis y zonas DNS antes de recargar bind9
named-checkconf
named-checkzone educacion.local /etc/bind/db.educacion.local
systemctl reload bind9

# Validar sintaxis DHCP y revisar concesiones activas
dhcpd -t -cf /etc/dhcp/dhcpd.conf
systemctl restart isc-dhcp-server
tail -n 30 /var/lib/dhcp/dhcpd.leases
```

> **Recordatorio:** Tras modificar registros en `/etc/bind/db.educacion.local`, incrementar el valor `Serial` en el registro `SOA` antes de ejecutar `systemctl reload bind9`.

---

### 3.2. Contenedor Servidor de Directorio (`CT 103` — `LDAP-NCC`, `10.10.10.30`)

Centraliza la autenticación de usuarios, los grupos de control de acceso basado en roles (`cn=admins` y `cn=lectores`) y las políticas de contraseñas (`ppolicy`) bajo el árbol `dc=educacion,dc=local`.

* **Archivos clave:** `/etc/ldap/slapd.d/`, `/etc/ldap/ldap.conf`, base de datos del directorio `/var/lib/ldap/`.
* **Operaciones habituales:**

```bash
# Comprobar estado del servicio slapd y puertos 389/636
pct exec 103 -- systemctl status slapd
pct exec 103 -- ss -tulpn | grep -E ':389|:636'

# Consultar usuarios y pertenencia a grupos RBAC
ldapsearch -x -H ldap://10.10.10.30 -b "ou=users,dc=educacion,dc=local" "(objectClass=inetOrgPerson)" uid cn mail
ldapsearch -x -H ldap://10.10.10.30 -b "ou=groups,dc=educacion,dc=local" "(objectClass=groupOfNames)" cn member

# Promover un usuario al grupo de administradores
cat << 'EOF' | ldapmodify -x -H ldap://10.10.10.30 -D "cn=admin,dc=educacion,dc=local" -W
dn: cn=admins,ou=groups,dc=educacion,dc=local
changetype: modify
add: member
member: uid=<usuario>,ou=users,dc=educacion,dc=local
EOF

# Desbloquear una cuenta bloqueada por intentos fallidos (ppolicy)
cat << 'EOF' | ldapmodify -x -H ldap://10.10.10.30 -D "cn=admin,dc=educacion,dc=local" -W
dn: uid=<usuario>,ou=users,dc=educacion,dc=local
changetype: modify
delete: pwdAccountLockedTime
EOF

# Exportar copia completa del directorio en formato LDIF
pct exec 103 -- slapcat -n 1 -l /root/ldap_backup_$(date +%F).ldif
```

---

### 3.3. Contenedor Servidor FTP (`CT 104` — `Servidor-FTP`)

Proporciona servicio de transferencia de ficheros mediante `vsftpd` (con soporte TLS/FTPS y enjaulamiento `chroot` de usuarios en sus directorios personales) además de acceso administrativo SSH/SFTP.

* **Archivos clave:** `/etc/vsftpd.conf`, `/etc/vsftpd.userlist`, directorio raíz de datos `/srv/ftp/` o `/home/<usuario>/ftp`.
* **Operaciones habituales:**

```bash
# Verificar estado del servicio vsftpd y puertos en escucha
pct exec 104 -- systemctl status vsftpd
pct exec 104 -- ss -tulpn | grep -E ':21|:22'

# Crear un nuevo usuario FTP sin acceso a shell interactiva y enjaulado
pct exec 104 -- useradd -m -s /usr/sbin/nologin usuario_ftp
pct exec 104 -- passwd usuario_ftp
pct exec 104 -- bash -c 'echo "usuario_ftp" >> /etc/vsftpd.userlist'
pct exec 104 -- systemctl restart vsftpd

# Revisar registros de transferencias y accesos FTP
pct exec 104 -- tail -n 50 /var/log/vsftpd.log
```

---

### 3.4. Contenedor Servidor Web y Aplicación (`CT 105` — `WEB-NCC`, `10.10.10.20`)

Aloja el portal corporativo SaaS (`https://educacion.local`) ejecutado sobre Nginx con cifrado HTTPS/TLS y procesamiento PHP 8.3-FPM.

* **Archivos clave:**
  * Código web: `/var/www/html/index.php`, `/var/www/html/assets/css/dashboard.css`, `/var/www/html/assets/js/dashboard.js`.
  * Configuración Nginx y certificados: `/etc/nginx/sites-available/educacion.local`, `/etc/ssl/certs/educacion.local.crt`, `/etc/ssl/private/educacion.local.key`.
  * Configuración PHP: `/etc/php/8.3/fpm/php.ini`, `/etc/php/8.3/fpm/pool.d/www.conf`.
* **Operaciones habituales:**

```bash
# Validar sintaxis PHP y permisos tras actualizar el código de la aplicación
pct exec 105 -- php -l /var/www/html/index.php
pct exec 105 -- chown -R www-data:www-data /var/www/html
pct exec 105 -- find /var/www/html -type d -exec chmod 755 {} \;
pct exec 105 -- find /var/www/html -type f -exec chmod 644 {} \;

# Validar configuración Nginx y recargar servicios web
pct exec 105 -- nginx -t
pct exec 105 -- systemctl reload nginx php8.3-fpm

# Comprobar fecha de caducidad del certificado TLS
pct exec 105 -- openssl x509 -in /etc/ssl/certs/educacion.local.crt -noout -dates

# Revisar logs de acceso y errores web
pct exec 105 -- tail -n 50 /var/log/nginx/error.log
pct exec 105 -- tail -n 50 /var/log/php8.3-fpm.log
```

---

### 3.5. Contenedor Servidor de Base de Datos (`CT 106` — `B-NCC`, `10.10.20.10`)

Aloja la instancia MariaDB/MySQL con la base de datos `bcn_educacio`, compuesta por las tablas `equipaments` (catálogo geolocalizado de centros educativos) y `audit_log` (trazabilidad de operaciones CRUD).

* **Archivos clave:** `/etc/mysql/mariadb.conf.d/50-server.cnf` (`bind-address = 10.10.20.10`), `/var/lib/mysql/`, `/var/log/mysql/error.log`.
* **Operaciones habituales:**

```bash
# Comprobar estado del motor de base de datos y puerto 3306
pct exec 106 -- systemctl status mariadb
pct exec 106 -- ss -tulpn | grep 3306

# Realizar copia de seguridad comprimida de bcn_educacio
pct exec 106 -- bash -c "mysqldump --single-transaction bcn_educacio | gzip > /root/bcn_educacio_$(date +%F).sql.gz"

# Consultar las últimas 25 acciones registradas en audit_log
pct exec 106 -- mysql -e "SELECT id, created_at, username, action, target_id, details FROM bcn_educacio.audit_log ORDER BY created_at DESC LIMIT 25;"

# Detectar registros sin coordenadas válidas en el mapa
pct exec 106 -- mysql -e "SELECT id, register_id, name FROM bcn_educacio.equipaments WHERE latitude IS NULL OR longitude IS NULL OR latitude = 0 OR longitude = 0;"
```

---

### 3.6. Contenedor de Monitorización (`CT 107` — Uptime Kuma)

Supervisa de forma continua la disponibilidad HTTP(S), la caducidad del certificado TLS y el estado de los puertos TCP de los distintos contenedores de la infraestructura.

* **Archivos clave:** Directorio de aplicación `/opt/uptime-kuma/` (o volumen Docker `uptime-kuma`), base de datos interna SQLite `kuma.db`.
* **Operaciones habituales:**

```bash
# Comprobar estado del servicio (systemd o contenedor Docker interno)
pct exec 107 -- systemctl status uptime-kuma
pct exec 107 -- docker ps

# Revisar registros de actividad de Uptime Kuma
pct exec 107 -- docker logs --tail 50 uptime-kuma

# Realizar copia de seguridad de los monitores y configuración
pct exec 107 -- tar -czf /root/uptime-kuma-backup_$(date +%F).tar.gz /opt/uptime-kuma/data
```

---

## 4. Plan de copias de seguridad y recuperación

| Componente | Contenedor | Método de copia | Frecuencia | Ubicación / Comando |
| :--- | :--- | :--- | :--- | :--- |
| **Contenedores LXC completos** | `103`–`107` | `vzdump` desde `pvexx` | Semanal | `vzdump 103 104 105 106 107 --storage local --mode snapshot --compress zstd` |
| **Directorio OpenLDAP** | `CT 103` | `slapcat` LDIF | Semanal / Pre-cambios | `/root/ldap_backup_YYYY-MM-DD.ldif` en `CT 103` |
| **Archivos de transferencia** | `CT 104` | `tar` / `rsync` | Semanal | `/srv/ftp` y `/etc/vsftpd.conf` en `CT 104` |
| **Código web y certificados** | `CT 105` | `tar` / GitHub | Tras cada despliegue | `/var/www/html` y `/etc/nginx/` en `CT 105` |
| **Base de datos `bcn_educacio`** | `CT 106` | `mysqldump` comprimido | Diaria (`02:30`) | `/root/bcn_educacio_YYYY-MM-DD.sql.gz` en `CT 106` |
| **Monitores Uptime Kuma** | `CT 107` | `tar` | Mensual | `/root/uptime-kuma-backup_YYYY-MM-DD.tar.gz` en `CT 107` |

---

## 5. Matriz de diagnóstico rápido de incidencias

| Incidencia | Nodo afectado | Diagnóstico y resolución |
| :--- | :--- | :--- |
| **Sin conectividad entre `10.10.10.0/24` y `10.10.20.0/24`** | `VM 101` / `102` (`R-NCC`) | Verificar `sysctl net.ipv4.ip_forward` (`= 1`) y revisar reglas `FORWARD` en `iptables -L -n -v`. |
| **Los clientes no resuelven `educacion.local`** | `VM 101` / `102` (DNS) | Comprobar `systemctl status bind9`, validar zonas con `named-checkzone` y revisar que DHCP entrega la IP correcta de DNS. |
| **Error al subir o listar archivos en FTP** | `CT 104` (`Servidor-FTP`) | Verificar `pct exec 104 -- systemctl status vsftpd`, comprobar `/etc/vsftpd.userlist` y revisar permisos de escritura en su carpeta. |
| **Error `502 Bad Gateway` o pantalla en blanco en la web** | `CT 105` (`WEB-NCC`) | Ejecutar `pct exec 105 -- php -l /var/www/html/index.php`, reiniciar `php8.3-fpm` y revisar `/var/log/nginx/error.log`. |
| **Fallo de login LDAP con usuario válido** | `CT 103` / `CT 105` | Probar `pct exec 105 -- nc -zv 10.10.10.30 389`, verificar `LDAP_ADMIN_PW` y comprobar `pwdAccountLockedTime` del usuario. |
| **Error `SQLSTATE[HY000]` al cargar centros** | `CT 106` / `CT 105` | Verificar `pct exec 106 -- systemctl status mariadb`, revisar `bind-address` y probar `pct exec 105 -- nc -zv 10.10.20.10 3306`. |
