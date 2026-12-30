# AGENTS.md — BloodSheet Development Guide

This document provides instructions, architectural rules, and coding conventions for AI coding agents working on the BloodSheet (bloodsheet) repository.

1. Project Overview

BloodSheet is a zero-dependency, AI-agent-first Excel (.xlsx) generation library and MCP tool server written in the Blood programming language.
• Core Goal: Abstract away OpenXML schemas, ZIP packaging, A1 coordinate math, and shared string tables behind a deterministic, contract-verified API.
• Target Consumers: Autonomous AI agents (via MCP stdio JSON-RPC) and Blood host applications.

2. Build, Test, and Lint Commands

Always verify changes by running the Blood toolchain before completing a task:
bash
# Build the library and MCP binary
blood build

# Build optimized release binary for the MCP server
blood build --release --bin bloodsheet-mcp

# Run all unit, contract, and OpenXML integration tests
blood test

# Check syntax, types, and algebraic effect signatures
blood check
請謹慎使用程式碼。

3. Repository Architecture & Module Boundaries

Respect strict separation of concerns across modules:
顯示安全碼
下載 SVG 格式的圖表

Key Boundaries

• src/writer/ must remain pure serialization. Do not put schema inference or JSON parsing inside writer/.
• src/mcp/ must only translate JSON-RPC payloads into Workbook structs and map SheetError effects into actionable JSON error responses.
• Never introduce external runtime dependencies (e.g., Python, LibreOffice, or C shared libraries). Keep the .xlsx writer 100% pure Blood.

4. Blood Language & Design Conventions


Algebraic Effects for Error Handling

• Never panic or unwrap on user/agent input. Model all recoverable failures as operations on the SheetError effect in src/effects.blood.
• Error variants must carry actionable remediation context so an AI caller can self-correct on retry:
	• InvalidSheetName(name: String, reason: String)
	• ColumnMismatch(expected: Int, actual: Int, row_index: Int)
	• InvalidFormula(expr: String, reason: String)
	• IoFailure(path: String, detail: String)

Design-by-Contract (requires / ensures)

• Enforce Excel specification invariants at function boundaries using Blood contracts:
	• Sheet names must be 1..=31 characters and must not contain \, /, ?, *, [, ], or :.
	• Column indices (col >= 1) and row indices (row >= 1) must be strictly 1-based before converting to A1 notation.
	• Generated A1 ranges (e.g., B2:B15) must satisfy start_row <= end_row and start_col <= end_col.

XML & OpenXML Safety

• Mandatory XML Escaping: All user-supplied strings (Cell::Text, sheet names, headers) must pass through the XML entity escaper (&, <, >, ", ') before writing to sheet1.xml or sharedStrings.xml.
• No Raw Formula Strings from Untrusted Input: Formulas must be constructed via src/formula.blood (Formula::Sum, Formula::Average, Formula::RowExpr) rather than raw string concatenation to prevent malformed OpenXML <f> tags.
• Column Auto-Sizing: Calculate column widths using max_char_len * 1.15 + 3.0 (clamped between 8.0 and 60.0) so Excel never displays ### truncation.

5. MCP Server Guidelines (src/mcp/server.blood)

• Strict stdio Hygiene: stdout is reserved exclusively for newline-delimited JSON-RPC 2.0 messages. Write all debug logs or warnings to stderr.
• Deterministic Responses: Every create_spreadsheet tool call must return a structured JSON object containing status, file, sheets_written, rows_written, and warnings.
• When SheetError is raised during an MCP call, catch it in the top-level MCP handler and return a structured isError: true tool result explaining the exact constraint violated.

6. Testing & Verification Checklist

When adding or modifying features, ensure:
1. Valid ZIP Structure: Generated .xlsx archives contain [Content_Types].xml, _rels/.rels, xl/workbook.xml, xl/_rels/workbook.xml.rels, xl/styles.xml, and xl/worksheets/sheet1.xml with valid CRC32 checksums.
2. XML Well-Formedness: Special characters (&, <, >, quotes, Unicode/CJK characters) in cell values serialize cleanly without breaking XML tags.
3. Contract Boundary Tests: Test edge cases (32-character sheet names, empty record arrays, mismatched row lengths) to confirm SheetError triggers cleanly.
If you're ready to start writing code, let me know:
• Which Blood source file you want to generate first (src/effects.blood, src/lib.blood, src/writer/zip.blood, or src/mcp/server.blood)
• Whether you want to target a specific Blood compiler version syntax or standard library module layout
