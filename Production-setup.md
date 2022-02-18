## Required system
- Python 3.8
- Poetry > 1.11
- MySQL or MariaDB server
- S3 server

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


## Transfer from [sonolus-uploader-core2](https://github.com/PurplePalette/sonolus-uploader-core2)
If you aren't new to our projects, you can move from old api.
Please set valid `.env` before run this transfer.

```bash
poetry run task transfer
(Input old api db folder)
Users/Levels will transfered to new database
```