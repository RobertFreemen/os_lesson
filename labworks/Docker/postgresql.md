# PostgreSQL

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа с PostgreSQL, создание и запус контейнера

- Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

![dockerrund](/labworks/Docker/img/image8/8dockerrunnamemypostgres.png)

Пароль очевиден: mysecretpassword

- Подключиться:

`docker exec -it my-postgres psql -U postgres`

![dockerexec](/labworks/Docker/img/image8/8dockerexec.png)

- Выполнить несколько демонстрационных команд, например:

Получить список баз данных:

`\l`

![1](/labworks/Docker/img/image8/8%201.png)

Получить версию:

`SELECT version();`

![selectversion](/labworks/Docker/img/image8/8Selectver.png)

Выйти из БД

`exit`

![exit](/labworks/Docker/img/image8/8exit.png)