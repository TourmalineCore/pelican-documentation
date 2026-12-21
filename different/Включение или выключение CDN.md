# Включение или выключение CDN

Переключение состояние CDN проходит в 2 этапа:
1. Изменение переменной CDN_ENABLED в [pelican-ui](https://github.com/TourmalineCore/pelican-ui/blob/master/.github/workflows/prod-env-docker-build-and-push.yml).
1. Деплой сервиса с обновленным состоянием CDN.

## Изменение переменной CDN_ENABLED

Для переключения состояния CDN выполните следующие шаги:
1. Откройте [pelican-ui/.github/workflows/prod-env-docker-build-and-push.yml](https://github.com/TourmalineCore/pelican-ui/blob/master/.github/workflows/prod-env-docker-build-and-push.yml)
2. Найдите переменную `CDN_ENABLED` и измените на нужное значение:
- true - CDN включен
- false - CDN выключен
3. Сохраните изменения

## Деплой сервиса с обновленным состоянием CDN

Для того, чтобы вручную задеплоить сервис с обновленным состоянием CDN, нужно запустить job pelican-env-synchronizer. Для этого выполните следующие шаги:
> pelican-env-synchronizer может задеплоить обновлённое состояние автоматически в 05:00 по местному времени г. Челябинска (UTC +5)

1. Убедитесь, что репозиторий [pelican-prod-env](https://github.com/TourmalineCore/pelican-prod-env) содержит внесённые изменения
2. Подключитесь к ВМ, на которой развёрнут проект, после чего переключитесь на учетную запись супер-пользователя
```bash
sudo bash
```
3. Перейдите в рабочую директорию проекта
```bash
cd pelican-prod-env
```
4. Создайте job pelican-env-synchronizer
```bash
devcontainer exec --workspace-folder . kubectl create job pelican-env-synchronizer --from=cronjob/pelican-env-synchronizer -n <<NAMESPACE>>
```