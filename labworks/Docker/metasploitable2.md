# Metasploitable2 docker

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Получение образа, создание контейнера и его запуск

Получить Docker-образ (image):

`docker pull tleemcjr/metasploitable2`

![docker pull tleemcjr/metasploitable2](/labworks/Docker/img/image7/7dockerpulltleemcjr.png)

Cоздать и запустить контейнер, войти в него:

`docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"`

![docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"](/labworks/Docker/img/image7/7dockerrunnamemetasplotable.png)

## 3. Управление контейнером и его образом

Остановить контейнер и выйти из него:

`exit`

![exit](/labworks/Docker/img/image7/7exit.png)

Удалить контейнер:

`docker rm metasploitable2`

![docker rm metasploitable2](/labworks/Docker/img/image7/7dockerrmmeta.png)

Удалить образ:

`docker rmi tleemcjr/metasploitable2`

![docker rmi tleemcjr/metasploitable2](/labworks/Docker/img/image7/7dockerrmitleemcjr.png)