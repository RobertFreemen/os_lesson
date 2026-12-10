# Node.js для JavaScript

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание и запуск контейнера с Node.js

- Запустить Node.js REPL:

`docker run -it --rm node:alpine node`

![dockerrun](/labworks/Docker/img/image12/12docitnode.png)

- И запустить скрипт:

`console.log('Hello from Docker!');`

![console.log](/labworks/Docker/img/image12/12consolelog.png)

- Для выхода из консоли:

`.exit`