# Special Course Homework No. 3

Assignment completed by Andrei Moiseikin, Group 202.

### Preparation

Everything was tested on macOS. To run the project, install Docker Desktop and then execute the following command:

```docker compose up --build```

To remove the container, execute the following command:

```docker compose down```

There must be a `dir` folder where all the main MinIO data will be stored.

### Adding and deleting files using a Python script

To automatically add photos, use the Dockerfile in the `/data-uploader` folder to add a file named `data-{index}.jpg`.

If an error occurs with this file, it will be displayed in the console. If the file is uploaded, the console will display `Uploaded data-1.jpg`.

### Errors

```data-uploader-1  | Bucket already exists or failed: An error occurred (BucketAlreadyOwnedByYou) when calling the CreateBucket operation: Your previous request to create the named bucket succeeded and you already own it.``` - The bucket already exists.

```Failed to upload data-4.jpg: [Errno 2] No such file or directory: 'data-4.jpg'``` - The files have run out or the file does not exist.

```Failed to upload data-50.txt: Failed to upload data-50.txt to test-bucket/data-50.txt: An error occurred (IncompleteBody) when calling the PutObject operation: You did not provide the number of bytes specified by the Content-Length HTTP header.``` - Storage space has run out or there is an internet connection problem.

### Why is it possible to exceed the bucket quota under certain conditions?

During development, I noticed that when I add 1 MB files every second, the total number of megabytes increases over time. Possibly, MinIO does not have enough time to calculate the total size of all the files, allowing the limit to be exceeded. As I understand it, MinIO analyzes everything again to check the limit. If a file is uploaded while the quota has not yet been exceeded and the analysis has not finished, the quota may be exceeded as a result.

---

# Дз по спецкурсу номер 3
Задание выполненно Моисейкиным Андреем 202 группа
### Приготовление

Все тестировалось на mac os. Для запуска нужно установить Docker desktop, затем прописать прописать команду:

```docker compose up --build```

Для удаления контейнера нужно прописать команду:

```docker compose down```

Должна быть папка дир, где будут находится все основные данные minio
### Добавление и удаление файлов через скрипт питона

Чтобы добавить автоматически фото, нужно через Dockerfile в папке /data-uploader
Добавить файл с именем data-{index}.jpg

В консоли будет показыватся ошибка с этим файлом если она будет. Если он загружен. то выведит ```Uploaded data-1.jpg```
### Ошибки

```data-uploader-1  | Bucket already exists or failed: An error occurred (BucketAlreadyOwnedByYou) when calling the CreateBucket operation: Your previous request to create the named bucket succeeded and you already own it.``` - Бакет уже создан

```Failed to upload data-4.jpg: [Errno 2] No such file or directory: 'data-4.jpg'``` - Кончились или нет файла
```Failed to upload data-50.txt: Failed to upload data-50.txt to test-bucket/data-50.txt: An error occurred (IncompleteBody) when calling the PutObject operation: You did not provide the number of bytes specified by the Content-Length HTTP header.```- Место кончилось или проблема интернета
### в определённой ситуации получается пробивать квоту бакета - почему?

На стадии прогерства заметил, что когда добавляю файлики по 1 мб каждую секунду, число общего мегабайт увеличивается со временем. Возможно из-за этого Minio не успевает просто обработать сумму обьема всех файлов, и обходит лимит. Как я понял, чтобы проверить лимит, он анализирует все занаво. Если в момент проскрчить, когда квота не прывышена и анализ не закончился, то за счет этого может быть превышение квоты
