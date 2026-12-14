# VoiceTranslator TelegramBot

> Telegram-бот для транскрипции голосовых сообщений в текст. Использует Faster Whisper (CTranslate2) локально на GPU/CPU.

## Описание

Бот принимает голосовые сообщения в Telegram, распознаёт речь через выбранный STT-провайдер (Vosk / Google / Faster Whisper / DeepSeek ASR) и при необходимости исправляет пунктуацию через OpenAI-совместимый API. Управление LLM-постпроцессингом (коррекцией пунктуации) доступно для ЛЮБОГО провайдера через флаг `--llm` или переменную `LLM_POSTPROCESS`.

**Особенности:**
- CUDA / CPU авто-детект, float16 на GPU
- Управление LLM-постпроцессингом для любого STT-провайдера
- Умное разбитие длинных сообщений (>4096 символов) по границе предложений
- Модели хранятся локально в `models/` — без постоянных скачиваний
- Запуск через TUI, CMD или прямой вызов скрипта

## Установка

### Требования

- Python 3.10+
- pip
- FFmpeg (для обработки аудио — `pydub`)

### Автоматическая установка

Запустите скрипт установки — он создаст виртуальное окружение, установит зависимости и скопирует `.env.example` в `.env` (если `.env` ещё нет).

**Windows:**
```
setup.bat
```

**Linux / macOS:**
```bash
chmod +x setup.sh
bash setup.sh
```

### Ручная установка (альтернатива)

```bash
git clone https://github.com/your-username/VoiceTranslator_TelegramBot
cd VoiceTranslator_TelegramBot
python -m venv venv
# Windows
.\venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
pip install -r requirements.txt
```

## Настройка (.env)

Скопируйте `.env.example` в `.env` (или используйте `setup.bat` / `setup.sh`) и укажите свои параметры.

| Переменная | По умолчанию | Описание |
|---|---|---|
| `BOT_TOKEN` | — | Токен Telegram-бота (получить у @BotFather) |
| `OPENAI_API_KEY` | — | API-ключ для OpenAI-совместимого API (нужен для коррекции пунктуации, если включена) |
| `OPENAI_BASE_URL` | `http://192.168.0.250:1234/v1` | Базовый URL API |
| `OPENAI_MODEL` | `mistral-medium-latest` | Модель для коррекции пунктуации |
| `LLM_REASONING_EFFORT` | `off` | Режим «мышления» модели: `off`, `low`, `high`, `max`. `off` отключает рассуждения (быстрее) |
| `LLM_API_TYPE` | авто | Тип API: `deepseek` (top-level `thinking`) или `openai` (`reasoning_effort`). Пусто — автоопределение по `OPENAI_BASE_URL` |
| `PROXY_STRING` | — | SOCKS5/HTTP прокси для Telegram API |
| `STT_PROVIDER` | `faster_whisper` | Провайдер: `google`, `vosk`, `faster_whisper`, `deepseek` |
| `VOSK_MODEL_PATH` | `models/vosk-model-small-ru-0.22` | Путь к модели Vosk |
| `WHISPER_MODEL_SIZE` | `small` | Размер модели: `tiny`, `base`, `small`, `large-v3-turbo` |
| `DEEPSEEK_API_KEY` | — | API-ключ DeepSeek для ASR (только при `STT_PROVIDER=deepseek`). Если пусто, а `LLM_API_TYPE=deepseek` — берётся `OPENAI_API_KEY` |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | Базовый URL DeepSeek API |
| `DEEPSEEK_ASR_TIMEOUT` | `180` | Таймаут запроса к DeepSeek ASR, секунды |
| `LLM_POSTPROCESS` | `off` | Включить LLM-постпроцессинг (коррекцию пунктуации): `on`, `off` |
| `ALLOWED_CHAT_IDS` | — | Кто может пользоваться ботом (ChatID через запятую, напр. `123456789,987654321`). Пусто — бот закрыт для всех. Узнать свой ID: @userinfobot |
| `HEALTH_ENABLED` | `on` | Включить HTTP-сервер: `/health` + `/stats` (дашборд статистики) (`on`/`off`) |
| `HEALTH_HOST` | `0.0.0.0` | Адрес прослушивания health-эндпоинта |
| `HEALTH_PORT` | `8080` | Порт health-эндпоинта |

