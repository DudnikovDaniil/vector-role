# Домашнее задание к занятию 4 «Работа с roles»
## Роль Vector

**Выполнил:** Dudnikov-Daniil

##  Навигация

| Репозиторий | Ссылка |
|-------------|--------|
| [vector-role](https://github.com/DudnikovDaniil/vector-role) | Текущий репозиторий |
| [lighthouse-role](https://github.com/DudnikovDaniil/lighthouse-role) | Роль Lighthouse |
| [ansible-playbook](https://github.com/DudnikovDaniil/ansible-playbook) | Основной playbook |

---

[![Ansible](https://img.shields.io/badge/Ansible-2.20+-blue.svg)](https://www.ansible.com/)
[![Vector](https://img.shields.io/badge/Vector-0.55.0-green.svg)](https://vector.dev/)

##  Описание

Роль для установки и настройки **Vector** — observability data pipeline.

##  Структура роли

![Vector Role Tree](images/vector-role-tree.png)
![Vector Status](images/vector-status.png)

##  Ссылки на файлы роли

| Файл | Описание |
|------|----------|
| [defaults/main.yml](defaults/main.yml) | Переменные по умолчанию |
| [handlers/main.yml](handlers/main.yml) | Обработчики |
| [tasks/main.yml](tasks/main.yml) | Основные задачи |
| [templates/vector.service.j2](templates/vector.service.j2) | systemd сервис |
| [templates/vector.toml.j2](templates/vector.toml.j2) | Конфигурация Vector |

##  Использование

```bash
- hosts: all
  become: yes
  roles:
    - vector-role
```

##  Версии

| Тег | Версия Vector |
|-----|---------------|
| v1.0.0 | 0.55.0 |
