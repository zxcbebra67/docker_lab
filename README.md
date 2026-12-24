# Часть 1

<img width="1536" height="743" alt="image" src="https://github.com/user-attachments/assets/b933259e-8846-42b1-91e2-c5d777734a35" />
<img width="1527" height="782" alt="image" src="https://github.com/user-attachments/assets/0e609e44-cc19-4174-b759-17d26924b974" />
<img width="1510" height="771" alt="image" src="https://github.com/user-attachments/assets/f30dfba6-058c-46a6-b760-f605d76a7158" />

# Часть 2

<img width="1907" height="520" alt="image" src="https://github.com/user-attachments/assets/f3abf0b9-4620-40ab-83c5-0a01d5da032c" />
<img width="1911" height="247" alt="image" src="https://github.com/user-attachments/assets/c8cc8dd5-c0e5-48dd-8dec-7acf758ee025" />
<img width="1917" height="961" alt="image" src="https://github.com/user-attachments/assets/87f426a9-ccee-440f-826d-8b27d9270498" />
<img width="1895" height="495" alt="image" src="https://github.com/user-attachments/assets/2b6d22ae-96b1-4667-a2b5-204c9ba3b1a3" />

# Часть 3
<img width="1501" height="708" alt="Снимок экрана 2026-12-21 001908" src="https://github.com/user-attachments/assets/e76ea859-f6d3-4cbb-b06b-568943147c9d" />
<img width="1078" height="232" alt="Снимок экрана 2026-12-21 002112" src="https://github.com/user-attachments/assets/10f15d96-28a9-4662-8e63-e5886b6ea03a" />
<img width="1476" height="643" alt="Снимок экрана 2026-12-21 002244" src="https://github.com/user-attachments/assets/ea658e8f-fda4-4f27-8375-e77e0362bbad" />


# Часть 4
<img width="1181" height="643" alt="image" src="https://github.com/user-attachments/assets/7ac03237-d753-4aa4-b96c-aa275aaf79be" />
<img width="1155" height="801" alt="image" src="https://github.com/user-attachments/assets/4a11653f-3bf3-44cc-aaf5-bc8a94b46d20" />
<img width="1825" height="897" alt="image" src="https://github.com/user-attachments/assets/62b9a08e-fdce-4dbd-9fab-3643756c6326" />
<img width="1917" height="963" alt="image" src="https://github.com/user-attachments/assets/c3fa661e-31e5-4569-b62b-12ff3705aecb" />

# Ответы на вопросы
1. ВМ виртуализирует аппаратное обеспечение и имеет собственную гостевую ОС. Контейнер не имеет собственного ядра ОС, использует ядро хостовой системы и изолирует процессы, сеть и фс. Изоляцию контейнера обеспечивают пространства имён и Cgroups.
2. Образ - это шаблон, из которого создаются контейнеры. Контейнер - это экземпляр образа. При удалении кнтейнера, записываемый слой удаляется. Nano установился в записываемый слой контейнера, а не в образ Ubuntu, поэтому он не сохранился.
3. Docker commit создаёт новый образ на основе текущего состояния контейнера. Docker diff показывает изменения фс контейнера относительно исходного образа. При выполнении docker commit исходные слои образа сохраняются, а изменения из записываемого слоя контейнера фиксируются в новом слое образа.
4. Нет воспроизводимости - нельзя понять, какие команды выполнялись внутри контейнера, другой разработчик не сможет гарантированно повторить процесс создания образа. Нет документирования изменений. Чтобы изменить способ установки программы, приходится вручную создавать и настраивать контейнер заново.
5. Контейнер MySQL не был доступен напрямую из внешней сети, поскольку при его запуске не использовался параметр -p (публикация порта).
6. Потому что при пересоздании контейнеров данные WordPress сохранялись не внутри контейнеров, а на хостовой файловой системе в подключённых каталогах.
7. Параметром --restart при создании контейнера.
8. Нужно указать её тег после двоеточия, по умолчанию latest. Тег latest не означает автоматически самую стабильную или последнюю проверенную версию. Он просто указывает на образ, который разработчик пометил этим тегом.
9. С помощью команды ps.
10. Передача параметров через --env-file позволяет хранить переменные окружения в отдельном файле, а не указывать каждую непосредственно в команде docker run.
11. Команда принудительно удаляет все контейнеры Docker, включая работающие и остановленные.
12. command -v docker. docker info. Первая проверяет, что докер установлен. Вторая проверяет, что докер запущен.