## Запуск

### Через start.bat (Windows)

```
start.bat
```

Откроется меню выбора режима запуска:

1. **TUI-интерфейс** — рекомендуемый способ. Интерактивный терминальный UI на базе Textual.
2. **CMD** — выбор модели и LLM-постпроцессинга прямо в консоли.

### TUI

```bash
python tui_app.py
```

TUI построен на фреймворке [Textual](https://textual.textualize.io/) и предоставляет:
- Окно выбора STT-провайдера и модели при запуске (F1 — смена в любое время)
- Панель логов с цветовой раскраской (ошибки, транскрипции, статус)
- Статистика: провайдер, модель, устройство (GPU/CPU), количество сообщений и ошибок, uptime
- Горячие клавиши: `F1` — выбор модели, `F3` — перезапуск бота, `F5` — очистка лога, `Ctrl+C` — выход

### CLI (run.py)

Файл `run.py` — CLI-точка входа для запуска бота без интерактивного TUI.

| Аргумент | Допустимые значения | По умолчанию | Описание |
|---|---|---|---|
| `--provider` | `vosk`, `google`, `faster_whisper`, `deepseek` | из `.env` | STT-провайдер |
| `--size` | `tiny`, `base`, `small`, `large-v3-turbo` | из `.env` | Размер Whisper-модели |
| `--llm` | `on`, `off` | из `.env` | Включить LLM-постпроцессинг |

**Примеры:**

```bash
# Whisper локально с размером small
python run.py --provider faster_whisper --size small

# Google + LLM-постпроцессинг
python run.py --provider google --llm on

# Vosk без коррекции
python run.py --provider vosk --llm off

# DeepSeek ASR (нужен DEEPSEEK_API_KEY)
python run.py --provider deepseek

# По умолчанию из .env
python run.py
```

**Важно:** `--llm` включает коррекцию пунктуации через LLM-модель для **любого** STT-провайдера (раньше была доступна только для `google`).

## Конфигурация (.env)

### Speech-to-Text провайдеры

| Провайдер | Тип | Русский | Требует API-ключ | Интернет | Качество |
|-----------|-----|---------|-----------------|----------|----------|
| `google` | Google Speech Recognition | ✓ | нет | требуется | среднее |
| `vosk` | Vosk (локально) | ✓ | нет | не требуется | низкое |
| `faster_whisper` | CTranslate2 Whisper | ✓ | нет | не требуется | **отличное** |
| `deepseek` | DeepSeek ASR (облако) | ✓ | да (`DEEPSEEK_API_KEY`) | требуется | высокое (с пунктуацией) |

### DeepSeek ASR

Облачное распознавание DeepSeek: `POST /v1/tools/asr` (см. [документацию](https://api-docs.deepseek.com/api/asr/)).

- Язык определяется автоматически, **русский поддерживается** (как и ещё ~20 языков).
- Лимиты одного запроса: **120 секунд и 8 MiB**. Бот сам режет аудио длиннее 110 с на части и склеивает текст.
- Ошибки `408`/`429`/`503`/`504` повторяются с задержкой (до 3 попыток).
- Если настроен `PROXY_STRING`, запрос сначала идёт через прокси, а при сетевой ошибке — напрямую.
- Цена: ~$0.058–0.116 за час аудио (актуальные тарифы — на сайте DeepSeek).

> **Про озвучку (TTS):** у DeepSeek есть `/v1/tools/tts`, но он поддерживает только
> zh, yue, en, ja, ko, ms, ar, id, th, vi — **русского языка там нет**, поэтому
> для русской озвучки этот API не подходит.

### Whisper модели

| Размер | Вес | GPU | CPU |
|--------|-----|-----|-----|
| `tiny` | ~75 MB | ✓ | ✓ |
| `base` | ~150 MB | ✓ | ✓ |
| `small` | ~500 MB | ✓ | ✓ |
| `large-v3-turbo` | ~1.2 GB | ✓ | ± |

### GPU ускорение

При наличии CUDA-совместимой видеокарты детект происходит автоматически через `nvcuda.dll`. Модель загружается с `device="cuda"` и `compute_type="float16"` для максимальной производительности. На CPU используется `compute_type="auto"`.

## Использование

1. Напишите боту `/start`
2. Отправьте голосовое сообщение
3. Бот вернёт распознанный текст

> **Защита:** если `ALLOWED_CHAT_IDS` не задан (пустая строка), бот отвечает
> «Доступ запрещён.» на любую команду и сообщение. Для личного чата ID
> пользователя совпадает с ChatID. Для групповых чатов в список нужно добавить
> ID группы (можно узнать через @userinfobot) и/или ID конкретных пользователей.

В групповых чатах бот обрабатывает голосовые сообщения:
- в личных сообщениях с ботом
- при ответе на сообщение бота
- при упоминании бота в подписи к голосовому (`@BotUsername`)

## Мониторинг (health-эндпоинт)

Бот поднимает простой HTTP-сервер для проверки работоспособности (UptimeKuma, Docker healthcheck и т.п.):

```
GET http://<host>:8080/health
```

- `200 OK` — polling-цикл запущен, ошибок нет.
- `503 Service Unavailable` — бот ещё не стартовал, остановлен или в последнем цикле была ошибка.

Тело ответа (JSON):

```json
{
  "polling": true,
  "last_error": null,
  "uptime": 123,
  "provider": "faster_whisper",
  "model": "small",
  "device": "GPU"
}
```

### Статистика (`/stats`)

HTTP-сервер запускается **только при `HEALTH_ENABLED=on`**, вместе с ним доступна и статистика:

| Эндпоинт | Описание |
|---|---|
| `GET /stats` | HTML-дашборд (тёмная/светлая тема, графики, автообновление по кнопке) |
| `GET /stats/api` | JSON со статистикой (можно `?from=YYYY-MM-DD&to=YYYY-MM-DD`) |

Что отслеживается:

- количество голосовых сообщений и ошибок;
- среднее время обработки (общее, STT и LLM отдельно);
- количество токенов LLM (вход/выход) и число вызовов LLM;
- суммарная и средняя длительность аудио, количество символов;
- текущие настройки: STT-провайдер/модель, устройство, LLM-модель, LLM-постпроцессинг, reasoning;
- графики: голосовых в день, активность по часам, распределение времени обработки и длительности аудио, топ пользователей, последние голосовые.

События пишутся построчно в `stats/events.jsonl` (в `.gitignore`) и агрегируются при чтении — без внешних зависимостей. Статистика накапливается между запусками; метрики «текущей сессии» считаются с момента старта процесса.

## Режим мышления LLM

По умолчанию рассуждения модели **отключены** (`LLM_REASONING_EFFORT=off`), чтобы коррекция пунктуации не «думала» долго. Логика аналогична проекту AILibreTranslater:

- `LLM_API_TYPE=deepseek` — отправляется top-level `"thinking": {"type": "disabled"}` (при `off`) либо `{"type": "enabled", "reasoning_effort": ...}`.
- `LLM_API_TYPE=openai` — при заданном уровне отправляется `"reasoning_effort"`, при `off` параметр не добавляется.
- Если `LLM_API_TYPE` пуст, тип определяется автоматически: `deepseek`, если в `OPENAI_BASE_URL` есть `deepseek`, иначе `openai`.

## Зависимости

```
pyTelegramBotAPI
SpeechRecognition
pydub
python-dotenv
requests[socks]
vosk
faster-whisper
textual>=0.41.0
```

## Лицензия

MIT
