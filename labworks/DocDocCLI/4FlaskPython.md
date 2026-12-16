# Dockerfile. Flask+Python (мини-проект)

* > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!
* > Никогда в разработке не используйте русские имена файлов и каталогов!
* > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
* > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!
* > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

Простой Dockerfile для небольшого веб-приложения на Python с использованием Flask

- Dockerfile - рецепт приготовления Docker-образа
- Flask — микрофреймворк для создания веб-приложений на языке программирования Python

## 1. Структура проекта

```bash
simple_flask_app/
├── app.py
├── Dockerfile
└── requirements.txt
```

- В каталоге для Docker-проектов создать одной bash-командой всю структуру для нового приложения:

`mkdir -p simple_flask_app && touch simple_flask_app/app.py simple_flask_app/requirements.txt simple_flask_app/Dockerfile simple_flask_app/.dockerignore && cd simple_flask_app`

Общая структура проета должна выглядеть так:

```bash
simple_flask_app/
├── app.py              # простое Flask-приложение
├── requirements.txt    # список зависимостей Python
└── Dockerfile          # инструкции для сборки образа
└── .dockerignore       # чтобы исключить ненужные файлы сборки
```

![mkdir](/labworks/DocDocCLI/img/img4Flack/4mkdirpsimple.png)

## 2. Содержимое файла requirements.txt:

`Flask==3.0.0`

![flask](/labworks/DocDocCLI/img/img4Flack/4requirement.png)

## 3. Содержимое файла Dockerfile:

```bash
# Базовый образ – официальный легковесный Python
FROM python:3.11-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл с зависимостями сначала (используем кэш слоёв)
COPY requirements.txt .
# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt
# Копируем остальные файлы проекта
COPY . .
# Указываем, какой порт будет слушать приложение внутри контейнера
EXPOSE 5000
# Команда для запуска приложения
CMD ["python", "app.py"]
```

![FROM](/labworks/DocDocCLI/img/img4Flack/4dockerfile.png)

## 4. Содержимое файла .dockerignore

```bash
__pycache__
*.pyc
.git
.env
```

![pycache](/labworks/DocDocCLI/img/img4Flack/4.dockerignore.png)

## 5. Содержимое файла app.py

```bash
from flask import Flask

# Создаём экземпляр приложения
app = Flask(__name__)

# Определяем маршрут для главной страницы
@app.route('/')
def hello():
    return "Hello, Docker! Привет из Flask!"

# Эндпоинт для проверки работоспособности (healthcheck)
@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# Запускаем приложение, если файл выполняется напрямую
if __name__ == '__main__':
    # Важно: слушаем на всех интерфейсах (0.0.0.0), чтобы контейнер был доступен снаружи
    app.run(host='0.0.0.0', port=5000, debug=True)
```

![fromflask](/labworks/DocDocCLI/img/img4Flack/4apppy.png)

## 6. Сборка образа

В командной строке, находясь в папке simple_flask_app, выполнить:

`docker build -t my-flask-app .`

![dockerbuild](/labworks/DocDocCLI/img/img4Flack/4dockerbuildt.png)

Флаг -t задает имя образа

## 7. Создание и запуск контейнера

`docker run -d --name my-running-app -p 8082:5000 my-flask-app`

![dockerrun](/labworks/DocDocCLI/img/img4Flack/4dockerrund.png)

## 8. Проверка работы

Откройте браузер и перейдите по адресу http://localhost:8082

![site](/labworks/DocDocCLI/img/img4Flack/4site.png)

