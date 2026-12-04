# ToDoWeb Quick Start and Usage

## Getting Started

Use Git, the [.NET 6 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/6.0), Node.js with npm, and a local PostgreSQL instance. The walkthrough was tested on Windows with .NET SDK 6.0.428, Node.js 26.8.1, and PostgreSQL 15.15. [.NET 6 has reached end of support](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

Run the app only on loopback with fictional data and a dedicated database. The API stores account passwords in plain text, receives them in the sign-in URL, and has no server-side authorization checks.

1. In a local PostgreSQL instance, create an empty database named `todoweb_demo` owned by a local login role of the same name. Replace `55438` in the command below with your instance's port. Prepare a [PostgreSQL password file](https://www.postgresql.org/docs/15/libpq-pgpass.html) with the matching loopback connection and your local database password.
2. Clone the repository and start the API from its root in PowerShell. Use a shell where `dotnet --version` selects the .NET 6 SDK.

```powershell
git clone https://github.com/Pikatoise/ToDoWeb.git
cd ToDoWeb
$passfile = Read-Host 'Absolute path to the PostgreSQL password file'
$env:ConnectionStrings__PgSql = "Host=127.0.0.1;Port=55438;Database=todoweb_demo;Username=todoweb_demo;Passfile=$passfile"
$env:ASPNETCORE_ENVIRONMENT = 'Development'
dotnet build Backend/ToDo.AspApi/ToDo.AspApi.csproj -c Release
dotnet run --project Backend/ToDo.AspApi/ToDo.AspApi.csproj -c Release --no-build --no-launch-profile -- --urls http://localhost:5038
```

Open [API status](http://localhost:5038/api/Status) to initialize the schema and check the connection. A healthy API returns HTTP 200 with an empty body. [Swagger UI](http://localhost:5038/swagger) is available in Development.

In a second PowerShell terminal, start the client from the repository root.

```powershell
cd Frontend/ToDo.React
npm.cmd ci
npm.cmd run dev -- --host localhost --port 5173 --strictPort
```

Open [http://localhost:5173](http://localhost:5173). The client expects its API at `http://localhost:5038`. The branch's `npm run build` command fails on unused TypeScript parameters. The Vite development server works with the existing source.

## Usage

1. Choose **Регистрация** (Register), create a fictional account, then sign in with **Войти** (Sign in).
2. Choose **Создать папку** (Create folder), name it `Workshop`, and save. Choose **Добавить задачу** (Add task), enter `Invites`, add a description, choose a future date under **Срок** (Deadline), select `Workshop` under **Папка** (Folder), and use **Сохранить** (Save). If the footer covers Save, tab to the button and press Enter.
3. Open the task by clicking its description or deadline. Set **Статус** (Status) to **Выполнено** (Completed) and save. Select `Workshop` in the sidebar and filter by **Выполнено** on the board to see the completed task.
4. To remove demo tasks, select their card headers and click **Удалить** (Delete) with the selection count.
