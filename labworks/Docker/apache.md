# Apache со статический сайтом внутри контейнера

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры

`docker container prune`

![docker container prune](/labworks/Docker/img/image2/apachDockerprune.png)

## 2. Получить образ, создать и запустить контейнер

`docker run -d --name my-apache -p 8081:80 httpd`

![docker run -d --name my-apache -p 8081:80 httpd](/labworks/Docker/img/image2/dockerrun8081.png)

![file](/labworks/Docker/img/image2/file.png)

## 3. Редактирование веб-страницы в контейнере

- Зайти в контейнер

`docker exec -it my-apache bash`

![docker exec -it my-apache bash](/labworks/Docker/img/image2/dockerexecit.png)

- Установить в контейнере текстовый редактор командной строки Micro:

`apt update && apt install -y micro`

![apt update && apt install -y micro](/labworks/Docker/img/image2/aptupdatemicro.png)

- Открыть файл index.html для редактирования содержимого

`micro /usr/local/apache2/htdocs/index.html`

![micro /usr/local/apache2/htdocs/index.html](/labworks/Docker/img/image2/microusr.png)

- Отредайтируйте и сохраните по Ctrl+S и выйти из режима редактирования по Ctrl+Q или F4

![metacharsetUTF-8](/labworks/Docker/img/image2/redactibveindex.png)

- Выйти из контейнера:

![exit](/labworks/Docker/img/image2/exitapach.png)

