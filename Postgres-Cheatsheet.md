## Create User
[Docs](https://www.postgresql.org/docs/8.0/sql-createuser.html)
```
create database mydb;
create user myuser with encrypted password 'mypass'
grant all privileges on database mydb to myuser;
initdb -D /postgres/test/postgres_data_dir
```