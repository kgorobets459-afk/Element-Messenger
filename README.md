# Element-Messenger

# Полная инструкция по созданию личного мессенджера на базе Matrix (Synapse + Element)

## Введение
Эта инструкция поможет вам развернуть собственный, полностью контролируемый мессенджер для себя и друзей. Мы будем использовать:
- **Matrix** — открытый протокол для децентрализованной коммуникации.
- **Synapse** — эталонная реализация сервера Matrix.
- **Element** — готовый клиент (приложение для телефона и компьютера).
- **Caddy** — веб-сервер с автоматическим HTTPS.
- **coturn** — TURN-сервер для аудио/видеозвонков.

Всё будет работать на вашем собственном сервере (Ubuntu 24.04 LTS), данные не уйдут к сторонним компаниям.

---

## 1. Предварительные требования
### 1.1. Сервер
- VPS или выделенный сервер с **Ubuntu 24.04 LTS**.
- Минимальные требования: 1 CPU, 2 GB RAM, 20 GB SSD (для пары пользователей достаточно).
- Доступ по SSH (например, через программу MobaXterm).
- **Чистая система** — без предустановленных веб-серверов, конфликтующих сервисов.

### 1.2. Доменное имя
- Вам понадобится домен (например, `example.com`) и поддомен для мессенджера, например `chat.example.com`.
- В панели управления DNS вашего домена создайте **A-запись**, указывающую на IP вашего сервера:
  - **Имя**: `chat` (если основной домен `example.com`) или полный поддомен `chat.example.com`.
  - **Тип**: A
  - **Значение**: IP-адрес сервера.

Проверить, что DNS настроен правильно, можно командой:
```bash
ping chat.example.com
```
Вы должны увидеть ответы с IP вашего сервера.

### 1.3. Инструменты на локальном компьютере
- SSH-клиент (например, **MobaXterm** для Windows, или просто терминал в Linux/Mac).

---

## 2. Подготовка сервера (выполняется через SSH)
### 2.1. Подключение к серверу
Запустите MobaXterm (или другой SSH-клиент). Нажмите **Session → SSH**. Введите:
- **Remote host**: IP вашего сервера.
- **Username**: `root` (или имя пользователя с правами sudo).
- **Port**: 22.
Нажмите OK, введите пароль. Вы окажетесь в командной строке сервера.

### 2.2. Обновление системы и установка базовых пакетов
```bash
apt update && apt upgrade -y
apt install -y curl wget git nano
```

---

## 3. Установка Docker и Docker Compose
Мы будем запускать Synapse в Docker-контейнере — это удобно для обновлений и изоляции.

### 3.1. Установка Docker
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

### 3.2. Добавление пользователя в группу docker
```bash
usermod -aG docker $USER
```
**Выйдите из сессии и зайдите снова**, чтобы изменения вступили в силу (закройте MobaXterm и подключитесь заново).

### 3.3. Проверка Docker
```bash
docker --version
docker compose version
```
Обе команды должны показать версии.

---

## 4. Установка и настройка Synapse (Matrix-сервер)
### 4.1. Создание папки для данных
```bash
mkdir -p /opt/matrix/data
cd /opt/matrix
```
Здесь будут храниться конфиги, база данных и медиафайлы.

### 4.2. Генерация базового конфигурационного файла
```bash
docker run -it --rm -v /opt/matrix/data:/data -e SYNAPSE_SERVER_NAME=chat.example.com -e SYNAPSE_REPORT_STATS=no matrixdotorg/synapse:latest generate
```
Замените `chat.example.com` на ваш поддомен. Эта команда создаст в `/opt/matrix/data` файлы `homeserver.yaml` и ключи.

### 4.3. Редактирование конфигурации Synapse
Откройте файл:
```bash
nano /opt/matrix/data/homeserver.yaml
```
Внесите следующие изменения (важно соблюдать отступы — 2 пробела для каждого уровня):

#### а) Разрешить регистрацию (чтобы друзья могли сами создавать учётки)
Найдите строку `enable_registration:` и установите её в `true`. Если она закомментирована, раскомментируйте.
```yaml
enable_registration: true
enable_registration_without_verification: true
```
**Внимание:** для публичного сервера это небезопасно (спам). Для узкого круга друзей — ок. Позже можно отключить.

#### б) Убрать предупреждение о key server
Добавьте в любое место (например, после `enable_registration_without_verification`):
```yaml
suppress_key_server_warning: true
```

Сохраните файл (`Ctrl+X`, `Y`, `Enter`).

### 4.4. Запуск Synapse через Docker Compose
Создайте файл `docker-compose.yml`:
```bash
nano /opt/matrix/docker-compose.yml
```
Вставьте:
```yaml
services:
  synapse:
    image: matrixdotorg/synapse:latest
    container_name: synapse
    restart: unless-stopped
    volumes:
      - /opt/matrix/data:/data
    ports:
      - "8008:8008"
```
Сохраните.

