# Enrique

**Full-Stack Software Developer**

I build web applications, browser extensions and desktop tools. My work connects PHP backends, modern JavaScript interfaces and SQL data workflows, with a focus on clear architecture, practical problem solving and maintainable code.

## Case study: Importing Excel into MySQL with PHP

An XLSX worksheet can look ready to import while hiding duplicate column names or formulas. I designed the import to validate the first worksheet before creating a table or writing rows.

**Fictional workbook**

| Item Code | Item Name | Quantity |
| --- | --- | ---: |
| DEMO-001 | Paper clips | 12 |
| DEMO-002 | Index cards | 8 |

1. **Check the workbook.** Limit the upload size and ZIP expansion. Reject formulas in imported cells and validate the first worksheet before connecting to MySQL.
2. **Validate table and column names.** The example creates `DemoInventory` with `ItemCode`, `ItemName`, and `Quantity`. If the workbook has both `Item Code` and `Item.Code`, both normalize to `ItemCode`, so the importer rejects the workbook before creating the table.
3. **Write values with prepared statements.** After creating the table, insert the rows in a transaction using PDO. If an insert fails, rolling back the rows can still leave an empty table.

I use synthetic workbooks and database test doubles to check header collisions, rejected formulas, and parameter binding.

## Technical focus

| Area | Technologies and practices |
| --- | --- |
| Backend & APIs | PHP, Laravel, CakePHP, REST APIs, authentication and session management |
| Frontend | TypeScript, JavaScript, React, Vue, Angular, HTML and CSS |
| Data & integrations | MySQL, SQL Server, PDO, ODBC, XLSX imports and document workflows |
| Browser extensions | Manifest V3, content scripts, extension messaging, Shadow DOM and local preferences |
| Desktop | C#, WPF, Entity Framework and LINQ |
| Engineering | Input validation, prepared queries, focused regression tests and documented setup |

## Selected projects

| Project | Technical contribution |
| --- | --- |
| **Events & Survey API** | Laravel resource controllers, authenticated API access and multiple database configurations. |
| **Event Landing Page** | React and TypeScript components, responsive layouts and a state-driven event agenda. |
| **Badge Asset Manager** | Vue 3 interfaces, image previews, multipart API requests and spreadsheet export. |
| **Reader Noir Pro** | A Manifest V3 reading extension with a Shadow DOM control panel, configurable typography and saved preferences. |
| **Complaint Manager** | A C#/WPF complaint workflow with LINQ and Entity Framework database-first mappings. |
| **Spreadsheet Table Import** | Bounded XLSX parsing, validated table identifiers, prepared MySQL inserts and reproducible import/session tests. |

## How I work

- Trace a feature from the interface through its data flow and dependencies.
- Make focused changes that preserve existing behavior and keep the code easy to understand.
- Use repeatable checks, explicit configuration and clear documentation to make projects easier to review and maintain.

My project repositories are private. Code and technical walkthroughs are available for professional review on request.
