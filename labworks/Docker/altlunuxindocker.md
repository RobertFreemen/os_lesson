# Alt Linux в Docker

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

- Загрузить готовый образ Alt

`docker pull alt:sisyphus`

![docker pull alt:sisyphus](/labworks/Docker/img/image5/dockerpullsisyphys.png)

- Запустить и использовать

`docker run -ti --rm --name alt alt:sisyphus /bin/bash`

![docker run -ti --rm --name alt alt:sisyphus /bin/bash](/labworks/Docker/img/image5/dockerrinitaltaltsys.png)

- Установить приложение Fastfetch в контейнере

`apt-get update && apt-get install fastfetch`

![apt-get update && apt-get install fastfetch](/labworks/Docker/img/image5/aptupdatefastfethc.png)

- Запустить Fastfetch

`fastfetch`

![fastfetch](/labworks/Docker/img/image5/fastfetchaltlinux.png)

- Выйти из контейнера с Alt

`exit`

![exit](/labworks/Docker/img/image5/exitaltlindock.png)