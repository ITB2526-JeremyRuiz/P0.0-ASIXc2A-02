# Manual de Acceso, Uso y Soporte para Clientes (`educacion.local`)

Esta guía proporciona las instrucciones paso a paso para conectar estaciones cliente (Windows y Linux) a la infraestructura, acceder tanto en red local como de forma remota mediante VPN, operar sobre el portal web **Educación Barcelona**, utilizar el servicio de transferencia FTP y resolver incidencias habituales.

---

## 1. Requisitos Previos del Equipo Cliente

- **Sistemas operativos soportados:** Windows 10/11 o distribuciones Linux modernas (Ubuntu 22.04/24.04 LTS o superior).
- **Navegador web:** Google Chrome, Mozilla Firefox o Microsoft Edge.
- **Conectividad de red en IsardVDI:**
  - **En Red Local (LAN Privada):** Tarjeta de red asociada a la misma red privada que la interfaz `enp3s0` (`vmbr2`) de Proxmox (`pvexx`).
  - **En Acceso Remoto (VPN):** Cliente VPN de IsardVDI activo y conectado a la interfaz `enp2s0` de `pvexx`.

---

## 2. Configuración de Red e Instalación en el Cliente

### 2.1. Acceso en Red Local (DHCP Automático + Opción 121)

El servidor Proxmox (`192.168.2.1`) entrega de forma automática mediante `dnsmasq` la dirección IP (`192.168.2.50` – `192.168.2.150`), el servidor DNS (`192.168.2.1`) y la ruta estática hacia la DMZ (`10.10.10.0/24` mediante la **Opción DHCP 121**), manteniendo aislada la subred Intranet (`10.10.20.0/24`).

- **Configuración en Clientes Windows:**
  1. Abrir **Panel de control > Redes e Internet > Centro de redes y recursos compartidos > Cambiar configuración del adaptador**.
  2. Hacer clic derecho en el adaptador de red privada > **Propiedades** > **Protocolo de Internet versión 4 (TCP/IPv4)**.
  3. Marcar **Obtener una dirección IP automáticamente** y **Obtener la dirección del servidor DNS automáticamente**.
  4. Para renovar la concesión IP y limpiar la caché DNS desde CMD:
     ```cmd
     ipconfig /release
     ipconfig /renew
     ipconfig /flushdns
     ```

- **Configuración en Clientes Linux (Ubuntu / Netplan):**
  Editar `/etc/netplan/01-netcfg.yaml` con `dhcp4: true` y `mtu: 1446` (necesario por la encapsulación VXLAN de IsardVDI):
  ```yaml
  network:
    version: 2
    renderer: networkd
    ethernets:
      enp3s0:
        dhcp4: true
        mtu: 1446
        dhcp4-overrides:
          use-routes: true
          use-dns: true
  ```
  Aplicar la configuración:
  ```bash
  sudo netplan apply
  ```

### 2.2. Acceso Remoto por VPN (IsardVDI)

Cuando el usuario accede desde su equipo anfitrión mediante la VPN de IsardVDI, el tráfico entra por la interfaz `enp2s0` de Proxmox (`pvexx`), donde el hipervisor redirige mediante `DNAT` los puertos web (`80` y `443`) hacia `WEB-NCC` (`10.10.10.20`).

- **URL de acceso por VPN:** `https://educacion.local` o `https://<IP_VPN_PROXMOX>` (incluida en los nombres alternativos SAN del certificado). Si se introduce `http://…`, Nginx redirige automáticamente (`301`) a `https://`.
- **Aviso del navegador:** Al tratarse de un certificado autofirmado para un dominio privado (`.local`), el navegador muestra una advertencia la primera vez. Se puede aceptar la excepción o importar el certificado como se indica en `03-servicios/06-configuracion-https-tls.md` (sección 5).

---

## 3. Guía de Uso del Portal Web (`https://educacion.local`)

### 3.1. Inicio de Sesión con Credenciales LDAP

1. Abrir el navegador e introducir **`https://educacion.local`**.
2. En la pantalla de **Autenticación Institucional**, introducir el identificador de usuario (**UID**, por ejemplo `bchecker` o `admin`) y su contraseña.
3. Pulsar **Iniciar Sesión**.

