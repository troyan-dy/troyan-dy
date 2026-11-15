<p align="center"><a href="README.md">English</a> · <b>Русский</b></p>

# Дмитрий Троян

Python-разработчик и тимлид из Москвы. Проектирую высоконагруженные системы, разрабатываю фреймворки и инструменты для других разработчиков. В последнее время много работаю с ИИ-агентами: пишу навыки и плагины для Claude Code и Codex и делаю вместе с ними небольшие браузерные игры.

Пишу на Python (asyncio, FastAPI), на Rust там, где Python не хватает скорости, и на TypeScript для игр.

Написать мне можно в [Telegram](https://t.me/troyandu).

## Игры

Все три открываются в браузере, ставить ничего не нужно.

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

## Библиотеки для Python

| Библиотека | PyPI | Что делает |
| --- | --- | --- |
| [nuke-di](https://github.com/troyan-dy/nuke-di) | [![PyPI](https://img.shields.io/pypi/v/nuke-di)](https://pypi.org/project/nuke-di/) | Внедрение зависимостей для асинхронного Python на обычных аннотациях типов. Строит дерево зависимостей, создаёт каждый клиент один раз и сам подключает и отключает его. Работает с FastAPI, Litestar, FastStream, aiogram, инструментами MCP и taskiq. |
| [matchapi](https://github.com/troyan-dy/matchapi) | [![PyPI](https://img.shields.io/pypi/v/matchapi)](https://pypi.org/project/matchapi/) | HTTP-фреймворк в одном файле для granian поверх RSGI. Сервис это одна функция, а роутер заменяет `match`. |
| [fastotel](https://github.com/troyan-dy/fastotel) | [![PyPI](https://img.shields.io/pypi/v/fastotel)](https://pypi.org/project/fastotel/) | Замена частей OpenTelemetry Python SDK, написанная на Rust. Сборка пачек, кодирование и отправка спанов идут в потоке, который не берёт GIL. Пре-альфа. |
| [fastapi-depends](https://github.com/troyan-dy/fastapi-depends) | [![PyPI](https://img.shields.io/pypi/v/fastapi-depends)](https://pypi.org/project/fastapi-depends/) | Зависимости FastAPI за пределами приложений на FastAPI. |

## Инструменты для ИИ-агентов

- [cross-review](https://github.com/troyan-dy/cross-review): плагин Claude Code для перекрёстного ревью. Claude и Codex читают одно изменение, проверяют находки друг друга по коду, а оставшиеся споры разбирает модератор.
- [codex-collab](https://github.com/troyan-dy/codex-collab): навык Claude Code, с которым Claude до начала работы обсуждает с Codex план, техническую развилку или готовый код, и весь диалог виден.
- [remplanner-skills](https://github.com/troyan-dy/remplanner-skills): навыки для планировки квартиры с агентом. Обведи план БТИ, расскажи, как живёшь, получи планировки с проверкой эргономики и открой каждую в RemPlanner.

## Эксперименты

- [asyncio-vs-free-threaded](https://github.com/troyan-dy/asyncio-vs-free-threaded): воспроизводимые замеры того, что даёт веб-сервису отказ от GIL. Один сервис на FastAPI в event loop, потоках и процессах на обычной и free-threaded сборках CPython 3.14.
- [flatinfo](https://github.com/troyan-dy/flatinfo): снимать или покупать. Вводишь адрес и получаешь помесячное сравнение капитала того, кто снимает, и того, кто купил.
- [tg_agg](https://github.com/troyan-dy/tg_agg): бот, который ведёт несколько Telegram-каналов на автопилоте. Для каждого читает RSS-ленту, выбирает с помощью LLM самую важную новость и публикует её в тоне канала.
