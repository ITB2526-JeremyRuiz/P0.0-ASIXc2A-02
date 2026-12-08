# Configuración del Servidor de Transferencia de Ficheros (`Servidor-FTP` / `F-NCC`)

Este documento describe el despliegue, la resolución de conflictos de puertos, la configuración de red pasiva, la validación y el mantenimiento del servidor de transferencia de archivos **`Servidor-FTP`** (alias DNS `f-ncc`), alojado en el contenedor **`CT 104`** dentro de la Zona Desmilitarizada (**DMZ — `10.10.10.40/24`**).

**Índice**

1. [Especificaciones del servicio](#1-especificaciones-del-servicio)
2. [Requisitos previos y resolución de conflictos de puerto](#2-requisitos-previos-y-resolución-de-conflictos-de-puerto)
3. [Despliegue mediante Docker Compose](#3-despliegue-mediante-docker-compose)
4. [Puesta en marcha y verificación](#4-puesta-en-marcha-y-verificación)
5. [Validación y pruebas del servicio](#5-validación-y-pruebas-del-servicio)
6. [Mantenimiento y resolución de problemas](#6-mantenimiento-y-resolución-de-problemas)
7. [Limitaciones conocidas y mejoras previstas](#7-limitaciones-conocidas-y-mejoras-previstas)

---

## 1. Especificaciones del Servicio

| Parámetro | Valor |
| :--- | :--- |
| **Contenedor LXC** | `CT 104` (`Servidor-FTP`) |
| **Ubicación de red** | Zona DMZ (`vmbr1`), IP estática `10.10.10.40/24`, puerta de enlace `10.10.10.1` |
| **Resolución DNS** | `servidor-ftp` / `f-ncc` → `10.10.10.40`, resuelto por `dnsmasq` en `pvexx` |
| **Motor FTP** | Imagen Docker `fauria/vsftpd`, contenedor `ftp_bcn` |
| **Modo de transferencia** | Pasivo: puerto de control TCP `21` y rango de datos acotado TCP `21000-21010` |
| **Usuario de pruebas** | `bchecker` (credencial gestionada localmente mediante variables de entorno) |
| **Persistencia** | Volumen Docker `ftp_data`, montado en `/home/vsftpd/bchecker` |

**Alcance del acceso y segmentación.** El servicio FTP es accesible desde la red de clientes (`192.168.2.0/24`, mediante la ruta estática inyectada por la Opción DHCP 121) y desde la propia DMZ. No existe redirección (`DNAT`) del puerto `21` en `pvexx` hacia el exterior, acotando la superficie de exposición únicamente a los puertos web (`80` y `443`). Asimismo, `Servidor-FTP` dispone de conectividad interna autorizada hacia el servidor de base de datos `B-NCC` (`10.10.20.10:3306`) para procesos de intercambio y carga de datos.

---

## 2. Requisitos previos y resolución de conflictos de puerto

### 2.1. Dependencias y anidación LXC

Paquetes necesarios dentro del contenedor `CT 104`:

```bash
apt-get update
apt-get install -y docker.io docker-compose-v2
```

Para ejecutar Docker dentro de un contenedor LXC de Proxmox VE, la característica de anidación (`nesting=1`) debe estar habilitada en el nodo `pvexx`:

```bash
pct config 104 | grep features
# Esperado: features: nesting=1
```

La configuración de red de este nodo se detalla en `../02-Redes-y-seguridad/01-arquitectura-red.md` (sección 4.2).

### 2.2. Deshabilitación del demonio nativo `vsftpd`

Durante las pruebas de contingencia y restauración (`vzdump`), se detectó que la plantilla base del sistema incluía un servicio nativo `vsftpd` que ocupaba el puerto `21/tcp` en segundo plano, impidiendo el arranque del contenedor Docker `ftp_bcn`. Para garantizar la exclusividad del contenedor y evitar conflictos de puertos, se detuvo y deshabilitó el servicio nativo:

```bash
systemctl disable --now vsftpd
systemctl status vsftpd
```

---

## 3. Despliegue mediante Docker Compose

Fichero `docker-compose.yml` utilizado para desplegar el contenedor `ftp_bcn`:

```yaml
services:
  ftp:
    image: fauria/vsftpd
    container_name: ftp_bcn
    hostname: Servidor-FTP
    restart: unless-stopped
    environment:
      FTP_USER: bchecker
      FTP_PASSWORD: ${FTP_PASSWORD:?Define FTP_PASSWORD en el entorno antes de desplegar}
      PASV_ADDRESS: 10.10.10.40
      PASV_MIN_PORT: 21000
      PASV_MAX_PORT: 21010
      LOG_STDOUT: "YES"
    ports:
      - "21:21"
      - "21000-21010:21000-21010"
    volumes:
      - ftp_data:/home/vsftpd

volumes:
  ftp_data:
```

**Justificación del modo pasivo acotado.** En el modo pasivo es el cliente quien inicia las conexiones de datos hacia el servidor. `PASV_ADDRESS` debe coincidir con la dirección IP real de `Servidor-FTP` en la DMZ (`10.10.10.40`), alcanzable desde la red de clientes. Acotar el rango a 11 puertos (`21000-21010`) minimiza la superficie de exposición en el cortafuegos.

---

## 4. Puesta en marcha y verificación

### 4.1. Despliegue y comprobación de puertos en `CT 104`

```bash
# Iniciar el contenedor vsftpd en segundo plano
docker compose up -d

# Verificar que el contenedor está activo
docker ps

# Comprobar los puertos en escucha (21 y rango pasivo 21000-21010)
ss -tlnp | grep -E ':(21|2100[0-9]|21010)\b'
```

### 4.2. Validación desde estaciones cliente

**`CLI-LINUX`:**

```bash
# Resolución DNS y conectividad ICMP
ping -c 3 f-ncc

# Fichero de prueba y sesión FTP interactiva en modo pasivo
echo "prueba Servidor-FTP" > datos_prueba.txt
ftp 10.10.10.40
# Usuario: bchecker
# ftp> passive
# ftp> ls
# ftp> put datos_prueba.txt
# ftp> get datos_prueba.txt copia_descargada.txt
# ftp> bye
```

**`CLI-WIN`:** el cliente heredado `ftp.exe` de la línea de comandos de Windows no soporta el modo pasivo (`PASV`), por lo que el listado de directorios fallará. Debe utilizarse un cliente compatible con modo pasivo como **FileZilla**, **WinSCP** o el Explorador de archivos (`ftp://10.10.10.40`).

---

## 5. Validación y pruebas del servicio

Todas las pruebas funcionales, de persistencia, contingencia y seguridad del servicio FTP han sido ejecutadas y documentadas con sus correspondientes evidencias gráficas en `../02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`:

| ID | Prueba | Procedimiento / Verificación | Resultado Obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AUT-02** | Persistencia del contenedor Docker | Política `restart: unless-stopped` en `ftp_bcn` tras reinicio del LXC `104`. | Contenedor `ftp_bcn` levantado automáticamente (`Up`). | [Ver captura 07](../02-Redes-y-seguridad/evidencias/07_ftp_contenedor_docker_activo.png) | **OK** |
| **CON-03** | Eliminación de conflicto de puertos | Deshabilitación de `vsftpd` nativo (`systemctl disable --now vsftpd`). | Contenedor `ftp_bcn` operando en exclusiva en `:21` y `:21000-21010`. | [Ver captura 07](../02-Redes-y-seguridad/evidencias/07_ftp_contenedor_docker_activo.png) | **OK** |
| **CON-04** | Backup completo de contenedor (`vzdump`) | Ejecución de `vzdump 104 --mode snapshot --compress zstd` en `pvexx`. | Respaldo íntegro de `623 MB` generado en `18 s`. | [Ver captura 17a](../02-Redes-y-seguridad/evidencias/17_backup_y_restore_contenedor_lxc.png) | **OK** |
| **CON-05** | Restauración completa del LXC `104` | Ejecución de `pct restore 104 ... --storage local-lvm --force`. | Restauración completada en `14,674 s` (`455 MiB/s`) y estado `running`. | [Ver captura 17b](../02-Redes-y-seguridad/evidencias/17_backup_y_restore_contenedor_lxc2.png) | **OK** |
| **SEG-05** | Aislamiento y puertos pasivos acotados | Inspección de procesos y puertos publicados en `CT 104`. | Exposición estricta de `21/tcp` y `21000-21010/tcp`. | [Ver captura 07](../02-Redes-y-seguridad/evidencias/07_ftp_contenedor_docker_activo.png) | **OK** |
| **SEG-08** | Conectividad autorizada FTP → BBDD | Prueba `nc -zv -w 3 10.10.20.10 3306` desde `Servidor-FTP`. | Conexión establecida (`succeeded!`) hacia MySQL en Intranet. | [Ver captura 08](../02-Redes-y-seguridad/evidencias/08_ftp_conectividad_hacia_bbdd.png) | **OK** |
| **MON-01** | Monitorización activa de disponibilidad | Sondeo periódico desde `Uptime Kuma` (`FTP-NCC`). | Disponibilidad sostenida del `100 %` en el panel centralizado. | [Ver captura 18](../02-Redes-y-seguridad/evidencias/18_monitorizacion_uptime_kuma_operativo.png) | **OK** |

---

## 6. Mantenimiento y resolución de problemas

### 6.1. Operaciones habituales

| Tarea | Comando |
| :--- | :--- |
| Estado del contenedor | `docker ps` |
| Registro de actividad del servicio | `docker logs -f ftp_bcn` |
| Reiniciar el servicio | `docker compose restart` |
| Actualizar la imagen Docker | `docker compose pull && docker compose up -d` |
| Copia de seguridad completa (desde `pvexx`) | `vzdump 104 --mode snapshot --compress zstd --storage local` |

El volumen persistente `ftp_data` queda incluido íntegramente dentro de las copias de seguridad `vzdump` del contenedor `CT 104`.

### 6.2. Resolución de problemas

| Síntoma | Causa probable | Comprobación y solución |
| :--- | :--- | :--- |
| Error `Bind for 0.0.0.0:21 failed: port is already allocated` | El servicio nativo `vsftpd` está ocupando el puerto `21` | Ejecutar `systemctl disable --now vsftpd` y volver a lanzar `docker compose up -d`. |
| Tiempo de espera al conectar al puerto `21` | Ruta o contenedor detenido | Comprobar `ping f-ncc`, verificar la ruta `10.10.10.0/24` vía `192.168.2.1` en el cliente y revisar `docker ps` en `CT 104`. |
| El login funciona, pero `ls` o `put` dan `425 Can't open data connection` | Rango pasivo bloqueado o `PASV_ADDRESS` incorrecta | Verificar `PASV_ADDRESS=10.10.10.40` y comprobar que `21000-21010` están en escucha (`ss -tlnp`). |
| `530 Login incorrect` | Usuario o contraseña distintos de los definidos | Revisar `FTP_USER` y `FTP_PASSWORD` en el entorno y recrear el contenedor (`docker compose up -d --force-recreate`). |
| Falla solo desde clientes Windows CLI | `ftp.exe` no soporta modo pasivo | Utilizar FileZilla, WinSCP o el Explorador de archivos de Windows. |

---

## 7. Limitaciones Conocidas y Mejoras Previstas

1. **Cifrado de canal mediante FTPS o SFTP:** El protocolo FTP estándar transmite credenciales y datos en texto plano dentro de la red interna. Como evolución de seguridad para entornos expuestos se contempla habilitar **FTPS (FTP sobre TLS)** en `vsftpd` mediante certificados X.509 o migrar las transferencias a **SFTP sobre SSH**.
2. **Gestión de credenciales fuera del control de versiones:** La variable `FTP_PASSWORD` se inyecta mediante fichero `.env` excluido en `.gitignore`, evitando la exposición de contraseñas en el repositorio.
3. **Acceso restringido a red interna/DMZ:** El puerto `21/tcp` no dispone de redirección `DNAT` desde `enp2s0`, protegiendo el servicio frente a accesos externos directos.
