# Ubuntu для тестирования команд

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Загрузка, запуск и вход во временный Ubuntu контейнер

`docker run -it --rm ubuntu:latest /bin/bash`

![docker run -it --rm ubuntu:latest /bin/bash](/labworks/Docker/img/image10/10docubunt.png)

- Установите что-нибудь внутри, например:

`apt update && apt install fastfetch`

![aptupdate](/labworks/Docker/img/image10/10aptupdat.png)

- Выполнить fastfetch:

`fastfetch`

![fastfetch](/labworks/Docker/img/image10/10fastf.png)