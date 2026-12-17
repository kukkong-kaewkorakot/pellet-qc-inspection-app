# Pellet Quality Inspection App

A Windows desktop application for quality inspection of resin pellets. It sits between the operator, the VisionMaster machine vision software (over TCP) and a SQL Server database.

**Built with:** C#, .NET 8, WPF, SQL Server, TCP sockets

## Highlights

- Asynchronous TCP client that sends capture and measurement commands to VisionMaster and fills the results into the screen
- Database access through views and stored procedures, with timeouts so a slow server does not freeze the screen
- Screens for lot tracking, sample types, inspection limits and patterns
- Keyboard-driven inspection flow for operators
- Export to CSV, Excel and PDF

> **Status: in development.** Several screens still use sample data or are not yet connected. See [Current status](#current-status).

## How it fits together

```
                 TCP (default port 7930)
  VisionMaster   <----------------------->  Inspection app <------>  SQL Server
 (grab image, measure, defects)             (operator UI)           (camera_inspection)
```

## Requirements

- Windows
- .NET 8 SDK, or Visual Studio 2022 with the *.NET desktop development* workload
- SQL Server (the default settings expect SQL Server Express)
- VisionMaster, set up to listen on TCP, for measurement features

## Build and run

1. Clone the repository.
2. Open the solution (`.sln`) file in Visual Studio.
3. Set the main application (not the `dummy_` projects) as the startup project.
4. Press **F5**.

A console window opens with the app and shows debug messages.

## Configuration

Settings are in the main project's `Properties/Settings.settings` (copied into `App.config`). **Edit them for your environment before running.**

| Setting | Purpose |
|---|---|
| `DatabaseConnectionString1` | Main database (`camera_inspection`) |
| `DatabaseConnectionString2` | Test database (`test_app_db`) |
| `ServerIp`, `ServerPort` | Address of VisionMaster |
| `...Table`, `...Procedure` | Names of the database tables and stored procedures |

Replace the connection strings with your own, use an account with only the rights the app needs, and do not commit real credentials.

## Database

The database scripts are not included in this repository. The app expects these objects:

| Name | Type | Used for |
|---|---|---|
| `uv_lot_onprocess` | View | Lot Table screen |
| `tb_master_SamepleGroupName` | Table | Sample types |
| `tb_master_sample_item` | Table | Inspection items |
| `tb_master_sample_limit` | Table | Limits per sample type |
| `tb_master_pattern` | Table | Patterns |
| `tb_master_grade_pattern` | Table | Pattern assigned to each grade |
| `tb_master_daimeter` | Table | Pellet diameter limits |
| `usp_authenticate_user` | Procedure | Login |
| `usp_lot_add` | Procedure | Add a lot |
| `usp_UpdateOrInsertMasterSampleLimit` | Procedure | Save sample limits |
| `usp_insert_or_update_master_pattern` | Procedure | Save patterns |

Some names contain spelling mistakes (`Sameple`, `daimeter`). They are written here as the app uses them.

Most database loads time out after 2 seconds.

## Screens

| Menu | What it does |
|---|---|
| **Login** | Sign in. The other menus stay disabled until then. |
| **Lot Table** | Lots in progress. Add a lot, export, and select a row to open it. |
| **Lot Overview** | Batches for the selected lot. Double-click a batch to inspect it, or open the pellet diameter window. |
| **Set Sample Type** | Create and edit sample types and their limits. |
| **Set Manage Pattern** | Create and edit patterns. |
| **Set Pattern** | Assign a pattern to each grade. |
| **Operating** | Menu entry only. The inspection window opens from a batch in Lot Overview. |
| **Report 1 / Report 2** | Inspection reports with CSV, Excel and PDF export. |
| **Master Configuration** | Master defect values. |

### Inspection window

| Key / button | Action |
|---|---|
| **Space** | Capture an image for the current sample |
| **Enter** | Confirm the current sample and move to the next (5 samples, then a summary) |
| **OK** / **NG** | Close the window and mark the batch |

## VisionMaster protocol

The app connects to VisionMaster as a TCP client.

**App to VisionMaster** (UTF-8 text, ends with a newline)

| Message | Meaning |
|---|---|
| `grabM` | Capture an image |
| `grabM,<lot>_<grade>_<batch>_sample<n>.jpg` | Capture and save under this name |
| `measureL` | Measure pellet length |
| `measureAB` | Measure pellet A and B diameters |
| `resetDefects987654321` | Reset the defect counts |

**VisionMaster to app** (a leading `STX` and trailing `ETX` are removed if present)

- **Defect counts:** 23 comma-separated `name:value` pairs, in the same order as the fields on screen.
- **Diameter results:** a type field `0:L` or `0:AB`, followed by 30 comma-separated entries that start with the pellet number (`1`–`30`).

Each TCP read is treated as one complete message.

Sample images are read from a `SampleImages` folder next to the executable.

## Current status

| Area | State |
|---|---|
| Login | **Not secure yet.** Clicking the Login button signs in without checking the password. Pressing Enter calls the database, but any result set counts as success. |
| Report 1, Report 2 | Show hard-coded sample data |
| Saving inspection results | Code exists but is not called |
| Saving diameter results | Collected in the window but not written to the database |
| Lot Overview **Record** and **Send Data** | Placeholders |
| Master Configuration | Layout with fixed values only |
| Operator name in inspection | Fixed placeholder |

## Project structure

```
repository/
├── <solution>.sln
├── <main application>/
│   ├── MainWindow.xaml           Window and side menu
│   ├── AppVar.cs                 Shared state (current user, login)
│   ├── Batch_Class.cs            Batch inspection data
│   ├── UserControl/              One file per screen
│   ├── Element_UserControl/      Reusable UI parts
│   ├── Windows/                  Pop-up windows
│   ├── library/                  Database settings, TCP client, HandleDatabase.dll
│   ├── Properties/               Settings and publish profile
│   └── image/, Fonts/            Assets
├── dummy_project/                Small app for testing TCP communication
└── dummy_Test_DB_console_app/    Console app for testing database access
```

## Main libraries

- `HandleDatabase.dll`: database helper, included as a binary in `library/`
- MahApps.Metro, MaterialDesignThemes, Extended.Wpf.Toolkit: user interface
- EPPlus: Excel export (the code sets the non-commercial license; a company deployment needs a commercial one)
- iTextSharp 5: PDF export (AGPL or commercial license)
- System.Data.SqlClient: SQL Server access
