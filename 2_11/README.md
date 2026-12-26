# Exercise 2.11

I containerised a PostgreSQL database as a reusable development setup, so PostgreSQL doesn't have to be installed on my machine.

To start it:
```sh
docker compose up -d
```
Connect via:
```sh
postgresql://postgres:postgres@localhost:5432/postgres
user: postgres
password: postgres
```
To stop it:
```sh
docker compose down
```
