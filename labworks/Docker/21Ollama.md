## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

# Вариант 1. Ollama+phi4

- Получить ollama:

`docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama`

![dockerrund](/labworks/Docker/img/image21/21.png)