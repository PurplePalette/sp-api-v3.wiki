## Required system
- Python > 3.8
- Poetry > 1.11
- MySQL or MariaDB server
- S3 server
- Firebase emulator server
  - Node.js
  - firebase-tools

## First Setup
Please refer this, when you start development.

### Setup required servers with docker-compose
docker-compose.yaml includes below:
- MinIO
- MariaDB
- Adminer
- Firebase Emulator (FOR USE AT GITHUB CI)

```bash
docker-compose up -d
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

### Run firebase auth emulator (Require this to run test locally)
```bash
npm install -D firebase-tools
cd sonolus-fastapi
npm firebase emulators:start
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