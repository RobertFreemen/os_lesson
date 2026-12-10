# Python для запуска скриптов

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## 2. Создание проекта

1. Создайте Python скрипт в папке my_python_script

- создать каталог и перейти в него:

`mkdir my_python_script && cd my_python_script`

![mkdir](/labworks/Docker/img/image11/11mkdir.png)

- создать скрипт:

`echo "print('Hello from Python in Docker')" > script.py`

![echo](/labworks/Docker/img/image11/11echo.png)

2. Запустите скрипт в контейнере с Python

`docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py`

![dockerrun](/labworks/Docker/img/image11/11docrunrmv.png)

- выйти из контейнера по 

`exit`