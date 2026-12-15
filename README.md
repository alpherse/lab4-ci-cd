# ИТ/ЛР4/CI-CD

## Задача 1

С помощью docker compose были подняты gitlab и nexus. позже был добавлен gitlab runner

[docker-compose.yaml](assets/docker-compose.yaml).

В `/etc/hosts` добавлены доменные имена `gitlab.local` и `nexus.local`

Gitlab (http://gitlab.local:8081):

![GitLab](assets/1-1.png)

Nexus (http://nexus.local:8082):

![Nexus](assets/1-2.png)

## Задача 2

Создано python-приложение с тестами:

- [text_tool.py](assets/text_tool.py)
- [test_text_tool.py](assets/test_text_tool.py)
- [requirements.txt](assets/requirements.txt)

Файлы загружены в репозиторий `python-lab` на гитлаб

![Структура репозитория](assets/2.png)

## Задача 3

### 3.1

Зарегистрирован gitlab runner `lab4-runner` с docker executor

В файле [.gitlab-ci.yml](assets/.gitlab-ci.yml) настроен job `test` для автотестов при каждом пуше

### 3.2

- В nexus создан репозиторий `docker-hosted` на порту 5000 и активирован docker bearer token realm
- Адрес `nexus.local:5000` добавлен в `insecure-registries`
- На гитлабе созданы переменные `NEXUS_USER` и `NEXUS_PASSWORD`

В файл [.gitlab-ci.yml](assets/.gitlab-ci.yml) добавлен job `build_and_push` для сборки и отправки докер-образа

- [Dockerfile](assets/Dockerfile)
- [.gitlab-ci.yml](assets/.gitlab-ci.yml)

Пайплайн успешно выполнен за 43 секунды

![Успешный пайплайн](assets/3-1.png)

Докер-образ опубликован в нексус

![Docker-образ в Nexus](assets/3-2.png)