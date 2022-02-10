## Required system
- Python 3.8
- Poetry > 1.11
- MySQL or MariaDB server

## First setup
- Install packages
  - `poetry install`
- Copy `example.env` to `.env`
  - Change database/ports/volumes to you want
- Create database schema
  - `poetry run task migrate`
  - Be careful, you need `task` before migrate.
- Insert minimal database data
  - `poetry run task seed`
  - Be careful, you need `task` before seed.
- Run server
  - `poetry run serve`