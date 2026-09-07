# Portainer Business Edition (EE) en Docker

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/portainer-EE-2F80ED?style=for-the-badge&logo=portainer&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

Despliegue parametrizado y seguro de **Portainer Business Edition (EE)** mediante Docker Compose, desacoplando la configuración a través de variables de entorno (`.env`) y garantizando la persistencia mediante volúmenes independientes.

---

## 📁 Estructura del Repositorio

```text
portainer-docker/
├── .env.example          # Plantilla con valores por defecto
├── .env                  # Variables locales y confidenciales (ignorado por Git)
├── .gitignore            # Exclusión de credenciales y backups
├── docker-compose.yml    # Definición del servicio Portainer EE
└── README.md             # Documentación del proyecto

```

---

## ⚙️ Variables de Entorno (`.env`)

Copia la plantilla `.env.example` para inicializar el archivo de variables:

```bash
cp .env.example .env

```

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `PORTAINER_VERSION` | Versión específica de la imagen Portainer EE | `2.45.0` |
| `CONTAINER_NAME` | Nombre del contenedor Docker | `portainer` |
| `PORTAINER_HTTPS_PORT` | Puerto de acceso web seguro HTTPS | `9443` |
| `PORTAINER_EDGE_PORT` | Puerto para Edge Compute / Túneles | `8000` |
| `RESTART_POLICY` | Política de reinicio del motor Docker | `always` |
| `PORTAINER_DATA_VOLUME` | Nombre físico del volumen de datos en el host | `portainer_portainer_data` |

---

## 🚀 Despliegue y Puesta en Marcha

### 1. Clonar el repositorio

```bash
git clone git@github.com:bitacorabyte/portainer-docker.git /opt/docker/portainer
cd /opt/docker/portainer

```

### 2. Configurar el entorno

Copia la plantilla y ajusta los valores si es necesario:

```bash
cp .env.example .env

```

### 3. Descargar imágenes y arrancar

```bash
docker compose pull
docker compose up -d

```

### 4. Verificación

Comprueba el estado del servicio y los logs en tiempo real:

```bash
docker compose ps
docker compose logs -f

```

Accede desde el navegador a la interfaz de administración:

```text
https://<IP_DEL_SERVIDOR>:9443

```

---

## 🛡️ Seguridad y Buenas Prácticas

* **Desacople de secretos:** El archivo `.env` está expresamente excluido en el `.gitignore` para evitar filtrado de parámetros o configuraciones de red.
* **Persistencia externa:** El volumen está definido como `external: true` con asignación explícita (`name`), desacoplando el ciclo de vida del contenedor de la base de datos subyacente.
* **Fijado de versiones:** Se recomienda no usar `latest` en entornos de producción o homelab para evitar actualizaciones accidentales que puedan romper el esquema de base de datos (`portainer.db`).

---

## 💾 Respaldo y Restauración del Volumen

### Copia de seguridad manual (Snapshot en frío)

Para realizar un volcado manual del volumen persistente a un archivo comprimido `.tar.gz`:

```bash
docker run --rm \
  -v portainer_portainer_data:/data \
  -v $(pwd):/backup \
  alpine tar czvf /backup/portainer_backup_$(date +%F).tar.gz -C /data .

```

### Restauración

Para restaurar el estado desde una copia de seguridad:

```bash
docker compose down
docker run --rm \
  -v portainer_portainer_data:/data \
  -v $(pwd):/backup \
  alpine sh -c "rm -rf /data/* && tar xzvf /backup/<archivo_backup>.tar.gz -C /data"
docker compose up -d

```

---

## 🔄 Actualización de Versión

Para actualizar a una versión posterior de Portainer EE:

1. Modifica la variable `PORTAINER_VERSION` en el archivo `.env`.
2. Ejecuta el ciclo de actualización de Compose:
```bash
docker compose pull
docker compose up -d

```