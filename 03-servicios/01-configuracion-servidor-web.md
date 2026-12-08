# Configuración del Servidor Web y Aplicación CRUD (`WEB-NCC`)

Este documento detalla la arquitectura, la instalación, la configuración de **Nginx 1.24.0** y **PHP 8.3-FPM**, la implementación de las operaciones CRUD, las medidas de seguridad frente a inyecciones SQL/XSS, el script de aprovisionamiento (`deploy.sh`) y los procedimientos de mantenimiento del servidor **`WEB-NCC`** (`CT 105` · `10.10.10.20`).

**Índice**

1. [Arquitectura técnica de la capa web](#1-arquitectura-técnica-de-la-capa-web)
2. [Instalación y dependencias](#2-instalación-y-dependencias)
3. [Configuración del virtual host Nginx](#3-configuración-del-virtual-host-nginx)
4. [Aplicación CRUD, autenticación y seguridad](#4-aplicación-crud-autenticación-y-seguridad)
5. [Script de despliegue automático (`deploy.sh`)](#5-script-de-despliegue-automático-deploysh)
6. [Mantenimiento y resolución de problemas](#6-mantenimiento-y-resolución-de-problemas)
7. [Limitaciones conocidas y mejoras previstas](#7-limitaciones-conocidas-y-mejoras-previstas)

---

## 1. Arquitectura Técnica de la Capa Web

| Componente | Tecnología / Versión | Configuración y rol |
| :--- | :--- | :--- |
| **Contenedor LXC** | `CT 105` (`WEB-NCC`) | Zona DMZ (`vmbr1`), IP estática `10.10.10.20/24`. |
| **Servidor web** | Nginx `1.24.0` (paquete nativo) | Escucha en el puerto `80` (redirección permanente `301` a HTTPS) y en el `443` (TLS 1.2/1.3). Sirve los ficheros estáticos y delega las peticiones `.php` en PHP-FPM mediante el socket Unix `/run/php/php8.3-fpm.sock`. |
| **Motor backend** | PHP `8.3-FPM` | Extensiones `php-mysql` (incluye `mysqli` y `pdo_mysql`) y `php-ldap`. |
| **Interfaz (UI)** | Bootstrap 5.3 + Bootstrap Icons 1.10 | Diseño responsivo con tablas adaptativas y ventanas modales. |
| **Mapa de centros** | Leaflet 1.9.4 + OpenStreetMap | Geolocalización de los equipamientos sobre el portal (ver `08-geolocalizacion-mapa-web.md`). |
| **Dominio local** | `[https://educacion.local](https://educacion.local)` | Resuelto por `dnsmasq` en `pvexx` hacia `10.10.10.20`. |
| **Base de datos** | MySQL 8.0 en `B-NCC` | Conexión a `10.10.20.10:3306` (base `bcn_educacio`, tabla `equipaments`). |
| **Autenticación** | OpenLDAP en `LDAP-NCC` | Inicio de sesión contra `10.10.10.30:389` (ver sección 4.3). |
| **Cuenta de administración** | `bchecker` | Usuario local con shell `/bin/bash` y grupo `sudo`, según el estándar del proyecto. |

---

## 2. Instalación y dependencias

Paquetes necesarios en `WEB-NCC`:

```bash
apt-get update
apt-get install -y nginx php8.3-fpm php8.3-mysql php8.3-ldap
```

Comprobación de las versiones instaladas:

```bash
nginx -v
php -v
php -m | grep -Ei 'mysqli|pdo_mysql|ldap'
ls /run/php/php8.3-fpm.sock
```

| Dependencia | Para qué se usa |
| :--- | :--- |
| `nginx` | Servidor web y proxy inverso hacia PHP-FPM. |
| `php8.3-fpm` | Ejecución nativa de la aplicación PHP con latencia sub-10 ms. |
| `php8.3-mysql` | Acceso a MySQL con `mysqli` y `pdo_mysql`. |
| `php8.3-ldap` | Autenticación y gestión de desbloqueos contra OpenLDAP. |

Los ficheros de la aplicación se despliegan en `/var/www/html`.

---

## 3. Configuración del Virtual Host Nginx

El servidor atiende en dos puertos: el `80` redirige (`301 Moved Permanently`) hacia HTTPS y el `443` sirve la aplicación cifrada. El fichero activo es `/etc/nginx/sites-available/default`. La configuración completa con certificados TLS y cabeceras de seguridad se detalla en `06-configuracion-https-tls.md`; aquí se reproduce el bloque que procesa la aplicación PHP:

```nginx
server {
    listen 443 ssl;
    server_name educacion.local www.educacion.local web-ncc 10.10.10.20 _;

    # Certificado, protocolos TLS y cabeceras de seguridad: ver 06-configuracion-https-tls.md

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

Validación y aplicación de los cambios:

```bash
nginx -t
systemctl reload nginx
```

---

## 4. Aplicación CRUD, autenticación y seguridad

### 4.1. Operaciones implementadas en `/var/www/html/index.php`

1. **Consulta y filtrado (`Read`):**
   - Búsqueda textual libre con `LIKE` sobre las columnas `name`, `address_road` y `category`.
   - Filtro combinado por distrito municipal (`district`) con contador total en tiempo real (**2.710 equipamientos educativos**).
2. **Alta de centros (`Create`):**
   - Formulario modal (`+ Añadir Equipamiento`) que inserta registros en `bcn_educacio.equipaments` (`10.10.20.10`).
3. **Edición de registros (`Update`):**
   - Ventana modal precargada con los datos del registro, codificados como JSON seguro (`JSON_HEX_APOS | JSON_HEX_QUOT | JSON_UNESCAPED_UNICODE`).
4. **Eliminación (`Delete`):**
   - Confirmación previa en JavaScript y borrado por identificador entero (`intval($_GET['id'])`).

### 4.2. Prevención de inyección SQL (SQLi) y XSS

- **Consultas preparadas:** toda interacción con MySQL usa `mysqli::prepare()` y `bind_param()`, separando la estructura SQL de los parámetros introducidos por el usuario.
- **Saneamiento de salidas HTML (anti-XSS):** las variables renderizadas pasan por `htmlspecialchars($valor, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`.
- **Codificación `utf8mb4`:** garantiza la representación íntegra de tildes y caracteres catalanes (*Escola Auró*, *Gràcia*, *Sant Martí*).

### 4.3. Autenticación con OpenLDAP

El acceso al portal exige iniciar sesión contra el directorio `dc=educacion,dc=local` alojado en `LDAP-NCC` (`10.10.10.30:389`).

- **Política de bloqueo (`ppolicy`):** tras tres intentos fallidos (`pwdMaxFailure: 3`) se bloquea la cuenta durante 15 minutos (`pwdLockoutDuration: 900`), mostrando un aviso preventivo en el último intento.
- **Desbloqueo administrativo integrado:** los usuarios con privilegios de administración (`admin`, `bchecker`) visualizan un banner de alerta en el portal con el botón **`[Desbloquear]`**, que elimina el atributo `pwdAccountLockedTime` en OpenLDAP.
- **Usuario de auditoría:** `uid=bchecker,ou=usuarios,dc=educacion,dc=local`.

La configuración del directorio está descrita en `03-servicios/03-configuracion-ldap.md`, y su validación queda recogida en las pruebas `SEG-01`, `SEG-02`, `SEG-03`, `MON-03` y `MON-04` de `02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`.

### 4.4. Conexión con la base de datos

La aplicación conecta desde la DMZ (`10.10.10.20`) hacia la Intranet (`10.10.20.10:3306`) atravesando el enrutamiento interno de `pvexx`, conforme a la matriz de segmentación definida en `02-Redes-y-seguridad/01-arquitectura-red.md`. Las credenciales de acceso a MySQL se gestionan fuera del control de versiones.

---

## 5. Script de Despliegue Automático (`deploy.sh`)

Para facilitar el aprovisionamiento reproducible del entorno de base de datos y pruebas contenerizadas, se dispone del script idempotente `deploy.sh`:

- Las contraseñas de MySQL se reciben mediante variables de entorno (`DB_ROOT_PASSWORD` y `DB_PASSWORD`) y se almacenan en un fichero `.env` con permisos restrictivos (`600`), excluido de Git mediante `.gitignore`.
- Verifica previamente la existencia de `init.sql` antes de iniciar el despliegue.
- Crea el usuario estándar de auditoría `bchecker` con privilegios `sudo` si no existe en el sistema.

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

Exclusión recomendada en `.gitignore`:

```text
.env
bcn_educacio_app/.env
```

---

## 6. Mantenimiento y Resolución de Problemas

### 6.1. Operaciones habituales

| Tarea | Comando |
| :--- | :--- |
| Validar la configuración de Nginx | `nginx -t` |
| Aplicar cambios de Nginx sin cortar el servicio | `systemctl reload nginx` |
| Reiniciar PHP-FPM | `systemctl restart php8.3-fpm` |
| Estado de los servicios | `systemctl status nginx php8.3-fpm` |
| Registro de errores de Nginx | `tail -f /var/log/nginx/error.log` |
| Registro de accesos | `tail -f /var/log/nginx/access.log` |
| Copia de seguridad del contenedor | `vzdump 105 --mode snapshot --compress zstd --storage local` (desde `pvexx`) |

### 6.2. Resolución de problemas

| Síntoma | Causa probable | Comprobación y solución |
| :--- | :--- | :--- |
| `502 Bad Gateway` | PHP-FPM parado o ruta del socket incorrecta | `systemctl status php8.3-fpm` y `ls /run/php/`. La directiva `fastcgi_pass` debe apuntar a `unix:/run/php/php8.3-fpm.sock`. |
| Se descarga el `.php` en lugar de ejecutarse | Falta el bloque `location ~ \.php$` | Revisar `/etc/nginx/sites-available/default` y ejecutar `nginx -t`. |
| `404 Not Found` en la raíz | Falta `index.php` o la directiva `try_files` está mal escrita | Comprobar `/var/www/html` y que `try_files` lleve espacios (`$uri$uri/ =404`). |
| Error de conexión a la base de datos | `B-NCC` caído, ruta o regla de cortafuegos | Desde `WEB-NCC`: `nc -zv 10.10.20.10 3306`. Revisar el enrutamiento inter-subred en `pvexx`. |
| No se puede iniciar sesión | `LDAP-NCC` inaccesible o cuenta bloqueada | `nc -zv 10.10.10.30 389` y consultar `pwdAccountLockedTime` con `ldapsearch` (o desbloquear desde el panel admin). |
| `educacion.local` no resuelve | DNS del cliente | `nslookup educacion.local` debe devolver `10.10.10.20`; revisar `dnsmasq` en `pvexx`. |
| Caracteres extraños (*mojibake*) | Conexión sin `utf8mb4` | Comprobar `mysqli_set_charset($conn, 'utf8mb4')` en la aplicación. |

---

## 7. Limitaciones Conocidas y Mejoras Previstas

1. **HTTPS implementado con certificado autofirmado** (ver `06-configuracion-https-tls.md`). Como evolución futura en entorno público se contempla el uso de certificados emitidos por una CA reconocida (Let's Encrypt) y cifrado TLS extremo a extremo hacia `LDAP-NCC` (LDAPS `636/tcp`) y `B-NCC`.
2. **Borrado mediante petición `GET`.** Sustituir el borrado por parámetro `?id=` por peticiones `POST` protegidas con tokens anti-CSRF y validación estricta de rol en servidor.
3. **Cabeceras de seguridad HTTP adicionales.** Complementar `X-Frame-Options` y `X-Content-Type-Options` con políticas estrictas de `Content-Security-Policy` y `Strict-Transport-Security`.
4. **Gestión externa de credenciales.** Mantener todas las contraseñas de producción en ficheros `.env` fuera del repositorio Git.
