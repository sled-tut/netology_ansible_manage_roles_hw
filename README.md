# Домашнее задание к занятию 4 «Работа с roles»

Данный плейбук устанавливает ПО на 3 ВМ на ОС Almalinux 9, созданные в Yandex Cloud.

## Что делает playbook
Playbook разворачивает на хостах следующие приложения:
* nginx
* сlickhouse-client
* сlickhouse-common
* clickhouse-server
* git
* lighthouse
* vector

Предварительно на всех хостах был отключен SELinux, как было рекомендовано одним из пользователей в комментариях к предыдущему заданию. Соответствующие команды в формате tasks также описаны в ```site.yml```.

Для упрощения задачи используются заранее созданные roles, размещённые в репозиториях:
* https://github.com/sled-tut/vector-role
* https://github.com/sled-tut/lighthouse-role

## Параметры
IP-адреса целевых хостов заданы в файле ```inventory/prod.yml```. Версии установочных пакетов, пути установки и другие параметры заданы либо в файле ```group_vars/<software_name>.yml``` данного плейбука, либо в директории ```vars``` в отдельно взятых ролях.

## Подготовка к запуску
Все roles добавлены в файл ```requirements.yml```. Чтобы установить их, нужно выполнить команду
```ansible-galaxy install -r requirements.yml -p /roles```

## Запуск
Для запуска playbook выполняется команда ```ansible-playbook -i inventory/prod.yml site.yml```. 
