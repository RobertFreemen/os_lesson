# LibreDB Studio

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Создание и запуск LibreDB Studio

`docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest`

![dockerrunp](/labworks/Docker/img/image22/22dockerrunlatest.png)

![dockerrunp2](/labworks/Docker/img/image22/22dockerrunlatest2.png)

- в консоле вы увидите сгенерированные автоматически e-mail и пароль, которые введёте в Sing In интерфейса приложения в браузере http://localhost:3000

Открыть в браузере http://localhost:3000

![site](/labworks/Docker/img/image22/22site.png)

![site2](/labworks/Docker/img/image22/22site2.png)

## 3. Удалить проект

- Получаем имя

`docker ps -a`

![dockerpsa](/labworks/Docker/img/image22/22docpsa.png)

- останавливаем его, если запущен

`docker stop имя_контейнера`

- удаляем контейнер

`docker rm имя_контейнера`

![dockerstop](/labworks/Docker/img/image22/22dockerstop%20docrm.png)

- получаем имя образа

`docker images`

![docimages](/labworks/Docker/img/image22/22docker%20images.png)

- и удаляем

`docker image rm ghcr.io/libredb/libredb-studio:latest`

![docimagerm](/labworks/Docker/img/image22/22docimagesrm.png)