> **Aviso de Seguridad (`ppolicy`):** El directorio OpenLDAP admite un máximo de **3 intentos fallidos** (en una ventana de 5 minutos). Tras cada fallo se muestran los intentos restantes; al 3.º fallo consecutivo, la cuenta queda **bloqueada automáticamente durante 15 minutos** (`900 s`) o hasta que un administrador la desbloquee.

### 3.2. Búsqueda, Filtrado y Geolocalización

- **Búsqueda libre:** Escribir en el campo de búsqueda para filtrar por nombre del centro, vía pública o categoría.
- **Filtro por distrito:** Seleccionar un distrito municipal de Barcelona en el desplegable y pulsar **Filtrar**.
- **Mapa interactivo:** Visualizar los centros filtrados sobre el mapa de Barcelona y pulsar **Mapa** en cualquier fila para centrar el marcador y ver su ficha.
- **Restaurar listado:** Pulsar **`X`** para limpiar los filtros aplicados.

### 3.3. Gestión CRUD de Equipamientos

- **Añadir Equipamiento:** Pulsar **`+ Añadir Equipamiento`**, completar los campos (*Reg. ID*, *Nombre*, *Calle*, *Número*, *Barrio*, *Distrito*, *Categoría* y, opcionalmente, *Latitud* y *Longitud*) y pulsar **Crear Equipamiento**.
- **Editar Equipamiento:** Pulsar **`Editar`** en la fila del centro deseado, actualizar los datos y confirmar.
- **Eliminar Equipamiento:** Pulsar **`Eliminar`** y aceptar el cuadro de confirmación.

### 3.4. Panel de Administración y Desbloqueo (Grupo `admins`)

Los usuarios pertenecientes al grupo `admins` (`gidNumber: 10000`, identificados con la etiqueta **`Admin`**):
- Visualizan en el portal un **banner superior** con las cuentas LDAP bloqueadas por `ppolicy` y pueden liberarlas al instante pulsando **`Desbloquear`**.

---

## 4. Acceso al Servidor de Archivos FTP (`Servidor-FTP`)

Para subir o descargar ficheros de intercambio desde un cliente compatible con **modo pasivo** (`PASV`, puertos `21` y `21000-21010`):

```bash
ftp 10.10.10.10
# Usuario: bchecker
# Contraseña: bchecker121
```

> En Windows se recomienda utilizar **FileZilla**, **WinSCP** o el Explorador de archivos (`ftp://10.10.10.10`), ya que el cliente heredado `ftp.exe` de consola no soporta el modo pasivo.

---

## 5. Mantenimiento Preventivo y Resolución de Problemas

| Incidencia / Síntoma | Causa Probable | Solución |
| :--- | :--- | :--- |
| **El navegador no resuelve `educacion.local`** | Caché DNS o concesión DHCP desactualizada en el cliente. | Ejecutar `ipconfig /renew && ipconfig /flushdns` (Windows) o `sudo resolvectl flush-caches` (Linux) y comprobar `nslookup educacion.local` (debe apuntar a `10.10.10.20`). |
| **La página tarda o no carga por VPN** | Desajuste de MTU (`1446`) en el túnel VPN de IsardVDI o IP VPN cambiada tras reiniciar `pvexx`. | Verificar `mtu 1446` en el cliente y acceder mediante `https://<IP_VPN_PROXMOX>`. |
| **Mensaje *"Cuenta bloqueada"* al iniciar sesión** | Se han superado los 3 intentos fallidos configurados en OpenLDAP `ppolicy`. | Esperar 15 minutos (`900 s`) o solicitar a un usuario del grupo `admins` que pulse **Desbloquear** en `https://educacion.local`. |
| **Error de conexión al iniciar sesión o al guardar en el CRUD** | Alguno de los servicios internos (`LDAP-NCC` en `10.10.20.30` o `B-NCC` en `10.10.20.10`) o la ruta `vmbr1:0` está caída. | Avisar al administrador para revisar el estado de los contenedores (`CT 103`, `CT 105`, `CT 106`) y `Uptime Kuma` (`https://educacion.local:3001`). |
