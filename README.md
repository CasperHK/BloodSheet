
# BloodSheet

A zero-hallucination, AI-agent-first Excel (.xlsx) generation library written in Blood.
BloodSheet (bloodsheet) abstracts away Excel internals—such as A1 coordinate math, shared string tables, XML schemas, and manual column widths—so AI agents can generate clean, formatted spreadsheets from structured data in a single function call or Model Context Protocol (MCP) tool invocation.

## Why BloodSheet?

Traditional spreadsheet libraries force callers to manage row/column indices, cell styles, and type casting manually—leading to off-by-one errors and broken formulas when driven by LLMs. BloodSheet solves this by design:
• Declarative Schema-to-Sheet: Pass a list of structured records or JSON payloads; BloodSheet automatically infers headers, applies number/currency/date types, and auto-fits column widths.
• Deterministic Algebraic Effects: File I/O and validation errors are modeled as explicit Blood effects (SheetError), giving AI agents machine-readable, self-correcting error feedback instead of opaque crashes.
• Compile-Time & Contract Safety: Uses Blood's precondition/postcondition contracts (requires / ensures) to guarantee valid sheet names, formula syntax, and cell bounds before writing a single byte.
• Built-in MCP Server Mode: Compiles to a standalone, zero-dependency native binary (bloodsheet-mcp) that exposes spreadsheet generation directly to AI agents over stdio.

## Project Structure

顯示安全碼
下載 SVG 格式的圖表

## Quick Start (Blood API)


1. Add Dependency

Add bloodsheet to your blood.toml:
```toml
[package]
name = "my-agent-tool"
version = "0.1.0"

[dependencies]
bloodsheet = { git = "https://github.com", tag = "v0.1.0" }
```

2. Generate an Excel File in 10 Lines

An AI agent or host application only needs to construct a Workbook and call write_xlsx:
```blood
module main

import bloodsheet.{Workbook, Sheet, Cell, write_xlsx}
import bloodsheet.effects.{SheetError}

fn main() / {IO, SheetError} {
    let report = Workbook::new("Q4_Financial_Summary.xlsx")
        .add_sheet(
            Sheet::from_records(
                name: "Revenue",
                headers: ["Region", "Units", "Revenue", "Margin"],
                rows: [
                    [Cell::Text("Hong Kong"), Cell::Int(1420), Cell::Currency(284000.00), Cell::Percent(0.32)],
                    [Cell::Text("Singapore"), Cell::Int(980),  Cell::Currency(196000.00), Cell::Percent(0.28)],
                ],
                auto_totals: true // Automatically appends a verified SUM row
            )
        )

    write_xlsx(report)
}
```

## AI Agent Integration (MCP Tool)

Compile the standalone MCP server binary so any MCP-compatible AI agent (Claude, OpenCode, Cline, Codex CLI, etc.) can generate spreadsheets directly:
```bash
blood build --release --bin bloodsheet-mcp
```

Exposed MCP Tool: create_spreadsheet

Tool Input Schema (JSON):
```json
{
  "output_path": "./reports/hardware_bom.xlsx",
  "sheets": [
    {
      "name": "BOM",
      "auto_totals": true,
      "freeze_header": true,
      "records": [
        { "Component": "Air780EHU", "Qty": 10, "Unit_Cost": 6.50 },
        { "Component": "ESP32-C6",  "Qty": 25, "Unit_Cost": 3.20 }
      ]
    }
  ]
}
```

Tool Output (Deterministic Feedback):
```json
{
  "status": "ok",
  "file": "./reports/hardware_bom.xlsx",
  "sheets_written": 1,
  "rows_written": 3,
  "warnings": []
}
```

If the agent passes an invalid sheet name (e.g., >31 characters or containing : * ? / \), the Blood effect handler catches SheetError::InvalidSheetName and returns an actionable JSON message instructing the agent on how to fix its input.

## Design Guarantees


Feature	How BloodSheet Handles It
Column Widths	Automatically calculated from string byte-length + padding; prevents ### truncation.
Header Styling	Bold text, subtle fill, and frozen top row enabled by default.
Formulas	Generated via typed helpers (auto_totals, row_formula) so agents never mistype cell ranges like B2:B99.
Sheet Names	Enforced via Blood contracts (len <= 31, forbidden characters stripped or flagged).
Dependencies	Pure Blood .xlsx (OpenXML + ZIP) writer—no Python, LibreOffice, or C runtime required.

Design Guarantees匯出到試算表

## Roadmap

• Pure Blood OpenXML (.xlsx) writer with auto-column sizing
• Typed Cell inference (Text, Int, Float, Currency, Percent, Date)
• auto_totals verified formula generation
• MCP stdio server binary (bloodsheet-mcp)
• Multi-sheet cross-reference formula builder
• Basic conditional formatting rules (e.g., highlight negative margins)

## License

MIT License.
Would you like me to write the initial Blood implementation files next? I can start with:
src/effects.blood and src/lib.blood (the core API, contracts, and SheetError definitions)src/writer/mod.blood (the OpenXML .xlsx generator)src/mcp/server.blood (the stdio JSON-RPC tool handler for AI agents)
