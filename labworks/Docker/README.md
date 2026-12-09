# Лабораторная работа на примере готового образа Nginx в Docker

## 1. Проверить Docker

- Получить версию установленного у вас Docker

![docker version](img/docver.png.png)

## 2. Подготовка Docker (чтобы начать работать с "чистого листа")

1. Остановить все запущенные контейнеры
2. Удалить все остановленные контейнеры
3. Удалить все неиспользуемые образы

`docker ps -a`

![docker ps -a](img/docpsa.png.png)

## 3. Получение готового образа Nginx

1. Поиск и получение готового образа на Docker Hub
2. Создание и запуск контейнера из полученного образа
3. Проверка состояния приложения из Docker-контейнера
4. Управление контейнером

- Получить, создать и запустить Nginx

`docker run -d --name my-nginx -p 81:80 nginx`

- Показать загруженный на ваш компьютер образ

`docker images`

![docker run -d --name my-nginx -p 81:80 nginx](img/docrund.png.png)

- Получить информацию по загруженному образу:

`docker inspect nginx`

![docker inspect nginx](img/docinspectnginx.png)

![docker inspect nginx](img/inspectnginx.png)

- Если нужно создать ещё один контейнер из этого образа, то:

`docker run -d --name nginx-my -p 82:80 nginx`

![docker run -d --name nginx-my -p 82:80 nginx](img/docrundp82.png)

## 4. Проверить работу контейнера

- Показать наличие загруженного файла образа

`docker images`

![docker images](img/docps-aa.png)

## 5. Управление контейнером

- Показать состояние всех контейнеров

`docker ps -a`

![docker ps -a](img/docavnytri.png.png)

- Показать подробности о контейнере

`docker inspect my-nginx`

![docker inspect my-nginx](img/docker%20inspect%20my-nginx1.png)

![docker inspect my-nginx](img/inspectmyn2.png)

![docker inspect my-nginx](img/inspectmyn3.png)

![docker inspect my-nginx](img/inspectmyn4.png)

![docker inspect my-nginx](img/inspectmyn5.png)

- Получить лог контейнера

`docker logs my-nginx`

![docker logs my-nginx](img/doclongmynginx.png.png)

- Приложений внутри Docker-контейнера:

`htop`

![htop](img/htop.png.png)

`cmatrix`

![cmatrix](img/matrix.png.png)

`hollywood`

![hollywood](img/hollywood.png.png)

- Файл index.html

![indexhtml](img/index.png.png)