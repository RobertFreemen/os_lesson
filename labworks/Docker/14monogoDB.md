# MongoDB (NoSQL)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение и запуск MongoDB

- Git-Bash/Linux/WSL 2.0/Mac:

```bash
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```

![dockerrun](/labworks/Docker/img/image14/14docrund,ymongo.png)

- Подключиться через shell:

`docker exec -it my-mongo mongosh`

![dockerexec](/labworks/Docker/img/image14/14docexec.png)

## 3. Выполнить несколько команд в базе данных MongoDB

- Посмотреть текущие базы данных:

`show dbs`

![showdbs](/labworks/Docker/img/image14/14showdbs.png)

- Создать/переключиться на базу:

`use myapp`

![usemyapp](/labworks/Docker/img/image14/14usemyapp.png)

- Создать коллекцию и вставить документ:

`db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })`

![dbinserone](/labworks/Docker/img/image14/14dbinsertone.png)

- Найти документы:

`db.users.find()`

![dbfind](/labworks/Docker/img/image14/14dbuserfind.png)

- Найти с фильтром:

`db.users.find({ age: { $gt: 25 } })`

![db find](/labworks/Docker/img/image14/14db%20users%20find.png)

- Обновить документ

`db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })`

![dbupdateone](/labworks/Docker/img/image14/14db%20users%20updateone.png)

- Удалить документ

`db.users.deleteOne({ name: "Иван" })`

![db deleteone](/labworks/Docker/img/image14/14db%20users%20deleteone.png)

- Посмотреть коллекции

`show collections`

![showcollections](/labworks/Docker/img/image14/14showcollections.png)

- Выйти

`exit`