# Power BI Demo Projects

A collection of my most important Power BI reports. Seven working reports from different areas of a manufacturing business: budgeting, production planning, contractors, energy, HR, production volumes and productivity. Every report is a complete Power BI Project with a semantic model, DAX measures and a designed report layer.

## Projects

| Project | Area | What it does |
|---|---|---|
| [Budget Overview](Reports/Budget%20Overview/README.md) | Finance | Plan vs actual costs by cost center, cost bucket and budget owner |
| [Carriage Planner](Reports/Carriage%20Planner/README.md) | Production planning | Stock of carriages in the workshop and a forecast of how many to assemble and disassemble |
| [Contractors](Reports/Contractors/README.md) | Production, cost control | Purchased contractor services compared with the production volume |
| [Energy Analysis](Reports/Energy%20Analysis/README.md) | Energy | Hourly consumption of electricity, water, air, heat and steam, plus solar savings |
| [HR Vacations Overworking](Reports/HR%20Vacations%20Overworking/README.md) | HR | Accumulated vacation days and overtime / undertime hours of employees |
| [Production Volumes](Reports/Production%20Volumes/README.md) | Production | Production plan vs fact, C2S and C2P, daily to monthly horizons |
| [Productivity Report](Reports/Productivity%20Report/README.md) | Production, workforce | Planned vs actual productivity of people on production lines |

## Important: about the data

- **All data is generated.** Because of confidentiality policies, no real company data is published. Every report runs on sample Excel files with fictional values, so numbers, names and dates carry no real meaning.
- **ETL is simplified to EL.** In the original reports part of the Power Query logic cleaned and reshaped the source tables. Here that part is replaced by a direct connection to the generated sample files, so only the extract and load steps remain.
- **What these samples show best** is the report design, the semantic model and the DAX measures.

## Developer folders vs Release ZIPs

Each project is available in two forms:

| | Folder in this repository | ZIP in [Releases](https://github.com/T10ma/Power-BI-Demo-s/releases) |
|---|---|---|
| **For whom** | Developers who want to see how the report is built | Anyone who just wants to open the report |
| **Main file** | `Project/<name>.pbip` (Power BI Project) | `<name>.pbit` (template) |
| **Format** | Plain text files (PBIR + TMDL) | Template without data, plus the same project folder |
| **Version history** | Every change in a measure, query or visual is visible in the commits | A snapshot of the report at the time of the release |
| **Data path** | Set manually: Transform data → Edit parameters | Power BI asks for it when you open the `.pbit` |
| **Includes data** | Yes, `Data/` folder with the sample Excel file | Yes, the same `Data/` folder |

In both cases the report reads data through the **Data Folder** parameter, which must contain the full path to the sample Excel file on your computer. Step-by-step instructions are in the README of each project.

## Repository structure

```
Power-BI-Demo-s/
├── Reports/
│   ├── Budget Overview/
│   │   ├── README.md
│   │   ├── Data/                 <- sample Excel data
│   │   └── Project/              <- .pbip, .Report, .SemanticModel, .gitignore
│   ├── Carriage Planner/
│   └── ...                       <- the same layout for every project
├── .gitattributes
├── .gitignore
├── LICENSE
└── README.md
```

## Getting started

1. Pick a project in the table above and open its README.
2. For a quick look, download the ZIP from **Releases**, unzip it and open the `.pbit` file.
3. To explore the code, clone the repository (or use **Code → Download ZIP**) and open `Project/<name>.pbip`.

**Requirements:** Windows and the latest [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

## How the projects are stored

A Power BI Project (`.pbip`) is a folder of text files instead of one binary `.pbix`:

- `<name>.Report/` is the report layer in PBIR format (pages and visuals as JSON).
- `<name>.SemanticModel/` is the model in TMDL format: tables, columns, DAX measures and the Power Query (M) code of each table.

Because of this, GitHub shows readable differences between versions, for example a changed DAX formula or a modified query step. Plain `.pbix` files cannot do that.

## Skills demonstrated

Power BI Desktop, DAX, Power Query (M), data modeling, report design, Power BI Projects (PBIR / TMDL), Git and GitHub, technical documentation.

## License

Released under the [MIT License](LICENSE).

## Author

**Artem Kasay**, Data Analyst

Contact: [add LinkedIn or email here]
