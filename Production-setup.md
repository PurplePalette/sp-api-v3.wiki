## Required system
- Python > 3.8
- Poetry > 1.11
- MySQL or MariaDB server
- S3 server
- Firebase

## First setup without docker
- Install packages
  - `poetry install --no-dev`
- Create credential value
  - `poetry run task credential`
  - It converts google credential as base64 string for use in env
- Copy `example.env` to `.env` then set variables
  - Change database/ports/volumes to you want
- Create database schema
  - `poetry run task migrate`
  - Be careful, you need `task` before migrate.
- Insert minimal database data
  - `poetry run task seed`
  - Be careful, you need `task` before seed.
- Run server
  - `poetry run start`

## First setup with docker
- Copy `example.env` to `.env` then set variables
  - Change database/ports/volumes to you want
- Change volume mount of first seeding at `docker-compose.yaml` (optional)
  - Files at `/app/seeds/production` in container or `/seeds/production` in repo are first seeding files.
- Run server
  - `docker-compose up -d'
- Run migrate/seed
  - `docker-compose exec service poetry run task migrate`
  - `docker-compose exec service poetry run task seed`

## Transfer from [sonolus-uploader-core2](https://github.com/PurplePalette/sonolus-uploader-core2)
If you aren't new to our projects, you can move from old api.
Please set valid `.env` before run this transfer.

```bash
poetry run task transfer
(Input old api db folder)
Users/Levels will transfered to new database
```