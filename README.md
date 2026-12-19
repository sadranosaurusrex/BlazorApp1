# BlazorApp1

A learning ASP.NET Core 8 Blazor Interactive Server app featuring parameterized components and a SQLite-backed form.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-Interactive%20Server-512BD4?logo=blazor&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)

---

## English

### Overview

`BlazorApp1` is a learning project built with **ASP.NET Core 8 Blazor Web App** (`net8.0`) using the **Interactive Server** render mode. It extends the default Blazor template with a parameterized `Counter` component and a custom `/form` page that stores checkbox selections into a local SQLite database using `SqliteConnection` / `SqliteCommand`.

### Features

- **Interactive Server Rendering:** Configured in `Program.cs` with `AddRazorComponents().AddInteractiveServerComponents()` and `AddInteractiveServerRenderMode()`.
- **Parameterized Counter Component (`/counter` & `/`):** `Counter.razor` accepts `[Parameter] public int incrementValue { get; set; } = 1;`, and `Home.razor` embeds `<Counter incrementValue="10"></Counter>`.
- **SQLite Form (`/form`):** `Form.razor` renders an `EditForm` with two checkboxes (`goorbali`, `karamoozali`), creates a `Favorites` table if needed, and inserts submissions into SQLite.
- **Navigation & Pages:** Includes `Home`, `Counter`, `Weather`, `Form`, and `Error` pages inside `MainLayout` / `NavMenu`.

### Project Structure

```text
BlazorApp1/
├── BlazorApp1.sln
└── BlazorApp1/
    ├── Components/
    │   ├── Layout/
    │   │   ├── MainLayout.razor(.css)
    │   │   └── NavMenu.razor(.css)         # Links to Home, Counter, Weather, Form
    │   ├── Model/
    │   │   └── Class.cs
    │   ├── Pages/
    │   │   ├── Counter.razor               # Parameterized counter (incrementValue)
    │   │   ├── Error.razor
    │   │   ├── Form.razor                  # EditForm persisting to SQLite
    │   │   ├── Home.razor                  # Embeds <Counter incrementValue="10">
    │   │   └── Weather.razor
    │   ├── App.razor
    │   ├── Routes.razor
    │   └── _Imports.razor
    ├── Properties/
    │   └── launchSettings.json
    ├── wwwroot/                            # app.css, Bootstrap, favicon
    ├── BlazorApp1.csproj                   # Targets net8.0 + EF Core SQLite 8.0.22
    ├── BlazorApp1.sln                      # Duplicate solution file inside project dir
    ├── Program.cs                          # Interactive Server setup
    ├── appsettings*.json
    └── testDataBase.db                     # Committed SQLite database file
```

### Tech Stack

- **Runtime & Framework:** .NET 8.0 (`net8.0`), ASP.NET Core Blazor (Interactive Server)
- **Language:** C#, Razor (`.razor`)
- **Database:** SQLite via `Microsoft.EntityFrameworkCore.Sqlite` `8.0.22` (used directly through ADO.NET `SqliteConnection` / `SqliteCommand` in `Form.razor`)
- **UI & Styling:** HTML, CSS, Bootstrap

### Prerequisites & Getting Started

#### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

#### Run Locally

```bash
git clone https://github.com/sadranosaurusrex/BlazorApp1.git
cd BlazorApp1

# Restore packages and run
dotnet restore BlazorApp1.sln
dotnet run --project BlazorApp1
```

Open the local URL displayed in the terminal (configured in `BlazorApp1/Properties/launchSettings.json`).

#### Known Caveats for `/form`

Before submitting the `/form` page on another machine, note two things currently present in `BlazorApp1/Components/Pages/Form.razor`:

1. **Hardcoded Windows path:** The SQLite connection string points to `Data Source=D:\dotNet projects\BlazorApp1\BlazorApp1\testDataBase.db`. Change it to a relative path such as `Data Source=testDataBase.db` for portability across machines and OSes.
2. **Commented-out SQL parameter:** The line `insertCmd.Parameters.AddWithValue("@karamoozali", karamoozali ? 1 : 0);` is currently commented out, while `insertSql` still references `@karamoozali`. Uncomment it before submitting the form to avoid a runtime error.

### License

No license file is currently specified in this repository.

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
