# Configuración de Autenticación Centralizada OpenLDAP y `ppolicy` (`LDAP-NCC`)

Este documento recoge la arquitectura, el despliegue, la verificación y el mantenimiento del servidor de directorio **OpenLDAP (`LDAP-NCC` — `CT 103` · `10.10.10.30`)**, la política de bloqueo automático de cuentas (**`ppolicy`**), la administración opcional mediante **LDAP Account Manager (LAM)** y su integración en el portal web **Educación Barcelona (`WEB-NCC` — `10.10.10.20`)**.

**Índice**

1. [Arquitectura y árbol del directorio](#1-arquitectura-y-árbol-del-directorio-dceducaciondclocal)
2. [Despliegue de OpenLDAP y política `ppolicy`](#2-despliegue-de-openldap-y-política-ppolicy-en-ldap-ncc)
3. [Instalación opcional de LDAP Account Manager (LAM)](#3-instalación-opcional-de-ldap-account-manager-lam)
4. [Integración en el portal web](#4-integración-en-el-portal-web)
5. [Auditoría y desbloqueo manual](#5-comandos-de-auditoría-y-desbloqueo-manual-ldap-ncc)
6. [Validación y pruebas del servicio](#6-validación-y-pruebas-del-servicio)
7. [Mantenimiento y resolución de problemas](#7-mantenimiento-y-resolución-de-problemas)
8. [Limitaciones conocidas y mejoras previstas](#8-limitaciones-conocidas-y-mejoras-previstas)

---

## 1. Arquitectura y Árbol del Directorio (`dc=educacion,dc=local`)

| Componente | Hostname / URL | Contenedor / Zona | Dirección IP / Puerto | Función principal |
| :--- | :--- | :--- | :--- | :--- |
| **Servidor de directorio** | `LDAP-NCC` | `CT 103` (Intranet `vmbr1:0`) | `10.10.10.30` (TCP `389`) | OpenLDAP (`dc=educacion,dc=local`) y módulo `ppolicy`. |
| **Servidor web** | `WEB-NCC` (`[https://educacion.local](https://educacion.local)`) | `CT 105` (DMZ `vmbr1`) | `10.10.10.20` (TCP `443`) | Portal PHP `8.3-FPM` + Nginx con autenticación LDAP, panel de desbloqueo y CRUD. |
| **Base de datos** | `B-NCC` | `CT 106` (Intranet `vmbr1:0`) | `10.10.20.10` (TCP `3306`) | MySQL 8.0 `bcn_educacio` (tabla `equipaments`). |

La configuración de red de `LDAP-NCC` está documentada en `../02-Redes-y-seguridad/01-arquitectura-red.md` (sección 4.4). Al ubicarse en la subred Intranet (`10.10.20.0/24`), el directorio queda aislado del acceso directo desde la red de clientes (`192.168.2.0/24`), aceptando únicamente consultas procedentes del servidor web `WEB-NCC` (`10.10.10.20`) y del servidor de monitorización `B-NCC` (`10.10.20.10`).

```text
dc=educacion,dc=local
├── cn=admin                       (Administrador global del directorio)
├── ou=usuarios                    (Cuentas: posixAccount + inetOrgPerson + shadowAccount)
│   ├── uid=admin                  (Administrador web - GID primario 10000 / memberUid en admins)
│   └── uid=bchecker               (Usuario estándar de aplicación y auditoría)
├── ou=grupos                      (Grupos POSIX)
│   └── cn=admins                  (gidNumber: 10000 - Otorga permisos de desbloqueo en WEB-NCC)
└── ou=policies                    (Políticas de contraseñas ppolicy)
    └── cn=default                 (3 intentos fallidos, 15 minutos / 900 s de bloqueo)
```

---

## 2. Despliegue de OpenLDAP y Política `ppolicy` en `LDAP-NCC`

### 2.1. Instalación y unidades organizativas (`estructura_base.ldif`)

```bash
apt update && apt install -y slapd ldap-utils
dpkg-reconfigure slapd
```

Parámetros configurados: dominio `educacion.local` (`dc=educacion,dc=local`), organización `Educacion Barcelona`, motor `MDB`.

```ldif
dn: ou=usuarios,dc=educacion,dc=local
objectClass: organizationalUnit
ou: usuarios

dn: ou=grupos,dc=educacion,dc=local
objectClass: organizationalUnit
ou: grupos

dn: ou=policies,dc=educacion,dc=local
objectClass: organizationalUnit
ou: policies
```

```bash
ldapadd -x -D "cn=admin,dc=educacion,dc=local" -W -f estructura_base.ldif
```

### 2.2. Usuarios y grupo de administradores (`usuarios.ldif`)

Las contraseñas se almacenan cifradas mediante hash SSHA generado con `slappasswd`:

```bash
slappasswd -s bchecker121     # hash para bchecker
slappasswd                    # hash para admin
```

```ldif
dn: cn=admins,ou=grupos,dc=educacion,dc=local
objectClass: posixGroup
cn: admins
gidNumber: 10000
memberUid: admin

dn: uid=admin,ou=usuarios,dc=educacion,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: admin
sn: admin
uid: admin
uidNumber: 10001
gidNumber: 10000
homeDirectory: /home/admin
loginShell: /bin/bash
userPassword: <hash_SSHA_de_admin>

dn: uid=bchecker,ou=usuarios,dc=educacion,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
cn: bchecker
sn: bchecker
uid: bchecker
uidNumber: 10002
gidNumber: 10002
homeDirectory: /home/bchecker
loginShell: /bin/bash
userPassword: <hash_SSHA_de_bchecker>
```

```bash
ldapadd -x -D "cn=admin,dc=educacion,dc=local" -W -f usuarios.ldif
```

### 2.3. Activación de `ppolicy` (bloqueo tras 3 fallos durante 15 minutos)

```bash
# Cargar el esquema de ppolicy
ldapadd -Y EXTERNAL -H ldapi:/// -f /etc/ldap/schema/ppolicy.ldif

# Cargar el módulo ppolicy.la
ldapmodify -Y EXTERNAL -H ldapi:/// << 'EOF'
dn: cn=module{0},cn=config
changetype: modify
add: olcModuleLoad
olcModuleLoad: ppolicy.la
EOF

# Crear la política cn=default (3 intentos fallidos, bloqueo de 900 segundos)
ldapadd -x -D "cn=admin,dc=educacion,dc=local" -W << 'EOF'
dn: cn=default,ou=policies,dc=educacion,dc=local
objectClass: top
objectClass: device
objectClass: pwdPolicy
cn: default
pwdAttribute: userPassword
pwdMaxFailure: 3
pwdFailureCountInterval: 300
pwdLockout: TRUE
pwdLockoutDuration: 900
pwdMustChange: FALSE
pwdAllowUserChange: TRUE
pwdSafeModify: FALSE
EOF

# Vincular el overlay ppolicy a la base de datos MDB
ldapadd -Y EXTERNAL -H ldapi:/// << 'EOF'
dn: olcOverlay=ppolicy,olcDatabase={1}mdb,cn=config
objectClass: olcOverlayConfig
objectClass: olcPPolicyConfig
olcOverlay: ppolicy
olcPPolicyDefault: cn=default,ou=policies,dc=educacion,dc=local
olcPPolicyHashCleartext: TRUE
olcPPolicyUseLockout: TRUE
EOF
```

**Parámetros de la política aplicada:**

| Atributo | Valor | Significado |
| :--- | :--- | :--- |
| `pwdMaxFailure` | `3` | Intentos fallidos permitidos antes del bloqueo automático. |
| `pwdFailureCountInterval` | `300` | Ventana de 5 minutos en la que se acumulan los fallos antes de reiniciarse el contador. |
| `pwdLockout` | `TRUE` | Activa el bloqueo temporal de la cuenta al alcanzar `pwdMaxFailure`. |
| `pwdLockoutDuration` | `900` | Duración del bloqueo en segundos (15 minutos), tras los cuales la cuenta se desbloquea automáticamente si no interviene un administrador. |

### 2.4. Verificación de la configuración

```bash
# Verificar la política cargada
ldapsearch -x -D "cn=admin,dc=educacion,dc=local" -W -LLL -s base \
  -b "cn=default,ou=policies,dc=educacion,dc=local"

# Verificar el overlay ppolicy vinculado a la base de datos
ldapsearch -Y EXTERNAL -H ldapi:/// -LLL \
  -b "olcDatabase={1}mdb,cn=config" "(objectClass=olcPPolicyConfig)"

# Autenticación de bchecker desde WEB-NCC hacia LDAP-NCC (10.10.10.30)
ldapwhoami -x -H ldap://10.10.10.30 \
  -D "uid=bchecker,ou=usuarios,dc=educacion,dc=local" -w bchecker121
```

---

## 3. Instalación Opcional de LDAP Account Manager (LAM)

Aunque el desbloqueo de usuarios en producción se realiza directamente desde el panel administrativo integrado en `[https://educacion.local](https://educacion.local)`, es posible desplegar **LDAP Account Manager (LAM)** para administración visual del árbol de directorio:

```bash
apt install -y apache2 php php-ldap php-xml php-mbstring php-zip php-gd ldap-account-manager
systemctl enable --now apache2
```

Acceso web interno en **`[http://10.10.10.30/lam](http://10.10.10.30/lam)`**, configurado con sufijo `dc=educacion,dc=local`, usuarios en `ou=usuarios,dc=educacion,dc=local` (`inetOrgPerson`, `posixAccount`, `shadowAccount`) y grupos en `ou=grupos,dc=educacion,dc=local` (`posixGroup`). Es imprescindible sustituir la contraseña maestra por defecto (`lam`) tras la instalación.

---

## 4. Integración en el Portal Web

El portal (`/var/www/html/index.php` en `WEB-NCC`) integra la autenticación LDAP con el patrón **PRG (Post/Redirect/Get)**, el aviso progresivo de intentos restantes, el bloqueo `ppolicy`, el panel de desbloqueo en 1 clic (`[Desbloquear]`) para los miembros del grupo `admins` (`gidNumber=10000`) y la gestión CRUD sobre MySQL (`10.10.20.10`).

**Gestión segura de credenciales.** La contraseña de la cuenta de consulta no se almacena en el código fuente del portal, sino en un fichero externo protegido con permisos `640` (`root:www-data`):

```bash
# En WEB-NCC (CT 105)
mkdir -p /etc/educacion
cat > /etc/educacion/ldap.php << 'EOF'
<?php
return [
    'read_dn'   => 'cn=admin,dc=educacion,dc=local',
    'read_pass' => '<contraseña_de_la_cuenta_de_lectura>',
];
EOF
chown root:www-data /etc/educacion/ldap.php
chmod 640 /etc/educacion/ldap.php
```

```php
<?php
session_start();
header('Content-Type: text/html; charset=utf-8');

// ==========================================
// CONFIGURACIÓN LDAP (ppolicy y desbloqueo admin)
// ==========================================
$ldap_cfg = require '/etc/educacion/ldap.php';

define('LDAP_URI',          'ldap://10.10.10.30:389');
define('LDAP_USERS_OU',     'ou=usuarios,dc=educacion,dc=local');
define('LDAP_GROUPS_OU',    'ou=grupos,dc=educacion,dc=local');
define('LDAP_READ_DN',      $ldap_cfg['read_dn']);
define('LDAP_READ_PASS',    $ldap_cfg['read_pass']);
define('LDAP_MAX_FAILURES', 3);
define('LDAP_ADMINS_GID',   10000);

if (isset($_GET['logout'])) {
    session_unset();
    session_destroy();
    header("Location: index.php");
    exit;
}

if ($_SERVER['REQUEST_METHOD'] === 'POST' && ($_POST['action'] ?? '') === 'ldap_login') {
    $ldap_user = trim($_POST['auth_uid_field'] ?? '');
    $ldap_pass = $_POST['auth_pwd_field'] ?? '';

    if ($ldap_user !== '' && $ldap_pass !== '') {
        $safe_user = ldap_escape($ldap_user, "", LDAP_ESCAPE_DN);
        $user_dn   = "uid={$safe_user}," . LDAP_USERS_OU;
        $ldap_conn = @ldap_connect(LDAP_URI);

        if ($ldap_conn) {
            ldap_set_option($ldap_conn, LDAP_OPT_PROTOCOL_VERSION, 3);
            ldap_set_option($ldap_conn, LDAP_OPT_REFERRALS, 0);
            ldap_set_option($ldap_conn, LDAP_OPT_NETWORK_TIMEOUT, 5);

            if (@ldap_bind($ldap_conn, $user_dn, $ldap_pass)) {
                session_regenerate_id(true);
                $_SESSION['ldap_user'] = $ldap_user;
                unset($_SESSION['ldap_error']);
                @ldap_unbind($ldap_conn);
                header("Location: index.php");
                exit;
            } else {
                $mensaje_error = "Usuario o contraseña incorrectos.";
                $tipo_alerta   = "danger";
                $diag_conn = @ldap_connect(LDAP_URI);

                if ($diag_conn) {
                    ldap_set_option($diag_conn, LDAP_OPT_PROTOCOL_VERSION, 3);
                    ldap_set_option($diag_conn, LDAP_OPT_REFERRALS, 0);
                    ldap_set_option($diag_conn, LDAP_OPT_NETWORK_TIMEOUT, 5);

                    if (@ldap_bind($diag_conn, LDAP_READ_DN, LDAP_READ_PASS)) {
                        $sr = @ldap_read($diag_conn, $user_dn, "(objectClass=*)", ["pwdAccountLockedTime", "pwdFailureTime", "uid"]);
                        if ($sr && ($entries = ldap_get_entries($diag_conn, $sr)) && $entries['count'] > 0) {
                            $info = $entries[0];
                            if (isset($info['pwdaccountlockedtime']) && $info['pwdaccountlockedtime']['count'] > 0) {
                                $mensaje_error = "<strong>Cuenta bloqueada:</strong> Has superado el límite de intentos fallidos. Espera 15 minutos o contacta con un administrador.";
                                $tipo_alerta   = "dark";
                            } else {
                                $fallos = isset($info['pwdfailuretime']) ? intval($info['pwdfailuretime']['count']) : 0;
                                $restantes = max(0, LDAP_MAX_FAILURES - $fallos);
                                if ($restantes === 0) {
                                    $mensaje_error = "<strong>Cuenta bloqueada:</strong> Has agotado todos los intentos permitidos.";
                                    $tipo_alerta   = "dark";
                                } elseif ($restantes === 1) {
                                    $mensaje_error = "Contraseña incorrecta. <strong>¡Último intento!</strong> Si vuelves a fallar, tu cuenta quedará bloqueada.";
                                    $tipo_alerta   = "warning";
                                } else {
                                    $mensaje_error = "Contraseña incorrecta. Te quedan <strong>{$restantes} intentos</strong> antes del bloqueo.";
                                    $tipo_alerta   = "danger";
                                }
                            }
                        } else {
                            $mensaje_error = "El usuario <strong>" . htmlspecialchars($ldap_user, ENT_QUOTES, 'UTF-8') . "</strong> no existe en el directorio.";
                        }
                    }
                    @ldap_unbind($diag_conn);
                }
                $_SESSION['ldap_error'] = ['type' => $tipo_alerta, 'msg' => $mensaje_error];
                @ldap_unbind($ldap_conn);
                header("Location: index.php");
                exit;
            }
        }
    }
}
?>
```

**Funcionamiento del diagnóstico.** Tras un inicio de sesión fallido, el portal consulta los atributos operativos `pwdAccountLockedTime` y `pwdFailureTime` del usuario. El número de valores de `pwdFailureTime` refleja los fallos acumulados en la ventana de 300 s, calculando dinámicamente los intentos restantes (`3 - fallos`).

---

## 5. Comandos de Auditoría y Desbloqueo Manual (`LDAP-NCC`)

```bash
# Consultar el estado de bloqueo e intentos fallidos de un usuario
ldapsearch -x -D "cn=admin,dc=educacion,dc=local" -W -s base \
  -b "uid=bchecker,ou=usuarios,dc=educacion,dc=local" \
  pwdAccountLockedTime pwdFailureTime

# Desbloquear una cuenta manualmente desde la consola de LDAP-NCC (CT 103)
ldapmodify -Y EXTERNAL -H ldapi:/// << 'EOF'
dn: uid=bchecker,ou=usuarios,dc=educacion,dc=local
changetype: modify
delete: pwdAccountLockedTime
-
delete: pwdFailureTime
EOF
```

---

## 6. Validación y pruebas del servicio

Las pruebas funcionales, de seguridad `ppolicy`, de desbloqueo delegado y de disponibilidad del servicio LDAP han sido ejecutadas y documentadas en `../02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`:

| ID | Prueba | Procedimiento / Verificación | Resultado Obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SEG-01** | Política `ppolicy` y servicio `slapd` | Verificación de `systemctl status slapd` y atributos `pwdMaxFailure: 3` / `pwdLockoutDuration: 900`. | Servicio activo (`running`) y política aplicada sobre `dc=educacion,dc=local`. | [Ver captura 06](../02-Redes-y-seguridad/evidencias/06_ldap_servicio_y_politica_bloqueo.png) | **OK** |
| **SEG-02** | Protección anti fuerza bruta (aviso y bloqueo) | Ejecución de 3 intentos de login fallidos seguidos desde el portal web. | Aviso preventivo de último intento en el 2.º fallo y bloqueo en el 3.º (`pwdAccountLockedTime`). | [Ver captura 09](../02-Redes-y-seguridad/evidencias/09_app_login_aviso_ultimo_intento.png) | **OK** |
| **SEG-03** | Desbloqueo administrativo delegado | Inicio de sesión como `admin` y pulsación del botón `[Desbloquear]` en el panel de alertas. | Eliminación del atributo `pwdAccountLockedTime` y acceso inmediato restablecido para `bchecker`. | [Ver captura 10](../02-Redes-y-seguridad/evidencias/10_app_admin_alerta_usuario_bloqueado.png) · [Ver captura 11](../02-Redes-y-seguridad/evidencias/11_app_login_tras_desbloqueo_bchecker.png) | **OK** |
| **SEG-07** | Aislamiento de subred Intranet | Intento de acceso directo desde cliente `192.168.2.0/24` hacia la subred `10.10.20.0/24`. | Conexión bloqueada por ausencia de ruta externa hacia la Intranet. | [Ver captura 16](../02-Redes-y-seguridad/evidencias/16_seguridad_aislamiento_subred_bbdd.png) | **OK** |
| **MON-01** | Monitorización activa de disponibilidad | Sondeo TCP periódico desde `Uptime Kuma` (`LDAP-NCC` puerto `389`). | Disponibilidad sostenida del `100 %` en el panel centralizado. | [Ver captura 18](../02-Redes-y-seguridad/evidencias/18_monitorizacion_uptime_kuma_operativo.png) | **OK** |

---

## 7. Mantenimiento y Resolución de Problemas

### 7.1. Copia de seguridad y restauración

El contenedor `CT 103` (`LDAP-NCC`) está incluido en el plan de respaldo completo mediante `vzdump` (ver `../02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`). Adicionalmente, pueden realizarse copias lógicas en formato LDIF:

```bash
# Copia de la configuración (base 0) y de los datos (base 1)
mkdir -p /root/backup-ldap
slapcat -n 0 -l /root/backup-ldap/config-$(date +%F).ldif
slapcat -n 1 -l /root/backup-ldap/datos-$(date +%F).ldif
```

Restauración lógica de los datos (con `slapd` detenido):

```bash
systemctl stop slapd
slapadd -n 1 -l /root/backup-ldap/datos-<FECHA>.ldif
chown -R openldap:openldap /var/lib/ldap
systemctl start slapd
```

### 7.2. Operaciones habituales

| Tarea | Comando |
| :--- | :--- |
| Estado del servicio | `systemctl status slapd` |
| Registro de actividad de `slapd` | `journalctl -u slapd -f` |
| Reiniciar el directorio | `systemctl restart slapd` |
| Copia de seguridad del contenedor (desde `pvexx`) | `vzdump 103 --mode snapshot --compress zstd --storage local` |

### 7.3. Resolución de problemas

| Síntoma | Causa probable | Comprobación y solución |
| :--- | :--- | :--- |
| El portal siempre indica «Usuario o contraseña incorrectos» | `LDAP-NCC` inaccesible desde `WEB-NCC` | Ejecutar `nc -zv 10.10.10.30 389` desde `WEB-NCC` y verificar `systemctl status slapd` en `CT 103`. |
| Error `Call to undefined function ldap_connect()` | Falta la extensión `php-ldap` en `WEB-NCC` | Ejecutar `apt install -y php8.3-ldap && systemctl restart php8.3-fpm`. |
| El usuario no se bloquea tras fallar 3 veces | Overlay `ppolicy` no vinculado | Ejecutar la segunda comprobación de la sección 2.4 (`olcPPolicyConfig`). |
| El contador de intentos restantes se reinicia | Han transcurrido más de 300 s entre fallos | Comportamiento esperado por `pwdFailureCountInterval: 300`. |
| El portal no muestra la alerta de desbloqueo | El usuario conectado no pertenece a `admins` (`gidNumber=10000`) | Comprobar pertenencia con `ldapsearch` sobre `(cn=admins)` y atributo `memberUid`. |

---

## 8. Limitaciones Conocidas y Mejoras Previstas

1. **Cifrado de consultas mediante LDAPS / StartTLS:** El portal conecta mediante `ldap://10.10.10.30:389` dentro de la red interna aislada. Como mejora de seguridad futura se contempla habilitar **StartTLS** o **LDAPS (`636/tcp`)** con certificados X.509 internos.
2. **Cuenta de lectura dedicada con privilegios mínimos:** Sustituir el enlace de diagnóstico `cn=admin` por una cuenta de servicio específica (`cn=portal-reader,dc=educacion,dc=local`) con ACL limitadas exclusivamente a lectura de `pwdAccountLockedTime` y `pwdFailureTime`.
3. **Endurecimiento de políticas de complejidad (`pwdCheckQuality`):** Incorporar requisitos mínimos de longitud (`pwdMinLength`) y complejidad de caracteres en `cn=default,ou=policies,dc=educacion,dc=local`.
4. **Alta disponibilidad mediante replicación (`syncrepl`):** Configurar un nodo secundario de directorio en modo *refreshAndPersist* para eliminar el punto único de fallo.
