# Vector Role

Роль для установки и настройки Vector.

## Переменные

| Параметр | Описание | Значение по умолчанию |
|----------|----------|----------------------|
| `vector_version` | Версия Vector | `0.21.1` |
| `vector_config_dir` | Директория конфига | `/etc/vector` |
| `vector_data_dir` | Директория данных | `/var/lib/vector` |
| `vector_user` | Пользователь | `vector` |
| `vector_group` | Группа | `vector` |
| `clickhouse_host` | Хост ClickHouse | `localhost` |
| `clickhouse_user` | Пользователь ClickHouse | `default` |
| `clickhouse_password` | Пароль ClickHouse | `""` |

## Использование

```yaml
- hosts: vector
  roles:
    - role: vector
      vars:
        clickhouse_host: "192.168.1.10"
        clickhouse_user: "logger"
        clickhouse_password: "logger"
