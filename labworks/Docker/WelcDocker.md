# Welcome to Docker

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

![docker container prune](/labworks/Docker/img/image/doccontanprun.png)

## 2. Перед созданием проекта убедитесь, что порт 8088 не занят другим приложением!

 netstat -tuln | grep :8088

## 3. Загрузить образ, создать и запустить контейнер

`docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker`

![docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker](/labworks/Docker/img/image/docrundp8088.png)

- Зайти в контейнер

Повыполнять разные команды:

Показать ин-фу по ОС

`uname -a`

![uname -a](/labworks/Docker/img/image/unamea.png)

`cat /etc/os-release`

![cat /etc/os-release](/labworks/Docker/img/image/catetcos.png)

Диспетчер ресурсов

`top`

![Диспетчер ресурсов](/labworks/Docker/img/image/top.png)

`tree`

![tree](/labworks/Docker/img/image/tree.png)

![tree](/labworks/Docker/img/image/2026-12-04_11-06-00.png)

![tree](/labworks/Docker/img/image/2026-12-04_11-06-24.png)

![tree](/labworks/Docker/img/image/2026-12-04_11-06-44.png)

![tree](/labworks/Docker/img/image/2026-12-04_11-07-01.png)

![tree](/labworks/Docker/img/image/2026-12-04_11-07-27.png)

![tree](/labworks/Docker/img/image/tree%20final.png)

- Обновить источники приложений

`apk update && apk upgrade`

![apk update && apk upgrade](/labworks/Docker/img/image/apkupdat.png)

- Установить приложение

`apk add fastfetch`

- Запустить приложение

`fastfetch`

![fastfetch](/labworks/Docker/img/image/fastfethc.png)

- Выйти из контейнера

![Выйти из контейнера](/labworks/Docker/img/image/exit.png)