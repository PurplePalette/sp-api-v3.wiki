## Required system
- Python > 3.8
- Poetry > 1.11
- MySQL or MariaDB server
- S3 server
- Firebase emulator server
- SUS Conversion server

## First Setup
Please refer this, when you start development.

### Setup required servers with docker-compose
docker-compose.yaml includes below:
- MinIO
- MariaDB
- Adminer
- Firebase Emulator
- SUS Conversion server

```bash
docker-compose up -d
```

```bash
version: "3.4"

services:
  # 8080
  api:
    image: dosugamea/sonolus-fastapi:dev
    volumes:
      - ./db-to-migrate:/app/old/db
    networks:
      - nginx-proxy-net
      - bridge
    environment:
      - DB_HOST=database
      - PORT_DB=3306
      - DB_USER=sonolus
      - DB_PASS=sonolus
      - DB_NAME=sonolus
      - SERVER_PREFIX=SweetPotato3
      - CDN_ENDPOINT=http://localhost:9000
      - S3_ENDPOINT=http://minio:9000
      - S3_BUCKET=sonolus
      - S3_KEY=s3-keyword
      - S3_SECRET=s3-secret
      - SUS_SERVICE_ENDPOINT=http://sus:8080
      - IMAGE_SERVICE_ENDPOINT=http://sus:8080
      - MUSIC_SERVICE_ENDPOINT=http://sus:8080
      - FIREBASE_API_KEY=API_ACCESS_KEY
      - FIREBASE_CRED=SPECIAL_ENCODED_BASE64_CREDENTIAL
  # 8080
  sus:
    image: dosugamea/sonolus-sus-server:latest
    depends_on:
      - api
    networks:
      - bridge
    environment:
      S3_KEY: s3-keyword
      S3_SECRET: s3-secret
      S3_BUCKET: sonolus
      S3_ENDPOINT: http://minio:9000
  # 3306: db
  database:
    image: mariadb
    restart: always
    command: mysqld --character-set-server=utf8mb4 --collation-server=utf8mb4_general_ci
    volumes:
      - ./sonolus-db:/var/lib/mysql:delegated
    networks:
      - bridge
    environment:
      - MYSQL_ROOT_Host='%'
      - MYSQL_ROOT_PASSWORD=sonolus
      - MYSQL_DATABASE=sonolus
      - MYSQL_USER=sonolus
      - MYSQL_PASSWORD=sonolus
      - TZ='Asia/Tokyo'
  # 8080: frontend
  adminer:
    image: adminer:latest
    restart: always
    networks:
      - nginx-proxy-net
      - bridge
    depends_on:
      - database
  # 9000: API 9001: frontend
  minio:
    image: minio/minio
    volumes:
      - ./sonolus-files:/sonolus
    environment:
      MINIO_ACCESS_KEY: s3-keyword
      MINIO_SECRET_KEY: s3-secret
    command: ["server", "--console-address", ":9001", "sonolus"]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:9000/minio/health/live"]
      interval: 30s
      timeout: 20s
      retries: 3
    networks:
      - nginx-proxy-net
      - bridge
  createbuckets:
    image: minio/mc
    depends_on:
      - minio
    entrypoint: >
      /bin/sh -c "
      until (/usr/bin/mc config host add myminio http://minio:9000 s3-keyword s3-secret) do echo '...waiting...' && sleep 1; done;
      /usr/bin/mc mb myminio/sonolus;
      /usr/bin/mc policy download myminio/sonolus;
      exit 0;
      "
    networks:
      - bridge
networks:
  nginx-proxy-net:
    external: true
  bridge:
```

### Enable Visual Studio Code settings

```bash
cp .vscode/settings.default.json .vscode/settings.json
```

### Install dependency
```bash
poetry install
```

### Input environment values
```bash
copy .env_example .env
nano .env (change this if needed, you won't need if using docker-compose)
```

### Run database migrate
```bash
poetry run task migrate
```

### Run database seeding
```bash
poetry run task seed
```

### Start develop
- You can tests from VSCode `tests` panel
- You can run dev server from VSCode `Run And Debug ` panel

## Database update setup
Please refer this, when you want to change database tables.

### Add orm model to alembic import (If needed)
```bash
(open alembic > env.py)
from src.database.objects import (
  AnnounceSave,
  BackgroundSave...
) <- Add new object
```

### Create database migration
```bash
alembic revision --autogenerate -m "[message]"
(Edit generated file at alembic > versions)
```

### Run database migration
```bash
poetry run task migrate
```

### Run database rollback (if you made something wrong)
```
alembic downgrade -1
```


## Before pushing repository
Please do these checks at locally before push.

### Run Lint

```bash
poetry run pysen run lint
```

### Run format

```bash
poetry run pysen run format
```

### Run test
```bash
poetry run pytest
(or run tests from vscode testing tab)
```

## Package Setup
When want to add package

### Add package
```bash
poetry add [package name]
```

### Add package only for dev
```bash
poetry add [package name] --dev
```

### Remove package (if you made something wrong)
```bash
poetry remove [package name]
```