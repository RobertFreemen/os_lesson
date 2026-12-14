# Запуск Ollama в контейнере

## 1. Подготовка

- Остановить все запущенные контейнеры:

`docker stop $(docker ps -q)`

- Удалить все остановленные или не запущенные (Exited, Created) учебные контейнеры:

`docker container prune`

## Вариант 1. Ollama+phi4

- Получить ollama:

`docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama`

![dockerrund](/labworks/Docker/img/image21/21.png)

- Запустите эту нейросеть и задайте ей вопрос: "Что ты можешь?"

`docker exec -it ollama ollama run phi4`

![dockerexec](/labworks/Docker/img/image21/21Whatcan.png)

- выйти из командного режима нейросети:

`/exit`

![exit](/labworks/Docker/img/image21/21exit.png)