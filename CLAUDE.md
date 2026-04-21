# CLAUDE.md

Краткая справка по проекту для будущих сессий (Claude Code и человека).

## Что это

Публичный GitHub-репозиторий `content-skill-graph` — **шаблон** (не готовый продукт) для сборки персональной системы производства контента на 10 соцсетей через AI-агента.

- **Репо:** https://github.com/wladislovesergeenko-ops/content-skill-graph
- **Тип:** публичный, MIT-лицензия
- **Основан на:** лонгрид `/Users/wladislove/Desktop/Volts/Vladislav/Projects/AI с перчинкой/Черновики/2026-04-21-skill-graph-dlja-10-socsetej.md`
- **Оригинал методологии:** англоязычный гайд "How To Build Own Content Engine?" (skill graph из 17 markdown-файлов + AI-агент)
- **Ру-адаптация:** Telegram, VK, VC.ru, Дзен, Email, YouTube, Instagram, Shorts, Threads, TikTok вместо X/LinkedIn/FB/Newsletter

## Структура

```
content_creator/
├── README.md              # Публичный гайд: что это, как пользоваться
├── CLAUDE.md              # Этот файл
├── LICENSE                # MIT
├── .gitignore
├── docs/
│   └── QUICKSTART.md      # Пошаговая инструкция пользователю (30 мин от клона до первых постов)
├── examples/
│   └── README.md          # Заглушка для будущих pull-request-примеров адаптаций
└── skill-graph/           # ШАБЛОН. Пользователь копирует в my-skill-graph/ и адаптирует
    ├── index.md           # Командный центр. AI читает это первым
    ├── voice/
    │   ├── brand-voice.md       # ДНК голоса (тональные маркеры, словарь, фразы)
    │   └── platform-tone.md     # Адаптация голоса под 10 платформ
    ├── engine/
    │   ├── hooks.md             # 9 формул хуков с правилами
    │   ├── repurpose.md         # Цепочка 1 идея → 10 постов
    │   ├── scheduling.md        # Недельный календарь + время публикаций (МСК)
    │   └── content-types.md     # Определения форматов (кейс, карусель, тред, …)
    ├── platforms/         # 10 playbook-ов по одной структуре:
    │   │                  # Platform DNA / Content Rules / Formats / Posting Strategy / Audience / Repurposing Notes
    │   ├── telegram.md    # Образец, писал сам из лонгрида
    │   ├── vk.md  vc-ru.md  dzen.md  email.md  youtube.md
    │   ├── instagram.md  shorts.md  threads.md  tiktok.md
    │   └── …
    └── audience/
        ├── builders.md    # Первичная (практики, операторы)
        └── casual.md      # Вторичная (широкая, менее техническая)
```

## Ключевые решения при сборке

- **Обезличено** через плейсхолдеры: `[ТВОЁ ИМЯ]`, `[ТВОЯ НИША]`, `[ТВОЯ ОСНОВНАЯ АУДИТОРИЯ]`, `[ТВОЙ КЕЙС]`. Каждый клонит и адаптирует под себя
- **[[wikilinks]]** между узлами (совместимо с Obsidian + Claude Projects)
- **Рус-первый**. README и все шаблоны на русском, плейсхолдеры на кириллице
- **Файловая структура 17 шаблонов** — ровно как в лонгриде (4 папки: platforms, voice, engine, audience)
- **README + QUICKSTART** разделены: README для first-impression на GitHub, QUICKSTART для того кто реально будет поднимать систему

## Что НЕ делали (идеи на будущее)

- Примеров адаптаций в `examples/` нет — только заглушка. Первый пример можно сделать под "AI с перчинкой"
- Нет `CONTRIBUTING.md` — добавить когда будут первые contributors
- Нет английской версии README — если репо пойдёт за рубеж, добавить `README.en.md`
- Не добавлены скриншоты / GIF-демо работы системы в README — визуал сильно поднимет конверсию "звезда → клон"
- Не сделан скрипт инициализации типа `./init.sh [name]` — копирует skill-graph/ в my-skill-graph-name/

## Если Влад просит доработку

- **Добавить платформу** (LinkedIn / X / Substack / FB): копируй `platforms/telegram.md`, адаптируй под новую. Обнови `index.md` (карта узлов) + `repurpose.md` (цепочка) + `scheduling.md` (таблицы)
- **Перевести на английский**: делай `README.en.md`, не трогай основной. Шаблоны `skill-graph/` можно оставить русскими или сделать `skill-graph-en/`
- **Пример адаптации** под нишу Влада: создай `examples/ai-s-perchinkoy/` с заполненными index.md и brand-voice.md — будет и витриной, и рабочей копией для Влада
- **CI/линтер** на broken wikilinks: простой bash-скрипт который грепает `[[...]]` и проверяет что файлы существуют

## Контекст Влада

- У него уже есть Telegram-канал "Я с перчинкой" (1.5 месяца, ~лонгрид опубликует туда)
- Параллельно делает tgbloger.com — инфраструктура для авторов TG-каналов
- Этот репо — утилита, которой он сам пользуется И которой делится с аудиторией как кейсом
- Публикация в канале разбита по 4096 символов (см. frontmatter лонгрида)
