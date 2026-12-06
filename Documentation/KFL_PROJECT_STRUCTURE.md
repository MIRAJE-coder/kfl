# KFL — целевая структура проекта

**Статус:** предлагаемая целевая структура для согласованного каркаса.  
**Важно:** это не утверждение, что именно такое дерево уже существовало локально. DeepSeek обязан сначала сравнить его с фактическим локальным проектом и историей Git. Нельзя удалять или переносить файлы ради буквального совпадения с деревом.

## Правила
1. Сохранять существующие файлы и рабочие пути.
2. Если в проекте уже есть аналогичная папка или подсистема — использовать её, а не создавать дубликат.
3. Создавать подпапки по мере появления реальных файлов; пустые каталоги можно фиксировать через `.gitkeep`.
4. Не помещать игровые ресурсы в `Documentation`, а документы — в `Assets`.
5. Не хранить секреты, API-ключи, личную почту и локальные сборки в Git.
6. Не менять namespace, имена классов и `csproj` без технической причины и предварительного согласования.

## Корень репозитория

```text
KFL/
├── .editorconfig
├── .gitattributes
├── .gitignore
├── KFL.sln
├── KFL.csproj
├── project.godot
├── README.md
├── icon.svg                  # только иконка приложения; не использовать как логотип сайта без согласования
│
├── Assets/
│   ├── Characters/
│   │   ├── Player/
│   │   ├── Enemies/
│   │   ├── Bosses/
│   │   └── NPC/
│   ├── Environments/
│   │   ├── Rooms/
│   │   ├── Corridors/
│   │   ├── Props/
│   │   └── Obstacles/
│   ├── Materials/
│   ├── Textures/
│   ├── Models/
│   ├── Animations/
│   ├── VFX/
│   │   ├── Combat/
│   │   ├── Abilities/
│   │   └── Environment/
│   ├── Audio/
│   │   ├── Music/
│   │   ├── SFX/
│   │   └── Ambience/
│   └── UI/
│       ├── Icons/
│       ├── Fonts/
│       └── Themes/
│
├── Scenes/
│   ├── Core/
│   ├── Characters/
│   │   ├── Player/
│   │   ├── Enemies/
│   │   ├── Bosses/
│   │   └── NPC/
│   ├── World/
│   │   ├── Rooms/
│   │   ├── Corridors/
│   │   └── Generation/
│   ├── Gameplay/
│   │   ├── Combat/
│   │   ├── Waves/
│   │   └── Objectives/
│   ├── Items/
│   ├── Abilities/
│   ├── Shop/
│   ├── UI/
│   └── Multiplayer/
│
├── Scripts/
│   ├── Core/
│   ├── GameFlow/
│   ├── Player/
│   ├── Characters/
│   ├── Enemies/
│   ├── Bosses/
│   ├── Combat/
│   ├── Damage/
│   ├── Abilities/
│   ├── Items/
│   ├── SoulStones/
│   ├── Shop/
│   ├── Economy/
│   ├── Rooms/
│   ├── Corridors/
│   ├── Generation/
│   ├── Waves/
│   ├── Objectives/
│   ├── Quests/
│   ├── Multiplayer/
│   ├── UI/
│   └── Utilities/
│
├── Resources/
│   ├── Characters/
│   ├── Enemies/
│   ├── Bosses/
│   ├── Items/
│   ├── Abilities/
│   ├── SoulStones/
│   ├── Rooms/
│   ├── Corridors/
│   ├── Waves/
│   ├── Objectives/
│   └── Shops/
│
├── Data/
│   ├── Balance/
│   ├── Localization/
│   │   ├── ru/
│   │   └── en/
│   └── Config/
│
├── Documentation/
│   ├── GDD.md
│   ├── KFL_INFO.md
│   ├── TECHNICAL_OVERVIEW.md
│   ├── AI_WORK_PROTOCOL.md
│   ├── AI_CHANGELOG.md
│   ├── Architecture/
│   ├── Systems/
│   ├── Decisions/
│   ├── Roadmap/
│   └── Assets/
│       └── References/
│
├── Tools/
│   ├── DocumentationGenerator/
│   └── Development/
│
└── docs/                     # GitHub Pages; отдельная веб-страница проекта
    ├── index.html
    ├── assets/
    │   ├── css/
    │   ├── js/
    │   └── images/
    └── README.md
```

## Назначение крупных каталогов

- `Assets/` — исходные визуальные и звуковые файлы.
- `Scenes/` — Godot-сцены `.tscn`.
- `Scripts/` — C#-логика. Не складывать сюда `.tres` и модели.
- `Resources/` — Godot Resource-файлы `.tres` и их определения, если используются.
- `Data/` — внешние таблицы/конфиги баланса и локализации, если они действительно нужны.
- `Documentation/` — спецификации, архитектура, решения и журнал работы ИИ.
- `Tools/` — инструменты разработчика, не игровые runtime-системы.
- `docs/` — только статические файлы GitHub Pages. Не путать с `Documentation/`.

## Правило namespace

Не придумывать namespace заранее. Сначала проверить существующий `KFL.csproj`, корневое пространство имён и текущие C#-файлы. Если проект ещё пустой, предложить единый namespace `KFL` и согласовать его до массового создания кода.

## Что не создавать заранее

Не генерировать десятки пустых классов, сцен, ресурсов или «заглушек ради количества». Создавать папки и файлы тогда, когда начинается соответствующая задача. Цель структуры — понятное разделение ответственности, а не максимальное число каталогов.
