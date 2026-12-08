# Configuración del Servidor de Base de Datos y Limpieza UTF-8 (`B-NCC`)

Este documento describe el despliegue del servidor de base de datos **`B-NCC`** (`CT 106` · `10.10.20.10`), el esquema y los permisos de MySQL 8.0, el proceso ETL de normalización e importación del dataset de equipamientos educativos de Barcelona (`UTF-16 LE` $\rightarrow$ `utf8mb4`), y los procedimientos de verificación y mantenimiento.

**Índice**

1. [Descripción general del nodo](#1-descripción-general-del-nodo)
2. [Estructura de directorios](#2-estructura-de-directorios-rootdb)
3. [Origen de los datos](#3-origen-de-los-datos)
4. [Orquestación con Docker Compose](#4-orquestación-con-docker-compose)
5. [Esquema de base de datos y permisos (`init.sql`)](#5-esquema-de-base-de-datos-y-permisos-initsql)
6. [Importación y resolución del *mojibake* (`generar_sql.py`)](#6-importación-y-resolución-del-mojibake-generar_sqlpy)
7. [Verificación de la integridad y evidencias](#7-verificación-de-la-integridad-y-evidencias)
8. [Mantenimiento y resolución de problemas](#8-mantenimiento-y-resolución-de-problemas)
9. [Limitaciones conocidas y mejoras previstas](#9-limitaciones-conocidas-y-mejoras-previstas)

---

## 1. Descripción General del Nodo

El servidor **`B-NCC`** (`CT 106`, IP `10.10.20.10/24`) está desplegado en la **Intranet** (`vmbr1:0` — `10.10.20.0/24`). Gracias a la segmentación de red configurada en `pvexx`, los clientes externos (`192.168.2.0/24`) no disponen de ruta directa hacia esta subred, permitiendo únicamente conexiones autorizadas al puerto `3306/tcp` desde `WEB-NCC` (`10.10.10.20`) y `Servidor-FTP` (`10.10.10.10`) (ver `../02-Redes-y-seguridad/01-arquitectura-red.md`).

El nodo aloja los servicios contenerizados orquestados con Docker Compose en `/root/db`:

| Contenedor | Imagen | Función y Puertos |
| :--- | :--- | :--- |
| **`mysql_bcn_db`** | `mysql:8.0` | Motor de base de datos `bcn_educacio` con codificación `utf8mb4_unicode_ci` y persistencia en el volumen `db_data` (`10.10.20.10:3306`). |
| **`uptime-kuma`** | `louislam/uptime-kuma:2` | Plataforma centralizada de monitorización y disponibilidad de toda la infraestructura (`10.10.20.10:3001`, ver `07-monitorizacion-uptime-kuma.md`). |

---

## 2. Estructura de Directorios (`/root/db`)

```text
/root/db/
├── .env                # Credenciales de MySQL (permisos 600, excluido en .gitignore)
├── datos.csv           # Dataset original de OpenData Barcelona (2,4 MB, UTF-16 LE)
├── docker-compose.yml  # Orquestación de los contenedores mysql_bcn_db y uptime-kuma
├── generar_sql.py      # Pipeline ETL: normalización UTF-16 -> utf8mb4 e inserción en MySQL
├── init.sql            # Inicialización de base de datos, usuario bchecker y esquema
├── inserts.sql         # Volcado SQL de respaldo con las 2.710 inserciones limpias (generado vía mysqldump)
└── venv/               # Entorno virtual Python aislado (pandas + mysql-connector-python)
```

---

## 3. Origen de los Datos

Dataset oficial **«Equipaments d'educació de la ciutat de Barcelona»** del portal de datos abiertos del Ayuntamiento de Barcelona (*OpenData BCN*):

- **Ficha técnica:** `[https://opendata-ajuntament.barcelona.cat/data/es/dataset/equipament-educacio](https://opendata-ajuntament.barcelona.cat/data/es/dataset/equipament-educacio)`
- **Descarga directa del CSV:** `[https://opendata-ajuntament.barcelona.cat/data/dataset/f36b60f2-9541-4d08-b0f9-b0a9313fab3d/resource/29d9ff10-6892-4f16-9012-d5c4997857e7/download](https://opendata-ajuntament.barcelona.cat/data/dataset/f36b60f2-9541-4d08-b0f9-b0a9313fab3d/resource/29d9ff10-6892-4f16-9012-d5c4997857e7/download)`

El fichero original contiene **2.710 registros** codificados en `UTF-16 LE` y se almacena localmente como `/root/db/datos.csv`.

---

## 4. Orquestación con Docker Compose

### 4.1. Fichero de variables de entorno (`.env`, no versionado)

```bash
install -m 600 /dev/null .env
cat > .env << 'EOF'
DB_ROOT_PASSWORD=<contraseña_root>
DB_PASSWORD=<contraseña_user_bcn>
EOF
```

Exclusión en `.gitignore`:

```text
.env
```

### 4.2. `docker-compose.yml`

```yaml
services:
  db:
    image: mysql:8.0
    container_name: mysql_bcn_db
    hostname: B-NCC
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: bcn_educacio
      MYSQL_USER: user_bcn
      MYSQL_PASSWORD: ${DB_PASSWORD}
    ports:
      - "10.10.20.10:3306:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - uptime_kuma_data:/app/data

volumes:
  db_data:
  uptime_kuma_data:
```

**Publicación acotada por interfaz.** Al vincular explícitamente `10.10.20.10:3306:3306`, el servicio MySQL escucha únicamente en la interfaz interna de la Intranet (`net1`), evitando su exposición en interfaces auxiliares.

---

## 5. Esquema de Base de Datos y Permisos (`init.sql`)

```sql
CREATE DATABASE IF NOT EXISTS bcn_educacio CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE bcn_educacio;

-- Usuario estándar de auditoría y administración
CREATE USER IF NOT EXISTS 'bchecker'@'%' IDENTIFIED BY 'bchecker121';
GRANT ALL PRIVILEGES ON bcn_educacio.* TO 'bchecker'@'%';

CREATE TABLE IF NOT EXISTS equipaments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    register_id VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    address_road VARCHAR(255),
    address_number VARCHAR(20),
    neighborhood VARCHAR(100),
    district VARCHAR(100),
    zip_code VARCHAR(20),
    category VARCHAR(150),
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 5.1. Cuentas de MySQL

| Usuario | Origen | Privilegios | Función |
| :--- | :--- | :--- | :--- |
| `bchecker` | `init.sql` | `ALL PRIVILEGES` sobre `bcn_educacio.*` | Auditoría e ingesta ETL (`generar_sql.py`). |
| `user_bcn` | Variables `MYSQL_USER` / `MYSQL_PASSWORD` | `ALL PRIVILEGES` sobre `bcn_educacio.*` | Cuenta utilizada por la aplicación web en `WEB-NCC`. |

### 5.2. Consideraciones de inicialización

- Los scripts ubicados en `/docker-entrypoint-initdb.d/` se ejecutan automáticamente únicamente durante la **primera inicialización** cuando el volumen `db_data` está vacío.
- El fichero `init.sql` debe existir antes de ejecutar `docker compose up -d` por primera vez.

---

## 6. Importación y Resolución del *Mojibake* (`generar_sql.py`)

El dataset público de OpenData Barcelona se distribuye en codificación **UTF-16 LE con marca BOM (`\ufeff`)**, lo que provoca corrupción de caracteres (*mojibake*) en tildes y grafías catalanas si se importa sin conversión previa. Además, en entornos **Python 3.12**, el conector `mysql-connector-python` requiere desactivar la negociación SSL heredada (`ssl_disabled=True`) en conexiones internas sin certificado.

El pipeline ETL `generar_sql.py` resuelve ambos puntos:
1. Lee `datos.csv` especificando `encoding='utf-16'` y depura cualquier marca BOM residual (`\ufeff`) en `register_id`.
2. Establece la conexión contra `10.10.20.10:3306` forzando `charset='utf8mb4'` y `ssl_disabled=True`.
3. Ejecuta un truncado idempotente (`TRUNCATE TABLE equipaments`) e inserta los **2.710 registros** normalizados.

### 6.1. Dependencias y ejecución

```bash
apt-get install -y python3-venv
python3 -m venv /root/db/venv
/root/db/venv/bin/pip install pandas mysql-connector-python

export DB_HOST=10.10.20.10 DB_USER=bchecker DB_PASSWORD=bchecker121
/root/db/venv/bin/python /root/db/generar_sql.py
```

### 6.2. Código de `generar_sql.py`

```python
import os
import sys

import pandas as pd
import mysql.connector

# Credenciales y destino por variables de entorno
DB_HOST = os.environ.get("DB_HOST", "10.10.20.10")
DB_USER = os.environ.get("DB_USER")
DB_PASSWORD = os.environ.get("DB_PASSWORD")
if not DB_USER or not DB_PASSWORD:
    sys.exit("Define las variables de entorno DB_USER y DB_PASSWORD")

# 1. Cargar el archivo CSV respetando la codificación UTF-16
csv_path = 'datos.csv'
df = pd.read_csv(csv_path, encoding='utf-16')

# Limpiar caracteres invisibles BOM en register_id
df['register_id'] = df['register_id'].astype(str).str.replace('\ufeff', '').str.strip()

# 2. Conectar a MySQL forzando UTF-8 MB4 y desactivando SSL legado (Python 3.12)
conn = mysql.connector.connect(
    host=DB_HOST,
    user=DB_USER,
    password=DB_PASSWORD,
    database="bcn_educacio",
    port=3306,
    charset='utf8mb4',
    ssl_disabled=True
)
cursor = conn.cursor()

# 3. Vaciar tabla e insertar registros limpios
cursor.execute("TRUNCATE TABLE equipaments;")

insert_query = """
INSERT INTO equipaments 
(register_id, name, address_road, address_number, neighborhood, district, zip_code, category, latitude, longitude)
VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s)
"""

count = 0
for _, row in df.iterrows():
    lat = row['geo_epgs_4326_lat'] if pd.notnull(row['geo_epgs_4326_lat']) else None
    lon = row['geo_epgs_4326_lon'] if pd.notnull(row['geo_epgs_4326_lon']) else None
    values = (
        str(row['register_id']),
        str(row['name']) if pd.notnull(row['name']) else '',
        str(row['addresses_road_name']) if pd.notnull(row['addresses_road_name']) else None,
        str(row['addresses_start_street_number']) if pd.notnull(row['addresses_start_street_number']) else None,
        str(row['addresses_neighborhood_name']) if pd.notnull(row['addresses_neighborhood_name']) else None,
        str(row['addresses_district_name']) if pd.notnull(row['addresses_district_name']) else None,
        str(row['addresses_zip_code']) if pd.notnull(row['addresses_zip_code']) else None,
        str(row['secondary_filters_name']) if pd.notnull(row['secondary_filters_name']) else None,
        lat,
        lon
    )
    cursor.execute(insert_query, values)
    count += 1

conn.commit()
print(f"¡Proceso completado! Leídos {len(df)} registros, importados {count}, con codificación UTF-8 limpia.")
cursor.close()
conn.close()
```

---

## 7. Verificación de la Integridad y Evidencias

### 7.1. Consultas de validación en MySQL

```bash
# Total de registros (esperado: 2710)
docker exec -e MYSQL_PWD=bchecker121 mysql_bcn_db \
    mysql -ubchecker -e "USE bcn_educacio; SELECT COUNT(*) AS Total FROM equipaments;"

# Codificación del servidor y de la base de datos (esperado: utf8mb4)
docker exec -e MYSQL_PWD=bchecker121 mysql_bcn_db \
    mysql -ubchecker -e "SHOW VARIABLES LIKE 'character_set_%';"

# Ausencia de mojibake: distritos con tildes y caracteres catalanes íntegros
docker exec -e MYSQL_PWD=bchecker121 mysql_bcn_db \
    mysql -ubchecker -e "USE bcn_educacio; SELECT DISTINCT district FROM equipaments ORDER BY district;"

# Duplicados en el identificador de registro (esperado: ningún resultado)
docker exec -e MYSQL_PWD=bchecker121 mysql_bcn_db \
    mysql -ubchecker -e "USE bcn_educacio; SELECT register_id, COUNT(*) FROM equipaments GROUP BY register_id HAVING COUNT(*) > 1;"
```

### 7.2. Evidencias gráficas vinculadas

Las pruebas de base de datos, carga ETL y aislamiento están documentadas en `../02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`:

| ID | Prueba | Resultado Obtenido | Evidencia | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **AUT-01** | Despliegue y persistencia de contenedores | `mysql_bcn_db` y `uptime-kuma` activos (`Up`) en `CT 106`. | [Ver captura 04](../02-Redes-y-seguridad/evidencias/04_bbdd_contenedores_mysql_y_kuma.png) | **OK** |
| **AUT-03** | Ingesta ETL y codificación `utf8mb4` | Exactamente `2.710` registros cargados sin *mojibake*. | [Ver captura 05](../02-Redes-y-seguridad/evidencias/05_bbdd_mysql_registros_2710_utf8.png) | **OK** |
| **SEG-07** | Aislamiento de subred Intranet | Acceso directo bloqueado desde clientes `192.168.2.0/24` hacia `10.10.20.10:3306`. | [Ver captura 16](../02-Redes-y-seguridad/evidencias/16_seguridad_aislamiento_subred_bbdd.png) | **OK** |
| **MON-01** | Monitorización activa de MySQL | Sondeo TCP al puerto `3306` desde `Uptime Kuma` con `100 %` de disponibilidad. | [Ver captura 18](../02-Redes-y-seguridad/evidencias/18_monitorizacion_uptime_kuma_operativo.png) | **OK** |

---

## 8. Mantenimiento y Resolución de Problemas

### 8.1. Operaciones habituales

| Tarea | Comando |
| :--- | :--- |
| Estado de los contenedores | `docker compose ps` |
| Registro de MySQL | `docker logs -f mysql_bcn_db` |
| Volcado lógico SQL (`mysqldump`) | `docker exec -e MYSQL_PWD=bchecker121 mysql_bcn_db mysqldump -ubchecker bcn_educacio > inserts.sql` |
| Copia de seguridad completa del contenedor | `vzdump 106 --mode snapshot --compress zstd --storage local` (desde `pvexx`) |
| **Reinicializar la base de datos (borra datos)** | `docker compose down -v && docker compose up -d`, y volver a ejecutar `generar_sql.py` |

### 8.2. Resolución de problemas

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| Los cambios de `init.sql` no se aplican | Los scripts de entrada solo se ejecutan cuando el volumen está vacío | Recrear el volumen (`docker compose down -v && docker compose up -d`). |
| `init.sql` aparece como directorio | Se levantó Compose sin existir previamente el fichero `init.sql` | Ejecutar `docker compose down -v`, borrar el directorio `init.sql`, crear el fichero y levantar de nuevo. |
| `WEB-NCC` no conecta a MySQL | Puerto `3306` no publicado en la IP de Intranet o fallo de ruta | Desde `WEB-NCC`: `nc -zv 10.10.20.10 3306`. En `B-NCC`: `ss -tln` debe mostrar `10.10.20.10:3306`. |
| `AttributeError: ... wrap_socket` | Conector antiguo en Python 3.12 | Mantener `ssl_disabled=True` en `mysql.connector.connect()`. |
| Caracteres corruptos (*mojibake*) | Lectura del CSV sin `encoding='utf-16'` o conexión sin `utf8mb4` | Ejecutar de nuevo `/root/db/venv/bin/python /root/db/generar_sql.py`. |

---

## 9. Limitaciones Conocidas y Mejoras Previstas

1. **Principio de mínimo privilegio para `user_bcn`:** Restringir los permisos de la cuenta de aplicación únicamente a operaciones DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`), reservando `ALL PRIVILEGES` exclusivamente para la cuenta de administración `bchecker`:

   ```sql
   REVOKE ALL PRIVILEGES ON bcn_educacio.* FROM 'user_bcn'@'%';
   GRANT SELECT, INSERT, UPDATE, DELETE ON bcn_educacio.* TO 'user_bcn'@'%';
   ```

2. **Normalización relacional del esquema:** Evolucionar la tabla única `equipaments` hacia un modelo relacional normalizado (`districts`, `neighborhoods`, `categories` y tabla intermedia N–M) para evitar redundancia textual.
3. **Indexación de consultas frecuentes:** Añadir índices en `district` y `register_id` (`CREATE INDEX idx_district ON equipaments(district);`) para optimizar los tiempos de filtrado en el portal web.
4. **Cifrado de transporte TLS en MySQL:** Habilitar certificados X.509 en `mysql_bcn_db` (`require_secure_transport=ON`) para cifrar las consultas entre `WEB-NCC` y `B-NCC`.
5. **Almacenamiento externo de respaldos:** Replicar periódicamente los ficheros `vzdump` e `inserts.sql` fuera del hipervisor `pvexx` conforme al plan de contingencia (`../02-Redes-y-seguridad/02-Contigencia-y-pruebas.md`).
