# Dockerfile. Hello-world


* > # Для выполнения этого задания используйте WSL или любой другой Linux или Mac!
* > Никогда в разработке не используйте русские имена файлов и каталогов!

* > Никогда в разработке не используйте пробелы и спец.символы в именах файлов и каталогов!

* > Перед созданием проекта убедитесь, что порт, который собираетесь использовать не занят другим приложением!

* > Создание проекта лучше начать с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!


В каталоге для Docker-проектов создайте структуру проекта командой Bash:

mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world

- В каталоге для Docker-проектов создайте структуру проекта командой Bash:

`mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world`

![mkdirp](/labworks/DocDocCLI/img/img1HelloDock/1mldirp.png)

![newfile](/labworks/DocDocCLI/img/img1HelloDock/1newfile.png)

- Содержимое файла Dockerfile

```bash
# Используем минимальный базовый образ Alpine Linux
FROM alpine:latest
# Команда, которая выполнится при запуске контейнера
CMD ["echo", "Привет, Docker! 🐳"]
```

![FROM...CMD...](/labworks/DocDocCLI/img/img1HelloDock/1fromalpline.png)

Флаг -t задает имя образа

- Создание и запуск контейнера:

`docker run --rm hello-world`

![dockerrunrm](/labworks/DocDocCLI/img/img1HelloDock/1docrunrmhello.png)