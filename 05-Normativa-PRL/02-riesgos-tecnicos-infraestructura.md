# Riesgos Técnicos y Operacionales de la Infraestructura

Este documento analiza de forma independiente los **riesgos técnicos** asociados a la administración, red, servicios y continuidad de la infraestructura desplegada en el hipervisor `pvexx`, los contenedores y las estaciones de prueba.

---

## 1. Riesgos de Red y Segmentación

- **Exposición de servicios internos o puertos administrativos:** Una regla de red o `DNAT` mal acotada puede exponer servicios internos o puertos de gestión más allá del segmento previsto.
  - *Medida preventiva:* Restringir el acceso a puertos internos y verificar con `ss -tlnp`, reglas de red y pruebas desde cliente tras cada cambio.
- **Desajuste de MTU en túneles o redes virtuales:** Un MTU superior al soportado por el enlace o túnel puede provocar fragmentación o timeouts en conexiones web, SSH o transferencias.
  - *Medida preventiva:* Mantener `mtu 1446` donde corresponda y validar conectividad y latencia tras cambios de red.
- **Resolución DNS o concesiones DHCP inconsistentes:** Una entrada DNS errónea o una ruta/concesión desactualizada impide alcanzar los servicios por nombre o subred.
  - *Medida preventiva:* Verificar resolución de nombres y rutas activas en los clientes antes de diagnosticar fallos en los servicios.

---

## 2. Riesgos de Acceso, Autenticación y Datos

- **Uso de cuentas privilegiadas o credenciales débiles/expuestas:** Operar directamente como `root` o almacenar secretos en archivos versionados o scripts aumenta el impacto ante un error o compromiso.
  - *Medida preventiva:* Trabajar con cuentas nominales y escalado controlado, excluir secretos en `.gitignore` y usar variables de entorno o permisos restrictivos en archivos sensibles.
- **Fuerza bruta o bloqueos de cuenta:** Intentos repetidos de acceso pueden saturar servicios o bloquear cuentas legítimas si no se gestionan bien los límites y desbloqueos.
  - *Medida preventiva:* Limitar intentos de autenticación, aplicar políticas de bloqueo proporcionadas y documentar el procedimiento de desbloqueo administrativo.
- **Corrupción de datos o pérdida de codificación:** Importar ficheros con codificación distinta o sin validar tipos/caracteres puede corromper registros o romper consultas.
  - *Medida preventiva:* Normalizar la codificación (`UTF-8` / `utf8mb4`), validar el recuento y contenido tras cargas masivas y comprobar la integridad antes de dar por válida una migración o importación.

---

## 3. Riesgos de Disponibilidad, Cambios y Recuperación

- **Cambios en caliente sin respaldo previo:** Modificar configuraciones de red, servicios, bases de datos o contenedores sin copia previa puede dejar un servicio inoperativo.
  - *Medida preventiva:* Realizar backup o snapshot antes de cambios críticos, validar sintaxis/configuración antes de reiniciar servicios y disponer de un plan de reversión.
- **Dependencia de un único punto o falta de monitorización:** Sin comprobaciones periódicas, una caída de contenedor o servicio puede pasar desapercibida hasta que falla el acceso de usuario.
  - *Medida preventiva:* Mantener sondas de monitorización activas sobre los servicios clave y verificar su respuesta ante caídas simuladas o reales.
- **Copias de seguridad incompletas o no probadas:** Un respaldo no verificado puede fallar justo cuando se necesita restaurar.
  - *Medida preventiva:* Programar copias periódicas y comprobar periódicamente la restauración en un entorno o prueba controlada.
