# config-server

Git-репозиторий централизованных конфигураций сервисов `itone-pipeline`. Читается и синхронизируется сервисом `sys-config-server`.

## Структура репозитория

```text
.
├── application-docker.yaml           # Общие настройки PostgreSQL и Kafka (профиль docker, секреты в Vault)
├── application-jasypt.yaml           # Общие настройки PostgreSQL и Kafka (профиль jasypt, секреты в ENC(...))
├── app-adapter/
│   ├── application-docker.yaml
│   └── application-jasypt.yaml
├── app-changer/
│   ├── application-docker.yaml
│   └── application-jasypt.yaml
├── app-dispatcher/
│   └── application-docker.yaml
├── app-generator/
│   └── application-docker.yaml
└── app-publisher/
    └── application-docker.yaml
```

Корневые файлы `application-<profile>.yaml` содержат общие настройки инфраструктуры (PostgreSQL, Kafka), применяемые ко всем сервисам данного профиля. В каталогах `<service>/` хранятся специфичные параметры каждого сервиса.

## Приоритет слияния в `sys-config-server`

При запросе `GET /api/v1/config/{application}/{profile}` сервис `sys-config-server` (`GitConfigService`) читает существующие файлы в порядке возрастания приоритета — каждый следующий файл перезаписывает совпадающие ключи предыдущего:

1. `application.{yaml,yml,properties}`
2. `application-<profile>.{yaml,yml,properties}`
3. `<application>/application.{yaml,yml,properties}`
4. `<application>/<application>.{yaml,yml,properties}`
5. `<application>/application-<profile>.{yaml,yml,properties}`
6. `<application>/<application>-<profile>.{yaml,yml,properties}`

Внутри каждого логического имени файлы загружаются в порядке расширений `.yaml` -> `.yml` -> `.properties`. Вложенные YAML-структуры разворачиваются в плоские ключи через точку, списки — в индексную нотацию `key[0]`.

На стороне прикладных сервисов действует общий приоритет: переменные окружения / JVM-свойства (`env` / `-D`) > `sys-config-server` > локальные файлы конфигурации сервиса.

## Форматы секретов

Пароли и токены в открытом виде в репозиторий не коммитятся. Поддерживаются три формата ссылок, которые разворачивает `sys-config-server`:

| Формат | Назначение | Режим `CONFIG_SERVER_SECRETS_MODE` | Как получить значение |
|---|---|---|---|
| `vault:<path>#<field>` | Чтение поля из HashiCorp Vault KV v2 (например, `vault:secret/data/itone/app-adapter#oracle_password`) | `all`, `vault` | Записать секрет в Vault по пути `secret/itone/...` (в `itone-pipeline` делает `vault-init`) |
| `vault-transit:<ciphertext>` | Шифртекст Vault Transit (ключ `itone-config`), хранится в Git без записи в KV | `all`, `vault` | `POST /api/v1/config/encrypt/vault` (`text/plain`) |
| `ENC(<base64>)` | Шифртекст Jasypt (`PBEWithHMACSHA512AndAES_256`), для контуров без Vault | `all`, `jasypt` | `POST /api/v1/config/encrypt` (`text/plain`) с общим `JASYPT_ENCRYPTOR_PASSWORD` |

Исключение: свойство `app-changer.dispatcher.password` хранит Base64-шифртекст AES без префикса — его расшифровывает сам `app-changer` через `AESCryptoService` (по файлу `secret.key`), `sys-config-server` его не изменяет.

После обновления секретов в Vault сбросьте кэш конфиг-сервера:

```bash
curl -X POST http://localhost:8086/api/v1/config/refresh
```

## Фиксация релизной ветки (`release/vX.Y.Z`)

При выпуске релиза `itone-pipeline` версии `vX.Y.Z` состояние конфигураций фиксируется отдельной веткой `release/vX.Y.Z`, чтобы дальнейшие изменения в `main` не влияли на выпущенный стенд:

1. Создать релизную ветку от актуального `main` в `config-server`:

```bash
git checkout main
git pull origin main
git checkout -b release/vX.Y.Z
git push -u origin release/vX.Y.Z
```

2. Закрепить ветку в конфигурации запуска `itone-pipeline` (`.env` или `docker-compose-config.yaml`):

```dotenv
CONFIG_SERVER_GIT_BRANCH=release/vX.Y.Z
```

3. Хотфиксы конфигурации для уже выпущенного релиза вносятся напрямую в `release/vX.Y.Z` и подхватываются `sys-config-server` автоматически по таймеру (`CONFIG_SERVER_GIT_SYNC_INTERVAL`, по умолчанию `30s`) либо немедленно через `POST /api/v1/config/refresh`.
