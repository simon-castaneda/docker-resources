# docker-resources

Colección de configuraciones de **Docker Compose** listas para levantar herramientas DevOps y servicios de bases de datos en entornos locales o de desarrollo.

## Requisitos previos

- [Docker](https://docs.docker.com/get-docker/) >= 20.x
- [Docker Compose](https://docs.docker.com/compose/install/) >= 2.x
- Variable de entorno `$VOLUMES` definida apuntando al directorio donde se almacenarán los datos persistentes (ej. `export VOLUMES=/opt/docker/volumes`)

## Estructura del repositorio

```
docker-resources/
└── docker-compose/
    ├── apps-devops/
    │   ├── gitlab/          # GitLab CE + GitLab Runner
    │   ├── jenkins/         # Jenkins (JDK 8)
    │   ├── portainer/       # Portainer CE (gestión visual de Docker)
    │   └── sonarqube/       # SonarQube + PostgreSQL
    └── other-apps/
        └── bd-mysql/        # MySQL + phpMyAdmin
```

## Servicios disponibles

### apps-devops

#### GitLab CE
Control de versiones y CI/CD self-hosted.

| Servicio        | Puerto local | Imagen                          |
|-----------------|--------------|---------------------------------|
| gitlab          | 8085         | `gitlab/gitlab-ce:14.5.4-ce.0`  |
| gitlab-runner   | —            | `gitlab/gitlab-runner:ubuntu`   |

Volúmenes requeridos en `$VOLUMES/gitlab/`:
- `config/` → `/etc/gitlab`
- `logs/` → `/var/log/gitlab`
- `data/` → `/var/opt/gitlab`
- `gitlab-runner/config/` → `/etc/gitlab-runner`

```bash
cd docker-compose/apps-devops/gitlab
docker compose up -d
```

---

#### Jenkins
Servidor de integración continua.

| Servicio | Puerto local | Imagen                      |
|----------|--------------|-----------------------------|
| jenkins  | 8082         | `jenkins/jenkins:slim-jdk8` |

Volumen requerido en `$VOLUMES/jenkins/` → `/var/jenkins_home`

```bash
cd docker-compose/apps-devops/jenkins
docker compose up -d
```

---

#### Portainer CE
Interfaz web para gestionar contenedores, imágenes y volúmenes de Docker.

| Servicio  | Puerto local | Imagen                         |
|-----------|--------------|--------------------------------|
| portainer | 9000         | `portainer/portainer-ce:latest`|

Volumen requerido en `$VOLUMES/portainer-data/` → `/data`

```bash
cd docker-compose/apps-devops/portainer
docker compose up -d
```

---

#### SonarQube
Plataforma de análisis estático de código con base de datos PostgreSQL.

| Servicio   | Puerto local | Imagen        |
|------------|--------------|---------------|
| sonarqube  | 9005         | `sonarqube`   |
| postgresql | —            | `postgres`    |

Credenciales de la base de datos (por defecto):
- Usuario: `sonar`
- Contraseña: `sonar`

Volúmenes requeridos en `$VOLUMES/`:
- `sonarqube/sonarqube_conf/`
- `sonarqube/sonarqube_data/`
- `sonarqube/sonarqube_extensions/`
- `sonarqube/sonarqube_bundled-plugins/`
- `postgres/postgresql/`
- `postgres/postgresql_data/`

```bash
cd docker-compose/apps-devops/sonarqube
docker compose up -d
```

> **Nota:** SonarQube requiere que el parámetro del kernel `vm.max_map_count` sea al menos `262144`.
> Ejecutar: `sudo sysctl -w vm.max_map_count=262144`

---

### other-apps

#### MySQL + phpMyAdmin
Base de datos relacional con interfaz de administración web.

| Servicio    | Puerto local | Imagen       |
|-------------|--------------|--------------|
| basededatos | 3306         | `mysql`      |
| adminerbd   | 8086         | `phpmyadmin` |

Variables de entorno requeridas:
- `$PASSBD` — contraseña del usuario `root` de MySQL
- `$VOLUMES` — directorio de datos persistentes (`$VOLUMES/databd/`)

```bash
cd docker-compose/other-apps/bd-mysql
docker compose up -d
```

## Variables de entorno globales

Antes de levantar cualquier servicio, exportar las siguientes variables en el shell o definirlas en un archivo `.env` en la raíz del proyecto:

```bash
export VOLUMES=/ruta/a/tus/volumenes
export PASSBD=tu_password_mysql
```

## Comandos útiles

```bash
# Levantar un servicio en segundo plano
docker compose up -d

# Ver logs de un servicio
docker compose logs -f <nombre_servicio>

# Detener y eliminar contenedores
docker compose down

# Detener y eliminar contenedores + volúmenes
docker compose down -v
```