Запустите контейнер:
```bash
docker compose up -d
```
Проверьте, что он запущен:
```bash
docker compose ps
```
Статус должен быть `Up`.

Проверьте, отвечает ли Synapse локально:
```bash
curl http://localhost:8008/_matrix/client/versions
```
Вы должны увидеть JSON с версиями.

---

## 5. Настройка HTTPS через Caddy
Caddy — это веб-сервер, который автоматически получит и будет обновлять SSL-сертификаты от Let's Encrypt для вашего домена, а также проксировать запросы к Synapse.

### 5.1. Установка Caddy
```bash
apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
apt update
apt install caddy
```

### 5.2. Настройка Caddyfile
Отредактируйте конфигурацию Caddy:
```bash
nano /etc/caddy/Caddyfile
```
Удалите всё и вставьте:
```
chat.example.com {
    reverse_proxy localhost:8008
}
```
Замените `chat.example.com` на ваш поддомен.

Сохраните файл и перезапустите Caddy:
```bash
systemctl restart caddy
```
Убедитесь, что Caddy работает:
```bash
systemctl status caddy
```
Должен быть статус `active (running)`.

### 5.3. Проверка HTTPS
Откройте в браузере `https://chat.example.com`. Вы должны увидеть страницу с надписью "It works! Synapse is running" или просто пустую страницу с замочком (безопасное соединение).

Теперь ваш сервер доступен по HTTPS.

---

## 6. Настройка TURN-сервера (coturn) для звонков
Без TURN аудио/видеозвонки не будут работать, если пользователи находятся за NAT или файрволами.

### 6.1. Установка coturn
```bash
apt install coturn -y
```

### 6.2. Генерация секретного ключа
Сгенерируйте случайную строку для аутентификации TURN:
```bash
openssl rand -hex 32
```
Скопируйте вывод (длинную строку), он понадобится в конфигах.

### 6.3. Конфигурация coturn
Откройте файл настройки:
```bash
nano /etc/turnserver.conf
```
Удалите всё и вставьте следующее (замените `chat.example.com` на свой домен и `ВАШ_СЕКРЕТ` на сгенерированный ключ):
```ini
realm=chat.example.com
listening-port=3478
tls-listening-port=5349
listening-ip=0.0.0.0
relay-ip=0.0.0.0
use-auth-secret
static-auth-secret=ВАШ_СЕКРЕТ
min-port=49152
max-port=65535
verbose
pidfile="/var/run/turnserver.pid"
```

### 6.4. Пути к SSL-сертификатам (используем сертификаты Caddy)
Caddy хранит сертификаты в `/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/ваш_домен/`. Найдите точную папку:
```bash
find /var/lib/caddy/ -name "*.crt" 2>/dev/null
```
Пример вывода: `/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/chat.example.com/chat.example.com.crt`

Добавьте в конец файла `/etc/turnserver.conf` строки с путями к сертификату и ключу (замените пути на свои):
```ini
cert=/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/chat.example.com/chat.example.com.crt
pkey=/var/lib/caddy/.local/share/caddy/certificates/acme-v02.api.letsencrypt.org-directory/chat.example.com/chat.example.com.key
```

Сохраните файл.

### 6.5. Включение и запуск coturn
Отредактируйте файл `/etc/default/coturn`, раскомментировав строку:
```bash
nano /etc/default/coturn
```
Найдите `#TURNSERVER_ENABLED=1` и уберите `#`, чтобы стало:
```
TURNSERVER_ENABLED=1
```
Сохраните.

Теперь запустите coturn:
```bash
systemctl restart coturn
systemctl enable coturn
```
Проверьте статус:
```bash
systemctl status coturn
```
Должно быть `active (running)`.

### 6.6. Открытие портов в файерволе
Если используется UFW (обычно включён на Ubuntu), выполните:
```bash
ufw allow 3478/tcp
ufw allow 3478/udp
ufw allow 5349/tcp
ufw allow 5349/udp
ufw allow 49152:65535/udp
```
Проверьте:
```bash
ufw status
```

---

## 7. Интеграция TURN-сервера с Synapse
Теперь нужно сообщить Synapse, что есть TURN-сервер и какой у него секрет.

Откройте конфиг Synapse:
```bash
nano /opt/matrix/data/homeserver.yaml
```
Добавьте в конец файла следующие строки (замените `chat.example.com` и `ВАШ_СЕКРЕТ`):
```yaml
# TURN configuration
turn_uris:
  - "turn:chat.example.com:3478?transport=udp"
  - "turn:chat.example.com:3478?transport=tcp"
  - "turns:chat.example.com:5349?transport=udp"
  - "turns:chat.example.com:5349?transport=tcp"

turn_shared_secret: "ВАШ_СЕКРЕТ"
turn_user_lifetime: 86400000
turn_allow_guests: true
```

Сохраните файл и перезапустите Synapse:
```bash
cd /opt/matrix
docker compose restart
```

---

## 8. Включение экспериментальных функций для звонков (MSC4143)
Современные клиенты Element используют новый API для получения информации о TURN. Чтобы он заработал, нужно включить экспериментальные функции.

