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

- Войдите в контейнер:

`docker exec -it ollama /bin/bash`

- Создайте файл Modelfile:

```bash
cat > /tmp/Modelfile << 'EOF'
FROM /tmp/light-model.gguf

SYSTEM """You are Phi-4-mini, a helpful AI assistant."""

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 16384

TEMPLATE """<|system|>
{{ .System }}<|end|>
<|user|>
{{ .Prompt }}<|end|>
<|assistant|>
{{ .Response }}<|end|>"""
EOF
```

![cat](/labworks/Docker/img/image21/21catmodefile.png)

- Создайте модель в Ollama:

`ollama create phi4-mini-custom -f /tmp/Modelfile`

![dockexec](/labworks/Docker/img/image21/21ollamacreate.png)

- Проверка доступных моделей:

`docker exec -it ollama ollama list`

![docexecollamalist](/labworks/Docker/img/image21/21dockexecitlist.png)

- Запустите модель

`docker exec -it ollama ollama run phi4-mini-custom`

- Появится чат диалога с нейросетью, в котором вы зададите вопрос:

`What can you do?`

или по-русски:

`Ты умеешь?`

![dockerexecollamarun](/labworks/Docker/img/image21/21docexecitollamaphi4custom.png)

- выйти из диалога:

`/exit`

и

`/bye`

