# Dockerfile. Простое приложение на Python

* > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!
* > Никогда в разработке не используйте русские имена файлов и каталогов!
* > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!
* > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!
* > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

## 1. Структура проекта

```bash
my-python-app/
├── Dockerfile
└── app.py
```

- В каталоге для Docker-проектов создать одной bash-командой всю структуру для нового приложения:

`mkdir -p my-python-app && touch my-python-app/Dockerfile my-python-app/app.py && cd my-python-app`

![mkdir](/labworks/DocDocCLI/img/img3Pythonprilogenia/3mkdirfolder.png)

## 2. Содержимое файла Dockerfile

```bash
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл приложения в контейнер
COPY app.py .
# Запускаем приложение
CMD ["python", "app.py"]
```

![DOCKERFILE](/labworks/DocDocCLI/img/img3Pythonprilogenia/3mkdirmypython.png)

## 3. Содержимое файла app.py

`print("Hello from Python in Docker! 🐍")`

![printapp](/labworks/DocDocCLI/img/img3Pythonprilogenia/3apppy.png)

## 4. Сборка и запуск

- В командной строке, находясь в папке my-python-app, выполнить:

`docker build -t my-python-app .`

![dockerbuild](/labworks/DocDocCLI/img/img3Pythonprilogenia/3dockerbuildpython.png)

Флаг -t задает имя образа

- Создание и запуск контейнера:

`docker run --rm my-python-app`

Флаг --rm автоматически удаляет контейнер после остановки

- Если всё прошло успешно, вы увидите вывод: Hello from Python in Docker! 🐍

![dokcerun](/labworks/DocDocCLI/img/img3Pythonprilogenia/3docrunrmpython.png)
