<p align="center"><a href="README.md">English</a> · <b>Русский</b></p>

# Дмитрий Троян

Python-разработчик и тимлид из Москвы. Проектирую высоконагруженные сервисы, создаю фреймворки и инструменты для разработчиков. В последнее время много работаю с ИИ-агентами для разработки — пишу навыки, плагины и бенчмарки для Claude Code, Codex и OpenCode, а также делаю вместе с ними небольшие браузерные игры.

Стек: Python (`asyncio`, FastAPI), Rust там, где Python упирается в производительность, и TypeScript для браузерных игр и UI-плагинов.

Написать мне можно в [Telegram](https://t.me/troyandu).

## Библиотеки для Python

| Библиотека | PyPI | Что делает |
| --- | --- | --- |
| [nuke-di](https://github.com/troyan-dy/nuke-di) | [![PyPI](https://img.shields.io/pypi/v/nuke-di)](https://pypi.org/project/nuke-di/) | Внедрение зависимостей для асинхронного Python на обычных аннотациях типов без внешних зависимостей. Строит дерево, создаёт каждый клиент один раз и конкурентно управляет `connect()` / `disconnect()`. Работает с FastAPI, Litestar, FastStream, aiogram, инструментами MCP и taskiq. |
| [matchapi](https://github.com/troyan-dy/matchapi) | [![PyPI](https://img.shields.io/pypi/v/matchapi)](https://pypi.org/project/matchapi/) | HTTP-фреймворк в одном файле для granian поверх RSGI. Сервис — одна функция, а роутер заменяет `match`. |
| [fastotel](https://github.com/troyan-dy/fastotel) | [![PyPI](https://img.shields.io/pypi/v/fastotel)](https://pypi.org/project/fastotel/) | Замена частей OpenTelemetry Python SDK, написанная на Rust. Сборка пачек, кодирование и отправка спанов идут в потоке, который не берёт GIL. Пре-альфа. |
| [fastapi-depends](https://github.com/troyan-dy/fastapi-depends) | [![PyPI](https://img.shields.io/pypi/v/fastapi-depends)](https://pypi.org/project/fastapi-depends/) | Зависимости FastAPI за пределами приложений на FastAPI. |

## Инструменты для ИИ-агентов

- [cross-review](https://github.com/troyan-dy/cross-review): плагин Claude Code для перекрёстного ревью. Claude, Codex и опционально Gemini через MCP читают одно изменение в настраиваемой панели, проверяют находки друг друга по коду, а оставшиеся споры разбирает модератор.
- [codex-collab](https://github.com/troyan-dy/codex-collab): навык Claude Code, с которым Claude до начала работы обсуждает с Codex план, техническую развилку или готовый код, и весь диалог виден.
- [agentic-gateflow](https://github.com/troyan-dy/agentic-gateflow): эталонный бэкенд на FastAPI с поэтапным оркестратором агентного SDLC и трёхуровневыми проверками качества.
- **Плагины для OpenCode Desktop**: расширения интерфейса для OpenCode Desktop — [дерево агентов](https://github.com/troyan-dy/opencode-desktop-agent-tree), [оформление панелей](https://github.com/troyan-dy/opencode-desktop-panel-appearance), [палитра One Dark Pro](https://github.com/troyan-dy/opencode-desktop-vscode-palette), [компактная квота](https://github.com/troyan-dy/opencode-desktop-compact-quota), [левая панель](https://github.com/troyan-dy/opencode-desktop-left-panel) и [логотип нового чата](https://github.com/troyan-dy/opencode-desktop-chat-wordmark).
- [remplanner-skills](https://github.com/troyan-dy/remplanner-skills): навыки для планировки квартиры с агентом. Обведи план БТИ, расскажи, как живёшь, получи планировки с проверкой эргономики и открой каждую в RemPlanner.

## Бенчмарки и эксперименты

- [llm-land-water-benchmark](https://github.com/troyan-dy/llm-land-water-benchmark): сможет ли LLM восстановить карту мира по одним координатам? Бенчмарк 16 200 точек широты и долготы против Natural Earth через OpenAI Codex (`gpt-6.2-sol` показала 98,56% точности) с картами предсказаний и расхождений.
- [asyncio-vs-free-threaded](https://github.com/troyan-dy/asyncio-vs-free-threaded): воспроизводимые замеры того, что даёт веб-сервису отказ от GIL. Один сервис на FastAPI в event loop, потоках и процессах на обычной и free-threaded сборках CPython 3.14.
- [flatinfo](https://github.com/troyan-dy/flatinfo): снимать или покупать. Вводишь адрес и получаешь помесячное сравнение капитала того, кто снимает, и того, кто купил.
- [tg_agg](https://github.com/troyan-dy/tg_agg): бот, который ведёт несколько Telegram-каналов на автопилоте. Для каждого читает RSS-ленту, выбирает с помощью LLM самую важную новость и публикует её в тоне канала.

## Браузерные игры

Все открываются в браузере, ставить ничего не нужно.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/yes-driven-development/"><img src="assets/ydd.webp" alt="Yes-Driven Development, экран города: разработчик за столом в окружении компаний, на которые он работает"></a>
      <br>
      <b>Yes-Driven Development</b>
      <br>
      Кликер про методологию, в которой человек принимает одно решение: Да. Остальное делает Claude. Восемь экранов, от терминала до кабеля вокруг Земли.
      <br>
      <a href="https://troyan-dy.github.io/yes-driven-development/">Играть</a> · <a href="https://github.com/troyan-dy/yes-driven-development">Исходники</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/td-game/"><img src="assets/necropolis.webp" alt="Некрополис: некромантские башни вдоль дороги через тёмный лес, рыцари идут к склепу"></a>
      <br>
      <b>Некрополис</b>
      <br>
      Tower defense в тёмном пиксельном фэнтези. Семь некромантских башен, 20 волн с двумя боссами, каждый забег на новой карте.
      <br>
      <a href="https://troyan-dy.github.io/td-game/">Играть</a> · <a href="https://github.com/troyan-dy/td-game">Исходники</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://troyan-dy.github.io/b2b-saas/"><img src="assets/b2b-saas.webp" alt="B2B SaaS: продукт из изометрических блоков, агенты за столами и город клиентов с подписками"></a>
      <br>
      <b>B2B SaaS</b>
      <br>
      Тайкун про то, как в одиночку собрать свой стартап на ИИ. Смешай трендовую идею, собери продукт из блоков с агентами Клода и выйди в плюс, пока не кончились сбережения.
      <br>
      <a href="https://troyan-dy.github.io/b2b-saas/">Играть</a> · <a href="https://github.com/troyan-dy/b2b-saas">Исходники</a>
    </td>
  </tr>
</table>

- **VELOCITY** ([Играть](https://troyan-dy.github.io/VELOCITY/) · [Исходники](https://github.com/troyan-dy/VELOCITY)): гонка на время над океаном на WebGL 2 — 6,43 км, 36 ворот, автономная сборка в один HTML-файл.
- **Трамвайное бюро** ([Играть](https://troyan-dy.github.io/tramway-bureau/) · [Исходники](https://github.com/troyan-dy/tramway-bureau)): игра об управлении трамвайной сетью Приморска.

## Карты и ИИ для Warcraft III

- [wc3-castle-fight-perks-131](https://github.com/troyan-dy/wc3-castle-fight-perks-131): Castle Fight: Perks Edition для Warcraft III 1.31.1 — драфт зданий, 76 перков и матчи с ИИ-ботами.
- [wc3-holy-war-bots](https://github.com/troyan-dy/wc3-holy-war-bots): мод карты Holy Wars для Warcraft III с ИИ-ботами на 22 архетипах, переработанным турниром и режимом Unlimited Mode.
