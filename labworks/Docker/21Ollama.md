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

## Вариант 2. Ollama + Open WebUI

- Перед выполнением 2 варианта рекомендуется выполнить подготовку Docker, чтобы начать с "чистого листа"

`docker run -d -p 3000:8081 -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama`

![dockerrund](/labworks/Docker/img/image21/21%202%20dockerrund.png)

- Открыть чат в браузере

или через другой порт:

```bash
docker run -d -p 8081:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```

![docerrundp8081](/labworks/Docker/img/image21/21%202%20docrundp8081.png)

- Загрузить модель, например llama3.2:1b

`docker exec -it open-webui ollama pull llama3.2:1b`

![dockerexecllama](/labworks/Docker/img/image21/21%202%20docexecllama32.png)

- показать установленные модели:

`docker exec -it open-webui ollama list`

![dockerexeclist](/labworks/Docker/img/image21/21%202%20list.png)

- Открыть чат в браузере

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

- Задайте ей вопрос: "Что ты можешь?"

![site](/labworks/Docker/img/image21/21%202%20site.png)