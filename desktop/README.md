# YouTubeIntel — Desktop companion

Пакетированная версия **YouTubeIntel** для локального запуска на Windows (и разработки на Linux/macOS): один процесс **FastAPI + SQLite**, без Docker, Redis и Celery. Код в `desktop/app/` и `desktop/frontend/` намеренно зеркалирует серверное приложение в корне репозитория, с добавлением слоя `desktop/` (пути, секреты, очередь, первый запуск).

Полная архитектура продуктовых пайплайнов, API и Docker-сборки описана в [корневом README](../README.md), [docs/PIPELINE.md](../docs/PIPELINE.md) и [docs/ADMIN.md](../docs/ADMIN.md).

---

## Содержание

- [Зачем отдельная desktop-ветка](#зачем-отдельная-desktop-ветка)
- [Структура каталога](#структура-каталога)
- [Требования](#требования)
- [Быстрый старт (разработка)](#быстрый-старт-разработка)
- [Конфигурация и секреты](#конфигурация-и-секреты)
- [Архитектура рантайма](#архитектура-рантайма)
- [Данные на диске (Windows)](#данные-на-диске-windows)
- [Первый запуск и Dashboard](#первый-запуск-и-dashboard)
- [Тесты и CI](#тесты-и-ci)
- [Сборка Windows (PyInstaller)](#сборка-windows-pyinstaller)
- [Поддержка паритета с серверным `app/`](#поддержка-паритета-с-серверным-app)
- [Устранение неполадок](#устранение-неполадок)
- [Что коммитить в Git](#что-коммитить-в-git)

---

## Зачем отдельная desktop-ветка

| Аспект | Сервер (корень репо) | Desktop (`desktop/`) |
|--------|----------------------|----------------------|
| БД | PostgreSQL | SQLite в каталоге данных пользователя |
| Фоновые задачи | Celery + Redis | Локальная последовательная очередь в процессе |
| Секреты | `.env` / переменные окружения | Первый запуск UI + локальное хранилище (Windows DPAPI), см. `desktop/bootstrap.py`, `desktop/security.py` |
| Деплой | Docker Compose | PyInstaller-папка или `python desktop_main.py` |

Поведение аналитических пайплайнов (темы, appeal, модерация) должно совпадать с серверной версией; отличия только в инфраструктуре и части HTTP-маршрутов (`/app/setup`, очередь и т.д.).

---

## Структура каталога

```text
desktop/
├── README.md                 ← этот файл
├── desktop_main.py           ← точка входа: uvicorn + браузер
├── YouTubeIntel.spec         ← PyInstaller
├── requirements.txt          ← runtime Python (зеркало серверных зависимостей без Celery/Redis для типичной сборки — см. файл)
├── requirements-dev.txt      ← pytest, ruff, black, …
├── requirements-build.txt    ← PyInstaller и т.п.
├── scripts/
│   └── build_windows_exe.py
├── desktop/                  ← только desktop-runtime (не путать с именем папки репо)
│   ├── launcher.py           ← запуск uvicorn на 127.0.0.1:8765
│   ├── paths.py              ← %LOCALAPPDATA%/YouTubeIntel/ …
│   ├── bootstrap.py          ← загрузка эффективных секретов/настроек
│   ├── security.py           ← шифрование секретов на Windows
│   └── defaults.env          ← шаблон локальных настроек (не секреты)
├── app/                      ← зеркало backend (импорт `app.*` как в корне)
├── frontend/                 ← зеркало React SPA (Vite)
└── tests/                    ← pytest; см. tests/README.md
```

Подробнее по слоям: [app/README.md](app/README.md), [frontend/README.md](frontend/README.md), [tests/README.md](tests/README.md).

---

## Требования

- **Python 3.11+**
- **Node.js 22+** (для сборки UI; версию держите согласованной с корневым CI)
- Windows — для финальной сборки `.exe` и проверки DPAPI; Linux/macOS достаточно для разработки backend+тестов.

Тяжёлые зависимости (sentence-transformers, torch и т.д.) совпадают по смыслу с корневым `requirements.txt`; при нехватке места на диске смотрите комментарии в `requirements.txt` и корневой README.

---

## Быстрый старт (разработка)

Все команды ниже выполняйте из каталога **`desktop/`** (или укажите префиксы путей явно).

```bash
cd desktop

python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
# source .venv/bin/activate

pip install -U pip
pip install -r requirements-dev.txt

npm --prefix frontend ci
npm --prefix frontend run build

python desktop_main.py
```

Локальный сервер поднимается на **`http://127.0.0.1:8765`**; лаунчер открывает браузер на `/ui`.

Для разработки только API без пересборки фронта каждый раз можно после первой сборки пользоваться уже собранным `frontend/dist/`; для активной работы с React удобнее поднять Vite dev-server в `frontend/` и проксировать API (см. `frontend/vite.config.ts`) — по аналогии с корневым `frontend/`.

---

## Конфигурация и секреты

- Приоритет настроек задаётся в `desktop/bootstrap.py`: локальные секреты и `config/desktop.env` переопределяют значения из корневого `.env`, если он присутствует при разработке из монорепо.
- **Не коммить** `secrets.json`, пользовательские `.env`, каталоги `data/`, `dist/`, `build/`.
- Имена и смысл переменных совпадают с Pydantic-`Settings` в `app/core/config.py` (те же ключи, что в [`.env.example`](../.env.example) в корне), за исключением URL БД: в desktop по умолчанию SQLite.

Подробности полей конфигурации — в [app/core/README.md](app/core/README.md).

---

## Архитектура рантайма

1. **`desktop_main.py`** импортирует **`desktop.launcher`**.
2. **`launcher.py`** поднимает **uvicorn** с приложением **`app.main:app`** (тот же FastAPI, что и в зеркальном пакете `app/`).
3. Запросы к тяжёлым операциям могут ставиться в **локальную очередь** (см. тесты `test_routes_desktop_queue.py` и соответствующие маршруты).
4. Статика SPA отдаётся из **`frontend/dist`** тем же способом, что и в серверном образе (базовый путь `/static/app/` в production-сборке Vite).

---

## Данные на диске (Windows)

Каталог приложения (имя задаётся в `desktop/paths.py`):

`%LOCALAPPDATA%\YouTubeIntel\`

Типичное содержимое:

| Путь | Назначение |
|------|------------|
| `config/desktop.env` | Редактируемые несекретные настройки |
| `config/secrets.json` | Локальный payload секретов (не для Git) |
| `data/youtube_intel.db` | SQLite |
| `data/reports/` | Отчёты |
| `data/cache/` | Кэш эмбеддингов и пр. |
| `data/raw/` | Сырые ответы API при необходимости |

Если вы ранее использовали сборку с именем **`YouTubeIntelDesktop`**, данные могли лежать в `%LOCALAPPDATA%\YouTubeIntelDesktop\` — перенесите папки `config/` и `data/` в новый каталог при миграции.

---

## Первый запуск и Dashboard

При первом открытии UI запрашиваются (по мере необходимости):

- ключ **OpenAI**
- ключ **YouTube Data API**
- опционально **playlist id**
- опционально **OAuth** (`YOUTUBE_OAUTH_*`) для банов/разбанов через YouTube

Без OAuth приложение работает; модерационные действия на стороне YouTube будут недоступны. После настройки значения можно менять на странице **Dashboard**.

---

## Тесты и CI

```bash
cd desktop
pip install -r requirements-dev.txt
python -m pytest -q
```

В GitHub Actions джоба **`desktop-tests`** (в [`.github/workflows/ci.yml`](../.github/workflows/ci.yml)) выполняет ту же команду из каталога `desktop/` с кэшем Hugging Face.

Тесты рассчитаны на **паритет** с корневым каталогом `tests/`; при изменении теста в корне переносите осмысленные правки в `desktop/tests/`. Карта файлов и политика — в [tests/README.md](tests/README.md).

---

## Сборка Windows (PyInstaller)

Только на машине с Windows:

```bash
cd desktop
pip install -r requirements.txt -r requirements-build.txt
npm --prefix frontend ci
npm --prefix frontend run build
python scripts/build_windows_exe.py
```

Артефакт: `dist/releases/<timestamp>/YouTubeIntel/` — **отдавайте пользователю всю папку**, не один `.exe` в отрыве от зависимостей PyInstaller.

Спецификация: **`YouTubeIntel.spec`** (путь к `defaults.env` внутри spec должен указывать на `desktop/desktop/defaults.env`).

---

## Поддержка паритета с серверным `app/`

- Логика пайплайнов и схем должна совпадать с `../app/`; дрейф ломает смысл desktop и дублирующие тесты.
- В репозитории есть контрактный тест **`test_settings_contract.py`**: поля `Settings` в `desktop/app/core/config.py` должны совпадать с `../app/core/config.py`, если основной пакет присутствует в рабочей копии.
- После крупных merge из `main` имеет смысл прогнать `pytest` и в корне, и в `desktop/`.

---

## Устранение неполадок

| Симптом | Что проверить |
|---------|----------------|
| Пустой UI / 404 на `/ui` | Собран ли `frontend/dist` (`npm run build` в `desktop/frontend`) |
| Ошибки импорта `app` | Текущий каталог — `desktop/`, или `PYTHONPATH` указывает на родителя (для монорепо) |
| Долгий первый запуск | Загрузка моделей Hugging Face; задайте `HF_HOME` при необходимости (как в CI) |
| Секреты не подхватываются | `bootstrap.py`, наличие `config/secrets.json`, права на `%LOCALAPPDATA%` |

---

## Что коммитить в Git

**Коммитить:** исходники, тесты, `YouTubeIntel.spec`, скрипты, README.

**Не коммитить:** `dist/`, `build/`, локальные БД, кэши, `secrets`, пользовательские `.env`.

Имя каталога **`desktop/`** в монорепо осознанное; при переносе в крупный монорепозиторий возможен следующий шаг вида `apps/youtubeintel-desktop/`.
