# HTTP-сервер для раздачи файлов

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

# 2. Создание каталога и файла проекта

1. Создайте каталог HTTPserver

`mkdir HTTPserver && cd HTTPserver`

![mkdir](/labworks/Docker/img/imahe16/16mkdir.png)

![mkdir2](/labworks/Docker/img/imahe16/16mkdir2.png)

2. Создайте тестовый файл в каталоге HTTPserver

`echo "Hello from HTTP server" > test.txt`

![echo](/labworks/Docker/img/imahe16/16echohelloHTTP.png)

![echo2](/labworks/Docker/img/imahe16/16echohelloHTTP2.png)

3. Запустите простой HTTP сервер

- в Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```

![dockerrund](/labworks/Docker/img/imahe16/16docrundhttpser.png)

4. Проверьте

`curl http://localhost:8082/test.txt`

![curl](/labworks/Docker/img/imahe16/16curtlhttp.png)