# Configuración del Servidor Web y Aplicación CRUD (`WEB-NCC`)

Este documento técnico detalla la arquitectura de red y software, la instalación de dependencias, la configuración del servidor **Nginx 1.24.0** y **PHP 8.3-FPM**, el funcionamiento interno de la aplicación web institucional (operaciones CRUD, control de acceso basado en roles sobre OpenLDAP, analítica visual en tiempo real, exportación de datos y registro de auditoría), las medidas de seguridad implementadas, el despliegue automatizado (`deploy.sh`) y los procedimientos de operación y resolución de incidencias del contenedor **`WEB-NCC`** (`CT 105` · `10.10.10.20`).

**Índice**

1. [Arquitectura técnica de la capa web](#1-arquitectura-técnica-de-la-capa-web)
2. [Instalación y dependencias del sistema](#2-instalación-y-dependencias-del-sistema)
3. [Configuración del virtual host Nginx](#3-configuración-del-virtual-host-nginx)
4. [Aplicación CRUD, RBAC, analítica, auditoría y seguridad](#4-aplicación-crud-rbac-analítica-auditoría-y-seguridad)
5. [Script de despliegue automático (`deploy.sh`)](#5-script-de-despliegue-automático-deploysh)
6. [Mantenimiento y resolución de problemas](#6-mantenimiento-y-resolución-de-problemas)
7. [Limitaciones conocidas y mejoras previstas](#7-limitaciones-conocidas-y-mejoras-previstas)

---

## 1. Arquitectura Técnica de la Capa Web

El servidor `WEB-NCC` actúa como capa de presentación y lógica de negocio del portal educativo, desacoplando el acceso público/cliente (ubicado en la zona DMZ) de los servicios críticos de persistencia (ubicados en la Intranet).

| Componente | Tecnología / Versión | Configuración, ubicación y rol en la infraestructura |
| :--- | :--- | :--- |
| **Contenedor LXC** | `CT 105` (`WEB-NCC`) | Desplegado sobre el hipervisor Proxmox (`pvexx`), conectado a la red DMZ (`vmbr1`) con dirección IP estática `10.10.10.20/24`. |
| **Servidor web** | Nginx `1.24.0` (paquete nativo) | Escucha en el puerto `80/tcp` (aplicando redirección permanente `301` hacia HTTPS) y en el puerto `443/tcp` (cifrado TLS 1.2/1.3). Sirve recursos estáticos y delega el procesamiento dinámico `.php` en PHP-FPM a través del socket Unix `/run/php/php8.3-fpm.sock`. |
| **Motor backend** | PHP `8.3-FPM` | Ejecuta el controlador único `/var/www/html/index.php` mediante procesos dedicados. Incorpora las extensiones `php-mysql` (`mysqli` y `pdo_mysql`) y `php-ldap`. |
| **Interfaz de usuario (UI)** | Bootstrap 5.3 + Bootstrap Icons 1.10 | Maquetación responsiva basada en componentes modales, tarjetas colapsables y tablas adaptativas. |
| **Analítica visual** | Chart.js 4.4 | Renderiza gráficos interactivos en el navegador del cliente para analizar la distribución de centros por distrito y categoría. |
| **Geolocalización** | Leaflet 1.9.4 + OpenStreetMap | Mapa interactivo sincronizado con los filtros activos de búsqueda para ubicar cada centro por latitud y longitud (ver `08-geolocalizacion-mapa-web.md`). |
| **Resolución de nombres** | `[https://educacion.local](https://educacion.local)` | Dominio institucional interno resuelto mediante `dnsmasq` en `pvexx` hacia `10.10.10.20`. |
| **Base de datos** | MySQL 8.0 en `B-NCC` | Comunicación por red interna hacia `10.10.20.10:3306` sobre la base de datos `bcn_educacio` (tablas `equipaments` y `audit_log`). |
| **Identidad y RBAC** | OpenLDAP en `LDAP-NCC` | Autenticación centralizada y autorización por grupos (`cn=admins` y `cn=usuarios`) contra `10.10.10.30:389` (ver sección 4.2). |
| **Cuenta de administración** | `bchecker` | Usuario estándar de auditoría y administración local con intérprete `/bin/bash` y pertenencia al grupo `sudo`. |

---

## 2. Instalación y Dependencias del Sistema

Para levantar el entorno de ejecución web nativo en Debian/Ubuntu dentro del contenedor `105`, se instalan el servidor Nginx, el gestor de procesos FastCGI de PHP 8.3 y los conectores nativos de MySQL y LDAP:

```bash
apt-get update
apt-get install -y nginx php8.3-fpm php8.3-mysql php8.3-ldap
```

Comprobación del estado de los binarios, módulos activos y disponibilidad del socket de comunicación entre Nginx y PHP-FPM:

```bash
nginx -v
php -v
php -m | grep -Ei 'mysqli|pdo_mysql|ldap'
ls -l /run/php/php8.3-fpm.sock
```

| Paquete | Función técnica |
| :--- | :--- |
| `nginx` | Servidor HTTP/HTTPS de alto rendimiento y proxy inverso FastCGI hacia PHP-FPM. |
| `php8.3-fpm` | Intérprete PHP gestionado como servicio `systemd` independiente, ofreciendo tiempos de respuesta inferiores a 10 ms. |
| `php8.3-mysql` | Controladores nativos para ejecutar consultas preparadas y transacciones sobre `B-NCC`. |
| `php8.3-ldap` | Funciones de enlace (`ldap_bind`), búsqueda en árbol DIT (`ldap_search`) y modificación de atributos (`ldap_mod_del`) contra `LDAP-NCC`. |

---

## 3. Configuración del Virtual Host Nginx

El servidor atiende en dos puertos: el puerto `80` fuerza el salto cifrado (`301 Moved Permanently`) hacia HTTPS y el puerto `443` sirve la aplicación protegida. El fichero de configuración activo es `/etc/nginx/sites-available/default`. El detalle completo de generación de certificados TLS y cabeceras de seguridad se recoge en `06-configuracion-https-tls.md`; a continuación se muestra el bloque encargado de enrutar las peticiones hacia PHP-FPM:

```nginx
server {
    listen 443 ssl;
    server_name educacion.local www.educacion.local web-ncc 10.10.10.20 _;

    # Certificado SSL, protocolos TLS y cabeceras de seguridad: ver 06-configuracion-https-tls.md

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

Validación sintáctica y recarga en caliente sin interrupción de servicio:

```bash
nginx -t
systemctl reload nginx
```

---

## 4. Aplicación CRUD, RBAC, Analítica, Auditoría y Seguridad

La lógica completa del portal se centraliza en `/var/www/html/index.php`, estructurada en cinco capas funcionales.

### 4.1. Operaciones CRUD, filtrado, paginación y exportación CSV

1. **Consulta, filtrado multicriterio y paginación (`Read`):**
   - **Búsqueda textual libre:** filtra simultáneamente mediante cláusulas `LIKE` sobre los campos `name` (nombre del centro), `address_road` (vía) y `category` (tipología).
   - **Filtros combinados:** permite acotar los resultados por distrito municipal (`district`) y categoría (`category`), recalculando en tiempo real el contador total de registros (**2.710 equipamientos educativos** en base) frente al subconjunto filtrado.
   - **Paginación en servidor:** divide el listado en bloques de **25 registros por página** (`LIMIT` y `OFFSET` parametrizados), manteniendo en los enlaces de navegación los filtros activos y sincronizando los puntos mostrados en el mapa interactivo Leaflet.
   - **Exportación CSV (`?export=csv`):** genera dinámicamente un fichero descargable con todos los registros que cumplen los filtros activos. Incluye cabecera de codificación `UTF-8 BOM` (`\xEF\xBB\xBF`) y separador por punto y coma (`;`) para garantizar la correcta visualización de tildes y caracteres catalanes al abrirse directamente en Microsoft Excel o LibreOffice Calc.
2. **Panel analítico dinámico (`Chart.js`):**
   - Integra dos gráficos interactivos alimentados desde las consultas agregadas de MySQL: un **gráfico de barras** con el volumen de equipamientos por distrito municipal y un **gráfico de anillo (*doughnut*)** con el reparto por tipología de centro. Ambos gráficos se recalculan automáticamente al aplicar cualquier filtro de búsqueda.
3. **Alta de equipamientos (`Create` — exclusivo `admins`):**
   - Formulario modal (`+ Añadir Equipamiento`) que valida los campos obligatorios e inserta el nuevo centro en `bcn_educacio.equipaments` (`10.10.20.10`), disparando inmediatamente el registro de auditoría `CREATE`.
4. **Edición de equipamientos (`Update` — exclusivo `admins`):**
   - Ventana modal precargada con los datos actuales de la fila seleccionada, serializados desde PHP como JSON seguro (`JSON_HEX_APOS | JSON_HEX_QUOT | JSON_UNESCAPED_UNICODE`) para evitar roturas de atributos HTML. Al guardar, actualiza el registro y genera un evento `UPDATE` en `audit_log`.
5. **Eliminación de equipamientos (`Delete` — exclusivo `admins`):**
   - Solicita confirmación previa mediante diálogo JavaScript en el cliente, verifica el rol en servidor, consulta previamente el nombre y código del centro para conservar su trazabilidad, ejecuta el borrado por identificador entero (`intval($_GET['id'])`) y registra el evento `DELETE` en `audit_log`.

### 4.2. Autenticación y Control de Acceso Basado en Roles (RBAC) con OpenLDAP

El acceso al portal requiere autenticación obligatoria contra el directorio `dc=educacion,dc=local` alojado en `LDAP-NCC` (`10.10.10.30:389`).

Tras validar la contraseña del usuario mediante `ldap_bind()`, la aplicación consulta los grupos `posixGroup` bajo la rama `ou=grupos,dc=educacion,dc=local` comprobando el atributo `memberUid` (o el `gidNumber` principal de la entrada del usuario) para determinar su nivel de autorización tanto en la interfaz visual como en el control de peticiones del backend:

| Perfil en el portal | Grupo LDAP (`ou=grupos`) | `gidNumber` | Capacidades y restricciones aplicadas |
| :--- | :--- | :--- | :--- |
| **Admin CRUD** | `cn=admins` | `10000` | Acceso total: consulta, filtrado, exportación CSV, alta, edición y borrado de centros; desbloqueo de cuentas LDAP bloqueadas; visualización del historial de auditoría CRUD. |
| **Solo Consulta** | `cn=usuarios` | `10001` | Acceso de lectura: consulta, búsqueda multicriterio, gráficos Chart.js, mapa Leaflet y exportación CSV. Los botones de escritura se ocultan en la interfaz y cualquier petición de alta, edición o borrado es rechazada en el servidor. |

Asimismo, la integración con OpenLDAP incorpora control de intrusiones y autoservicio administrativo:

- **Política de bloqueo (`ppolicy`):** tras **3 intentos fallidos consecutivos** (`pwdMaxFailure: 3`), el directorio bloquea la cuenta durante **15 minutos** (`pwdLockoutDuration: 900`), mostrando en la pantalla de login un aviso preventivo al alcanzar el segundo fallo y un mensaje de bloqueo en el tercero.
- **Desbloqueo integrado para administradores:** cuando un usuario perteneciente a `cn=admins` inicia sesión y existen cuentas bloqueadas en el directorio (`pwdAccountLockedTime=*`), el portal muestra una alerta superior con el botón **`[Desbloquear]`**, que ejecuta `ldap_mod_del()` sobre el atributo `pwdAccountLockedTime` del usuario afectado.
- **Cuenta técnica de auditoría:** `uid=bchecker,ou=usuarios,dc=educacion,dc=local`.

La configuración completa del servicio de directorio se detalla en `03-servicios/03-configuracion-ldap.md` y su batería de pruebas funcionales en `02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`.

### 4.3. Registro de Auditoría CRUD (*Audit Log*)

Para garantizar la trazabilidad y no repudio de las modificaciones realizadas sobre el inventario de centros educativos, toda operación de escritura (`CREATE`, `UPDATE` o `DELETE`) invoca la función `registrar_auditoria()`, almacenando el detalle de la acción en la tabla `bcn_educacio.audit_log` del servidor `B-NCC` (`10.10.20.10`):

```sql
CREATE TABLE IF NOT EXISTS audit_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario_ldap VARCHAR(64) NOT NULL,
    accion ENUM('CREATE', 'UPDATE', 'DELETE') NOT NULL,
    equipamiento_id INT NULL,
    detalle VARCHAR(255) NOT NULL,
    ip_origen VARCHAR(45) NOT NULL,
    fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- **Información auditada:** guarda el `uid` de OpenLDAP de la sesión activa (`$_SESSION['ldap_user']`), el tipo de operación realizada, el identificador y nombre del equipamiento afectado, la dirección IP de origen del cliente y la marca temporal exacta.
- **Visualización en el portal:** los usuarios del grupo `cn=admins` disponen de la tarjeta desplegable **Registro de Auditoría CRUD (Últimas 10 operaciones)** ubicada en la parte superior del panel principal (inmediatamente debajo de la barra de sesión del usuario), mientras que para los usuarios de `cn=usuarios` este módulo permanece completamente oculto.

### 4.4. Prevención de inyección SQL (SQLi), XSS y gestión de sesión

- **Consultas preparadas (`Prepared Statements`):** todas las sentencias SQL (búsquedas filtradas, paginación, operaciones CRUD e inserciones en `audit_log`) se ejecutan mediante `mysqli::prepare()` y `bind_param()`, neutralizando cualquier intento de inyección SQL.
- **Escapado de salida HTML (anti-XSS):** todos los datos procedentes de la base de datos, del directorio LDAP o de parámetros URL se renderizan mediante `htmlspecialchars($valor, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`.
- **Integridad de caracteres (`utf8mb4`):** la conexión fuerza el juego de caracteres `utf8mb4` para preservar correctamente tildes, diéresis y caracteres propios del catalán (*Escola Auró*, *Gràcia*, *Sant Martí*).
- **Aislamiento de red:** el tráfico entre `WEB-NCC` (`10.10.10.20`, DMZ) y `B-NCC` (`10.10.20.10:3306`, Intranet) atraviesa exclusivamente el enrutamiento controlado del nodo Proxmox (`pvexx`), siguiendo la matriz de segmentación de `02-Redes-y-seguridad/01-arquitectura-red.md`.

---

## 5. Script de Despliegue Automático (`deploy.sh`)

Para garantizar el aprovisionamiento reproducible y seguro de la capa de base de datos contenerizada, se dispone del script idempotente `deploy.sh`:

- **Gestión segura de secretos:** recibe las contraseñas de MySQL a través de variables de entorno (`DB_ROOT_PASSWORD` y `DB_PASSWORD`) y las vuelca en un fichero `.env` con permisos restrictivos (`600`), excluido del control de versiones mediante `.gitignore`.
- **Validación de prerrequisitos:** comprueba la existencia previa del volcado inicial `init.sql` antes de levantar el contenedor.
- **Estandarización de cuentas:** crea el usuario `bchecker` con intérprete `/bin/bash` y permisos `sudo` si aún no existe en el sistema.

```bash
#!/bin/bash
# ==============================================================================
# Script de despliegue automático para el proyecto BCN Educación
# Uso:
#   export DB_ROOT_PASSWORD='...' DB_PASSWORD='...'
#   sudo -E ./deploy.sh
# ==============================================================================

set -euo pipefail

: "${DB_ROOT_PASSWORD:?Define la variable DB_ROOT_PASSWORD}"
: "${DB_PASSWORD:?Define la variable DB_PASSWORD}"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_DIR="bcn_educacio_app"

echo "1. Instalando dependencias del sistema..."
apt-get update
apt-get install -y docker.io docker-compose-v2 python3 python3-pip python3-pandas curl

echo "2. Creando el usuario estándar bchecker (si no existe)..."
if ! id bchecker >/dev/null 2>&1; then
    useradd -m -s /bin/bash bchecker
    echo "bchecker:bchecker121" | chpasswd
    usermod -aG sudo bchecker
fi

echo "3. Creando estructura de directorios..."
mkdir -p "$PROJECT_DIR/html"
cd "$PROJECT_DIR"

if [ ! -f "$SCRIPT_DIR/init.sql" ]; then
    echo "ERROR: falta $SCRIPT_DIR/init.sql" >&2
    exit 1
fi
cp "$SCRIPT_DIR/init.sql" ./init.sql
[ -d "$SCRIPT_DIR/html" ] && cp -r "$SCRIPT_DIR/html/." ./html/

echo "4. Guardando credenciales en .env (permisos 600)..."
install -m 600 /dev/null .env
cat > .env << EOF
DB_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
DB_PASSWORD=${DB_PASSWORD}
EOF

echo "5. Generando docker-compose.yml de base de datos..."
cat << 'EOF' > docker-compose.yml
services:
  db:
    image: mysql:8.0
    container_name: mysql_bcn_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: bcn_educacio
      MYSQL_USER: user_bcn
      MYSQL_PASSWORD: ${DB_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

volumes:
  db_data:
EOF

echo "6. Desplegando contenedor MySQL con Docker Compose..."
docker compose up -d
docker compose ps
echo "¡Despliegue finalizado con éxito!"
```

Exclusión obligatoria en `.gitignore`:

```text
.env
bcn_educacio_app/.env
```

---

## 6. Mantenimiento y Resolución de Problemas

### 6.1. Comandos habituales de administración

| Operación | Comando |
| :--- | :--- |
| Verificar sintaxis PHP antes de aplicar cambios | `php -l /var/www/html/index.php` |
| Validar la configuración de Nginx | `nginx -t` |
| Recargar Nginx sin cortar conexiones activas | `systemctl reload nginx` |
| Reiniciar el pool de procesos PHP-FPM | `systemctl restart php8.3-fpm` |
| Comprobar estado de los servicios web | `systemctl status nginx php8.3-fpm` |
| Monitorizar errores de Nginx / PHP en tiempo real | `tail -f /var/log/nginx/error.log` |
| Monitorizar accesos HTTP/HTTPS | `tail -f /var/log/nginx/access.log` |
| Consultar el histórico completo de auditoría en MySQL | `docker exec -i mysql_bcn_db mysql -u root -p -e "SELECT * FROM bcn_educacio.audit_log ORDER BY id DESC;"` |
| Realizar snapshot de respaldo del contenedor `105` | `vzdump 105 --mode snapshot --compress zstd --storage local` (ejecutado en `pvexx`) |

### 6.2. Guía de diagnóstico y resolución de incidencias

| Síntoma observado | Causa probable | Diagnóstico y solución |
| :--- | :--- | :--- |
| `502 Bad Gateway` o respuesta vacía (`HTTP 500`) | Servicio PHP-FPM detenido, ruta del socket incorrecta o error sintáctico en `index.php` | Ejecutar `php -l /var/www/html/index.php`, verificar `systemctl status php8.3-fpm` y confirmar que `fastcgi_pass` apunta a `unix:/run/php/php8.3-fpm.sock`. |
| El navegador descarga `index.php` como fichero | Falta o está comentado el bloque `location ~ \.php$` | Revisar `/etc/nginx/sites-available/default`, validar con `nginx -t` y recargar Nginx. |
| `404 Not Found` al acceder a la raíz | Ausencia de `index.php` o error de sintaxis en `try_files` | Comprobar permisos en `/var/www/html` (`www-data:www-data`) y revisar `try_files $uri $uri/ =404;`. |
| Un administrador entra con rol `Solo Consulta` | El `uid` del usuario no figura como `memberUid` en `cn=admins` | Comprobar mediante `ldapsearch -x -b "cn=admins,ou=grupos,dc=educacion,dc=local"` que el usuario está correctamente asignado al grupo `admins` (`gidNumber: 10000`). |
| Error de conexión con la base de datos | Contenedor MySQL en `B-NCC` detenido o bloqueo de enrutamiento entre subredes | Desde `WEB-NCC`, probar conectividad TCP con `nc -zv 10.10.20.10 3306` y verificar el estado del contenedor en `B-NCC`. |
| Fallo de inicio de sesión o cuenta bloqueada | Servicio `slapd` inaccesible o bloqueo activo por `ppolicy` | Verificar `nc -zv 10.10.10.30 389` y consultar `pwdAccountLockedTime` en OpenLDAP (o desbloquear desde el panel administrativo web). |
| `educacion.local` no resuelve en el cliente | Configuración DNS del equipo cliente o servicio `dnsmasq` detenido | Ejecutar `nslookup educacion.local` (debe devolver `10.10.10.20`) y revisar `dnsmasq` en `pvexx`. |
| Caracteres corruptos (*mojibake*) | Conexión establecida sin juego de caracteres `utf8mb4` | Verificar que `mysqli_set_charset($mysqli, 'utf8mb4')` se ejecuta inmediatamente tras abrir la conexión. |

---

## 7. Limitaciones Conocidas y Mejoras Previstas

1. **Certificado TLS autofirmado en entorno interno** (ver `06-configuracion-https-tls.md`). En un despliegue expuesto a Internet se sustituiría por certificados emitidos por una Autoridad de Certificación pública (Let's Encrypt) y se habilitaría cifrado TLS extremo a extremo hacia `LDAP-NCC` (LDAPS `636/tcp`) y `B-NCC`.
2. **Operación de borrado mediante petición `GET`.** Aunque actualmente está restringida al rol `cn=admins` en el servidor y auditada en `audit_log`, como mejora de endurecimiento se plantea migrar el borrado por parámetro `?id=` hacia peticiones `POST` protegidas con tokens anti-CSRF (`$_SESSION['csrf_token']`).
3. **Cabeceras de seguridad HTTP adicionales.** Complementar `X-Frame-Options` y `X-Content-Type-Options` con políticas explícitas de `Content-Security-Policy` (CSP) y `Strict-Transport-Security` (HSTS).
4. **Externalización completa de secretos.** Mantener todas las credenciales de base de datos y enlace LDAP en ficheros `.env` con permisos `600` fuera del repositorio Git.
