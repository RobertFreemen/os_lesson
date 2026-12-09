# Adminer (альтернатива phpMyAdmin)

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

![docker container prune](/labworks/Docker/img/image4/DockerPrune%20(2).png)

## 2. Установка и запуск

- Запустите Adminer в Git-Bash/Linux/WSL 2.0/Mac

```bash
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

![dockerrundnameadminerpadminerlatest](/labworks/Docker/img/image4/DockerrundAdminer.png)

- Откройте в браузере: http://localhost:8084

![siteAdminer](/labworks/Docker/img/image4/siteAdminer.png)