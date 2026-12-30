# Hermes-lite — «Помощник студента»

C++20, CMake, libcurl, nlohmann/json, GoogleTest. Платформы: консоль, mock, VK.

## 1. Установка (Ubuntu 24.04 / Debian 13)
```bash
sudo apt update
sudo apt install -y g++ cmake make libcurl4-openssl-dev nlohmann-json3-dev libgtest-dev tzdata python3
```

## 2. Сборка и тесты (одна команда)
```bash
cmake --workflow --preset default   # обычная
cmake --workflow --preset asan      # AddressSanitizer + UBSan
cmake --workflow --preset tsan      # ThreadSanitizer
python3 tools/e2e.py build/hermes   # сквозной + нагрузка 200x20 (порты 9000 и 9100 свободны)
```

## 3. Модель (локально, бесплатно)
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5:7b        # нужно около 8 ГБ ОЗУ; на слабом ПК qwen2.5:3b
# у Ollama маленький контекст по умолчанию, длинный промпт может обрезаться — увеличиваем:
printf 'FROM qwen2.5:7b\nPARAMETER num_ctx 8192\n' > Modelfile
ollama create hermes-qwen -f Modelfile
```

## 4. Запуск в консоли
```bash
cp config.example.json config.json
./build/hermes config.json
```
Примеры сообщений:
- `импортируй расписание из example.ics`
- `какие пары в понедельник?`
- `добавь дедлайн: курсовая по ООП 15 января в 18:00`
- `удали дедлайн 1` → бот спросит подтверждение, ответить `да` или `нет`
- `напоминай за 15 минут до пары, сводка в 8 утра`
- `/help`, `/tasks`, `/reset`, `/stop`, `/model qwen2.5:7b`, `/trace`

Выход: Ctrl+C. Запускать из корня проекта (пути `data/...` относительные).

### Долги и вычисления
Сначала отправьте `/trace`, чтобы видеть ход агента в чате.
- `Я заплатила за Петю 700 рублей за такси, 500 рублей за пасту и 200 рублей за компот. Запиши общий долг Пети.` → 1400
- `Мы заказали три пиццы по 800 рублей и четыре напитка по 200 рублей. Счёт разделили поровну на четверых. Я оплатила весь заказ и ещё заплатила за Петю 500 рублей за такси. Запиши общий долг Пети.` → 1300
- `кто сколько мне должен?`

Долги накапливаются: после обоих примеров у Пети будет 2700.
Системный промпт — `prompts/system_prompt.md` (после правки перезапустить бота).
Как работает агент — `docs/AGENT.md`, лог — `logs/agent.log`.

## 5. Запуск в VK
1. Создать сообщество. Управление → Сообщения → включить.
2. Там же, «Настройки для бота» → включить возможности ботов (для кнопок «да/нет»).
3. Управление → Настройки → Работа с API → создать ключ: права на управление сообществом, сообщения, документы.
4. Работа с API → Long Poll API: включить, версия 5.199, тип события «Входящее сообщение».
5. Названия пунктов в интерфейсе VK могут немного отличаться.

```bash
cp config.vk.example.json config.json
nano config.json                 # group_id — числовой ID сообщества
read -rs VK_TOKEN && export VK_TOKEN   # вставить ключ, Enter (не попадёт в историю shell)
./build/hermes config.json
```
Напишите сообществу в личные сообщения. В терминале появится
`[whitelist] неизвестный пользователь vk:XXXX` — впишите этот id в `users` и перезапустите.

Расписание: прикрепите файл `.ics` к сообщению сообществу (или положите в `data/ics/`).

## Настройки
- Часовой пояс: поле `timezone` у пользователя (например `Europe/Moscow`), по умолчанию `Asia/Novosibirsk`.
- `semester_start` — понедельник/любой день первой (нечётной) учебной недели.
- Чётность пар: пометки `[чет]` / `[нечет]` в названии события или `INTERVAL=2` в RRULE.
- Ключ облачной модели: переменная окружения, имя указано в `api_key_env`.
- Несколько платформ сразу: несколько объектов в `platforms`.

## Диаграмма классов ядра
```mermaid
classDiagram
  IChatModel <|.. OpenAiModel
  IChatModel <|.. TimeoutModel
  IChatModel <|.. RetryingModel
  IChatModel <|.. FallbackModel
  IMessenger <|.. BaseMessenger
  BaseMessenger <|-- ConsoleMessenger
  BaseMessenger <|-- MockMessenger
  BaseMessenger <|-- VkMessenger
  IMiddleware <|.. WhitelistMiddleware
  IMiddleware <|.. RateLimitMiddleware
  IMiddleware <|.. LoggingMiddleware
  IMiddleware <|.. UsageMeter
  IScheduler <|.. Scheduler
  IThemeModule <|.. StudentModule
  ICommand <|.. Reset
  ICommand <|.. Model
  ICommand <|.. Tasks
  App --> Agent
  App --> CommandRegistry
  App --> BaseMessenger
  App --> IMiddleware
  Agent --> IChatModel
  Agent --> ToolRegistry
  Agent --> IClock
  Scheduler --> IClock
  StudentModule --> ToolRegistry
```

## Где какой паттерн
| Паттерн | Где |
|---|---|
| Adapter | OpenAiModel, VkMessenger, MockMessenger |
| Decorator | TimeoutModel, RetryingModel, FallbackModel |
| Chain of Responsibility | IMiddleware, `App::on_message` |
| Command | ICommand, CommandRegistry |
| Strategy | IChatModel, IClock, IThemeModule |
| Observer (через callback) | on_chunk, on_message, on_answer |

## Многопоточность
Поток на каждую платформу, поток на каждый активный чат (внутри чата строго по порядку),
отдельный поток на вызов инструмента. Отмена — `std::stop_token`.

## Известные ограничения
- Протокол mock-мессенджера преподавателя в задании описан не полностью. Принято: `/updates` →
  `{"updates":[{"update_id","chat","user_id","text"}]}`, `/send` → `{"message_id"}`. Сверить и поправить `MockMessenger`.
- Ожидание подтверждения занимает поток своего чата (приём сообщений и другие чаты не блокируются).
  В задании сказано «не блокирует поток» — при строгой трактовке нужны корутины.
- Если часть ответа уже показана, повтор и fallback не делаются, чтобы текст не задвоился.
- Зависший инструмент нельзя принудительно завершить: агент перестаёт его ждать.
- Конфигурацию clang-tidy курса нужно положить вместо `.clang-tidy`.
