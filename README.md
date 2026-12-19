<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">ToDoWeb</h1>
<p align="center">A Russian-language web app for organizing personal tasks by folder, deadline, and status.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license: MIT"></a>
  <img src="https://img.shields.io/badge/.NET-6-512BD4?style=flat-square" alt=".NET 6">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="docs/getting-started.md">Quick start and usage</a></p>

<p align="center"><img src="docs/assets/screenshots/task-board.png" alt="ToDo task board with fictional workshop tasks, color-coded statuses, and a folder sidebar"></p>

*Task board for a fictional workshop.*

## Overview

ToDoWeb pairs a React client with an ASP.NET Core API backed by PostgreSQL. Each profile has its own tasks and folders. The task board shows deadlines and uses color to distinguish in-progress, completed, and failed tasks.

The client uses React 18 and Vite 7 with shadcn/ui components. The API uses ASP.NET Core 6 and Entity Framework Core 7 with the Npgsql provider.

## Features

- Register a local demo account, sign in, and change its password from the profile page.
- Create and edit tasks with a title, optional description, deadline, and optional folder.
- Filter the board by folder and status. When the board loads, it marks overdue in-progress tasks as failed.
- Rename folders, delete a folder with or without its tasks, and select several task cards for bulk deletion.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,dotnet,postgres&amp;theme=light" alt="React, TypeScript, Vite, Tailwind CSS, ASP.NET Core, and PostgreSQL">
</picture>

## Screenshots

<p align="center"><img src="docs/assets/screenshots/task-editor.png" alt="Editor for the fictional Invites task with status, folder, and December deadline calendar"></p>

*Editing a workshop task and its deadline.*

## License

The project's original source code is licensed under the [MIT License](LICENSE). The copied shadcn/ui components use MIT, and Lucide icons use ISC with MIT terms for icons derived from Feather. See [third-party notices](THIRD-PARTY-NOTICES.md).

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
