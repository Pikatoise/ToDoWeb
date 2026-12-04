<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">ToDoWeb</h1>
<p align="center">Русскоязычное веб-приложение для организации личных задач по папкам, срокам и статусам.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия на код: MIT"></a>
  <img src="https://img.shields.io/badge/.NET-6-512BD4?style=flat-square" alt=".NET 6">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#скриншоты">Скриншоты</a> · <a href="docs/getting-started.md">Быстрый старт и использование (EN)</a></p>

<p align="center"><img src="docs/assets/screenshots/task-board.png" alt="Доска ToDo с вымышленными задачами мастер-класса, цветными отметками статусов и боковой панелью папок"></p>

*Доска задач для вымышленного мастер-класса.*

## О проекте

ToDoWeb состоит из клиента на React и API на ASP.NET Core с базой PostgreSQL. У каждого профиля свои задачи и папки. На доске видны сроки, а цветные отметки различают задачи в работе, выполненные и проваленные.

Клиент использует React 18 и Vite 4 с компонентами shadcn/ui. API использует ASP.NET Core 6 и Entity Framework Core 7 с провайдером Npgsql.

## Возможности

- Создавать локальную демонстрационную учётную запись, входить и менять пароль на странице профиля.
- Создавать и редактировать задачи с названием, необязательным описанием, сроком и необязательной папкой.
- Фильтровать задачи по папке и статусу. При загрузке доска помечает просроченные задачи в работе как проваленные.
- Переименовывать папки, удалять папку с задачами или с их сохранением и удалять сразу несколько выбранных задач.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=light" alt="React, TypeScript, Vite, Tailwind CSS, ASP.NET Core и PostgreSQL">
</picture>

## Скриншоты

<p align="center"><img src="docs/assets/screenshots/task-editor.png" alt="Редактор вымышленной задачи Invites со статусом, папкой и декабрьским календарём сроков"></p>

*Редактирование задачи мастер-класса и её срока.*

## Лицензия

Авторский исходный код проекта распространяется по [лицензии MIT](LICENSE). Для скопированных компонентов shadcn/ui действует MIT, для иконок Lucide — ISC, а для иконок на основе Feather — MIT. См. [лицензии сторонних компонентов](THIRD-PARTY-NOTICES.md).

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
