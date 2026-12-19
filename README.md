# BlazorApp1

A learning ASP.NET Core 8 Blazor Interactive Server app featuring parameterized components and a SQLite-backed form.
اپلیکیشن آموزشی ASP.NET Core 8 Blazor Server با کامپوننت پارامتری و فرم متصل به SQLite.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-Interactive%20Server-512BD4?logo=blazor&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>

<div dir="rtl">

## فارسی

### معرفی پروژه

`BlazorApp1` یک پروژه آموزشی مبتنی بر **ASP.NET Core 8 Blazor Web App** (`net8.0`) با حالت رندر **Interactive Server** است. این پروژه قالب پیش‌فرض Blazor را با یک کامپوننت `Counter` پارامتری و یک صفحه سفارشی `/form` گسترش می‌دهد که مقادیر چک‌باکس‌ها را با استفاده از `SqliteConnection` و `SqliteCommand` در یک پایگاه داده SQLite ذخیره می‌کند.

### ویژگی‌ها

- **رندر تعاملی سمت سرور (Interactive Server):** پیکربندی‌شده در `Program.cs` با `AddRazorComponents().AddInteractiveServerComponents()` و `AddInteractiveServerRenderMode()`.
- **کامپوننت پارامتری شمارنده (`/counter` و `/`):** کامپوننت `Counter.razor` پارامتر `[Parameter] public int incrementValue { get; set; } = 1;` را می‌پذیرد و صفحه `Home.razor` آن را به صورت `<Counter incrementValue="10"></Counter>` نمایش می‌دهد.
- **فرم متصل به SQLite (`/form`):** صفحه `Form.razor` شامل یک `EditForm` با دو چک‌باکس (`goorbali` و `karamoozali`) است که در صورت نیاز جدول `Favorites` را ایجاد و رکورد جدید را در SQLite درج می‌کند.
- **ناوبری و صفحات:** شامل صفحات `Home`، `Counter`، `Weather`، `Form` و `Error` درون `MainLayout` و `NavMenu`.

### ساختار پروژه

<div dir="ltr">

```text
BlazorApp1/
├── BlazorApp1.sln
└── BlazorApp1/
    ├── Components/
    │   ├── Layout/
    │   │   ├── MainLayout.razor(.css)
    │   │   └── NavMenu.razor(.css)         # لینک‌های Home، Counter، Weather و Form
    │   ├── Model/
    │   │   └── Class.cs
    │   ├── Pages/
    │   │   ├── Counter.razor               # شمارنده پارامتری (incrementValue)
    │   │   ├── Error.razor
    │   │   ├── Form.razor                  # فرم متصل به SQLite
    │   │   ├── Home.razor                  # نمایش <Counter incrementValue="10">
    │   │   └── Weather.razor
    │   ├── App.razor
    │   ├── Routes.razor
    │   └── _Imports.razor
    ├── Properties/
    │   └── launchSettings.json
    ├── wwwroot/                            # app.css، Bootstrap و favicon
    ├── BlazorApp1.csproj                   # هدف‌گذاری net8.0 و EF Core SQLite 8.0.22
    ├── BlazorApp1.sln                      # فایل Solution تکراری داخل پوشه پروژه
    ├── Program.cs                          # تنظیمات Interactive Server
    ├── appsettings*.json
    └── testDataBase.db                     # فایل پایگاه داده SQLite ثبت‌شده در مخزن
```

</div>

### پشته فناوری

- **زمان اجرا و فریمورک:** `.NET 8.0` (`net8.0`) و ASP.NET Core Blazor (Interactive Server)
- **زبان:** C# و Razor (`.razor`)
- **پایگاه داده:** SQLite از طریق پکیج `Microsoft.EntityFrameworkCore.Sqlite` نسخه `8.0.22` (استفاده‌شده به صورت مستقیم با ADO.NET: `SqliteConnection` / `SqliteCommand` در `Form.razor`)
- **رابط کاربری:** HTML، CSS و Bootstrap

### پیش‌نیازها و شروع به کار

#### پیش‌نیازها

- [SDK نسخه .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)

#### اجرای محلی

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/BlazorApp1.git
cd BlazorApp1

# بازیابی پکیج‌ها و اجرا
dotnet restore BlazorApp1.sln
dotnet run --project BlazorApp1
```

</div>

آدرس محلی نمایش‌داده‌شده در ترمینال (مطابق `BlazorApp1/Properties/launchSettings.json`) را باز کنید.

#### نکات مهم پیش از ارسال فرم `/form`

در فایل `BlazorApp1/Components/Pages/Form.razor` دو نکته وجود دارد که پیش از تست روی سیستم‌های دیگر باید اصلاح شوند:

۱. **مسیر ثابت ویندوز:** رشته اتصال SQLite به مسیر `Data Source=D:\dotNet projects\BlazorApp1\BlazorApp1\testDataBase.db` اشاره دارد. برای اجرا روی سیستم‌های دیگر، آن را به یک مسیر نسبی مانند `Data Source=testDataBase.db` تغییر دهید.
۲. **پارامتر SQL کامنت‌شده:** خط `insertCmd.Parameters.AddWithValue("@karamoozali", karamoozali ? 1 : 0);` در حال حاضر کامنت شده است، در حالی که دستور `insertSql` همچنان از `@karamoozali` استفاده می‌کند. برای جلوگیری از خطای زمان اجرا، پیش از ثبت فرم این خط را از حالت کامنت خارج کنید.

### مجوز

در حال حاضر فایل مجوزی (License) برای این مخزن تعیین نشده است.

</div>

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