Всё в том же файле `homeserver.yaml` добавьте (если ещё не добавили) секцию:
```yaml
experimental_features:
  msc4140: true
  msc4143: true
```
Сохраните и снова перезапустите Synapse:
```bash
docker compose restart
```

---

## 9. Проверка работоспособности
### 9.1. Проверка TURN через старый API (не требует токена)
```bash
curl https://chat.example.com/_matrix/client/v3/voip/turnServer
```
Ожидаемый ответ: `{"errcode":"M_MISSING_TOKEN","error":"Missing access token"}` — это нормально, сервер ответил, TURN настроен.

### 9.2. Проверка нового экспериментального API
```bash
curl https://chat.example.com/_matrix/client/unstable/org.matrix.msc4143/rtc/transports
```
Если всё хорошо, вы увидите JSON с вашими TURN-серверами, например:
```json
[{"uris":["turn:chat.example.com:3478?transport=udp","turn:chat.example.com:3478?transport=tcp","turns:chat.example.com:5349?transport=udp","turns:chat.example.com:5349?transport=tcp"]}]
```

### 9.3. Проверка работы Synapse (общая)
```bash
curl https://chat.example.com/_matrix/client/versions
```
Должен вернуться JSON со списком поддерживаемых версий.

---

## 10. Создание первого пользователя
Создайте администратора (или обычного пользователя) через командную строку внутри контейнера:
```bash
docker exec -it synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008
```
Следуйте инструкциям: введите имя пользователя, пароль, подтвердите создание администратора (если нужно).

Теперь у вас есть учётная запись.

---

## 11. Подключение через клиент Element
### 11.1. На телефоне
- Установите приложение **Element** из официального магазина (Google Play или App Store).
- Откройте, нажмите **"Изменить сервер"** (внизу экрана входа).
- Введите `https://chat.example.com`.
- Вернитесь и введите логин/пароль, созданные на шаге 10.

### 11.2. В браузере
- Перейдите на `https://app.element.io` (или установите десктопную версию).
- При входе нажмите **"Изменить сервер"** и укажите свой сервер.

---

## 12. Обновление Synapse до последней версии (если новый API не работает)
Если после выполнения всех шагов новый API (`/rtc/transports`) всё ещё не работает (возвращает `M_UNRECOGNIZED`), возможно, ваша версия Synapse устарела. Выполните обновление:

```bash
cd /opt/matrix
docker compose down
docker compose pull
docker compose up -d
```

После этого повторите проверку из п. 9.2.

---

## 13. Типичные проблемы и их решения

### 13.1. Ошибка `.well-known not available` при входе в Element
**Причина:** клиент не может найти конфигурацию сервера. **Решение:** добавьте в Caddyfile правило для `.well-known`:
```
chat.example.com {
    handle /.well-known/matrix/client {
        header Content-Type application/json
        respond `{"m.homeserver": {"base_url": "https://chat.example.com"}}`
    }
    handle {
        reverse_proxy localhost:8008
    }
}
```
Перезапустите Caddy.

### 13.2. Звонки не работают, ошибка `MISSING_MATRIX_RTC_TRANSPORT`
**Причина:** новый API не включён. **Решение:** проверьте, что в `homeserver.yaml` есть секция `experimental_features` с `msc4143: true` и что Synapse перезапущен. Если не помогает — обновите Synapse (п. 12).

### 13.3. Ошибка `Cannot bind socket to device` в логах coturn
**Причина:** неправильная директива `listening-device`. **Решение:** убедитесь, что в `/etc/turnserver.conf` используются `listening-ip=0.0.0.0` и `relay-ip=0.0.0.0` вместо `listening-device`.

### 13.4. Пользователи не могут зарегистрироваться
**Причина:** `enable_registration: false`. **Решение:** включите регистрацию в `homeserver.yaml` и перезапустите Synapse. Для дополнительной безопасности можно добавить капчу, но для небольшой компании достаточно включить `enable_registration_without_verification`.

### 13.5. После перезапуска контейнер не стартует (статус `restarting`)
**Причина:** ошибка в YAML-синтаксисе `homeserver.yaml`. **Решение:** проверьте отступы (должны быть пробелы, не табуляция). Можно запустить проверку:
```bash
docker run --rm -v /opt/matrix/data:/data:ro python:3-slim python -c "import yaml; yaml.safe_load(open('/data/homeserver.yaml'))" 2>&1
```
Она укажет на строку с ошибкой.

---

## 14. Заключение
Вы успешно развернули собственный мессенджер на базе Matrix. Основные функции (текстовые сообщения, комнаты, файлы) работают. Для включения видеозвонков потребовалась дополнительная настройка TURN и включение экспериментальных функций. Если что-то пошло не так — вернитесь к соответствующему шагу или обратитесь к разделу с типичными проблемами.

Теперь вы можете приглашать друзей, создавать закрытые комнаты и общаться без оглядки на внешние сервисы. Удачи
