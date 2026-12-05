# Налаштування локальної ОС Linux за допомогою Ansible

**Виконав:** Кузьменко Георгій, група ІСТ-23-1

Playbook `local.yml` однією командою `ansible-playbook local.yml -K` приводить робочу станцію до потрібного стану. Ansible керує тією ж машиною, на якій запущений, через локальне підключення `ansible_connection=local`, без SSH.

## Середовище

| Параметр | Значення |
|---|---|
| ОС | Kali GNU/Linux Rolling 2026.4 (VirtualBox), ядро 7.1.5 |
| Ansible | ansible-core 2.22.0 (пакет `ansible` 15.0.0) |
| Python | 3.14.7 |
| Колекції | ansible.posix 2.2.2, community.crypto 3.5.1, community.general 14.0.1 |
| ansible-lint | 26.4.0 |

Kali побудована на Debian, тому Ansible встановлено зі штатного репозиторію (варіант Б з методички):

```bash
sudo apt update
sudo apt install -y ansible ansible-lint
```

## Структура проєкту

```
ansible-local/
├── ansible.cfg              # налаштування: інвентар, sudo
├── inventory.ini            # localhost з ansible_connection=local
├── requirements.yml         # колекції community.general, community.crypto, ansible.posix
├── local.yml                # основний playbook
├── group_vars/
│   └── local.yml            # змінні проєкту
├── templates/
│   ├── index.html.j2        # сторінка локального сайту
│   ├── nginx_dev.conf.j2    # конфігурація сайту nginx
│   └── ssh_config.j2        # ~/.ssh/config
└── report/                  # матеріали звіту (виводи команд і скріншоти)
```

## Запуск

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook local.yml --syntax-check
ansible-playbook local.yml -K
```

## 1. Встановлення та перші кроки

Вивід `ansible --version`, список колекцій, `ansible-inventory --graph` і ad-hoc команда `ping`:

![ansible --version, inventory, ping](report/screenshots/01_version_inventory_ping.jpg)

Текстові версії: [report/ansible_version.txt](report/ansible_version.txt), [report/inventory_graph.txt](report/inventory_graph.txt).

```
@all:
  |--@ungrouped:
  |--@local:
  |  |--localhost
```

## 2. Виконані задачі

| № | Задача | Модулі | become |
|---|---|---|---|
| 5.1 | Ім'я хоста `ws-kuzmenko`, запис у `/etc/hosts`, часовий пояс `Europe/Kyiv`, локаль `uk_UA.UTF-8` | `hostname`, `lineinfile`, `community.general.timezone`, `community.general.locale_gen` | так |
| 5.2 | `upgrade: safe`, встановлення `base_packages`, видалення `removed_packages`, служба `unattended-upgrades`, каталоги `dev_dirs` | `apt`, `service`, `file` | так / ні для каталогів |
| 5.3 | `~/.ssh` (0700), ключ ed25519 без перезапису, `~/.ssh/config` з шаблону (0600), вивід публічного ключа через `register` | `file`, `community.crypto.openssh_keypair`, `template`, `debug` | ні |
| 5.4 | nginx, вимкнений сайт `default`, `/var/www/dev` з власником `kali`, сайт на `127.0.0.1:8080`, handler `Reload nginx`, перевірка `uri` (код 200) | `apt`, `file`, `template`, `service`, `uri`, `meta` | так / ні для `index.html` |

Play виконується від звичайного користувача, а `become: true` стоїть лише на задачах, що змінюють систему. Тому файли в домашньому каталозі й `index.html` належать користувачу `kali`, а не root.

Після зміни імені хоста спрацьовує handler `Оновити факти`, який одразу застосовується через `flush_handlers`. Завдяки цьому сторінка `index.html` одразу отримує нове ім'я хоста.

## 3. Запуски playbook

### Перший запуск

`changed=17`: система налаштована з нуля.

![PLAY RECAP першого запуску](report/screenshots/02_run1_recap.jpg)

```
PLAY RECAP *********************************************************************
localhost                  : ok=25   changed=17   unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

### Повторний запуск

`changed=0`: ідемпотентність.

![PLAY RECAP повторного запуску](report/screenshots/03_run_repeat_changed0.jpg)

```
PLAY RECAP *********************************************************************
localhost                  : ok=23   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

### Усі запуски

| Файл | Результат | Коментар |
|---|---|---|
| [run1.txt](report/run1.txt) | ok=25 changed=17 | перше налаштування системи |
| [run2.txt](report/run2.txt) | ok=23 changed=1 | змінився лише `index.html`: під час першого запуску `upgrade: safe` оновив Kali з 2026.2 до 2026.4, а факти про версію ОС були зібрані до оновлення |
| [run3.txt](report/run3.txt) | ok=23 changed=0 | система в цільовому стані |
| [run4.txt](report/run4.txt) | ok=23 changed=0 | після виправлення зауваження `ansible-lint` (див. нижче) |

## 4. Перевірка результату

### 5.1 і 5.2

`hostnamectl`, `/etc/hosts`, `timedatectl`, `locale -a`, встановлені й видалені пакети, стан `unattended-upgrades`:

![Перевірка 5.1 і 5.2](report/screenshots/04_check_5.1_5.2.jpg)

### 5.3 і 5.4

Права на `~/.ssh`, ключі, `~/.ssh/config`, каталог сайту, `sites-enabled`, `listen`, `curl http://127.0.0.1:8080`:

![Перевірка 5.3 і 5.4](report/screenshots/05_check_5.3_5.4.jpg)

Публічний ключ, виведений задачею `debug` через `register`:

```
TASK [Показати публічний ключ] *************************************************
ok: [localhost] => {
    "msg": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMLPWylHRqmGyqUpRPVZAQXGn98lqj5BMtguR9RySmVD"
}
```

### Сторінка http://127.0.0.1:8080

![Сторінка локального сайту](report/screenshots/06_site_127.0.0.1_8080.jpg)

## 5. Стан системи «до» і «після»

Повні виводи `hostnamectl`, `timedatectl` і `ufw status`: [report/before.txt](report/before.txt) і [report/after.txt](report/after.txt).

| Параметр | До | Після |
|---|---|---|
| Static hostname | `kali` | `ws-kuzmenko` |
| Time zone | `America/New_York (EST, -0500)` | `Europe/Kyiv (EET, +0200)` |
| Local time | `06:56:05 EST` | `14:32:36 EET` |
| System clock synchronized | `no` | `yes` |
| NTP service | `inactive` | `active` |
| ufw | не встановлено | не встановлено (у playbook не передбачено) |

## 6. ansible-lint

Перший прогін `ansible-lint` знайшов одне зауваження `no-handler`: задача з умовою `when: ... is changed` має бути handler-ом. Оновлення фактів після зміни hostname перероблено на handler `Оновити факти` з `meta: flush_handlers`. Після цього lint проходить без зауважень на найсуворішому профілі `production`:

![ansible-lint](report/screenshots/07_ansible_lint.jpg)

## Висновок

Створено playbook для налаштування локальної робочої станції Linux з `ansible_connection=local`. Один запуск `ansible-playbook local.yml -K` задає ім'я хоста, часовий пояс і локаль, оновлює систему, встановлює та видаляє пакети, вмикає автоматичні оновлення, створює SSH-ключ і конфігурацію, розгортає локальний вебсервер nginx зі сторінкою з шаблону. Повторні запуски дають `changed=0`, тобто playbook ідемпотентний. Права root використовуються лише там, де вони потрібні. Код проходить перевірку `ansible-lint` на профілі `production`.
