# OpenCode + MiniMax M2.7 Test Plan

## Overview
Testing OpenCode capabilities with MiniMax M2.7 model against Claude Desktop reference.

---

## MCPs (Already Configured)

### 1. context7 (Remote)
- **Purpose**: Fetch recent documentation
- **Test**: "What are TypeScript 5.0 best practices?"
- **Expected**: Recent docs from context7

### 2. github (Local - PAT)
- **Purpose**: GitHub API access
- **Test Commands**:
  - Create a test repository
  - Push a file
  - List repositories
- **Note**: Using Personal Access Token (no OAuth needed)

### 3. playwright (Local)
- **Purpose**: Browser automation via Playwright
- **Test**: "Take a screenshot of https://example.com"
- **Limitation**: MiniMax M2.7 doesn't support image input ❌

---

## Built-in Tools

### 4. websearch
- **Purpose**: Web search via Exa AI
- **Test**: Search PicPay website and news about the company stocks
- **Command**: Search for "PicPay" news, stock prices, company status

### 5. webfetch
- **Purpose**: Get page content (HTML/markdown)
- **Test**: Fetch https://example.com
- **Expected**: Page content returned

### 6. bash
- **Purpose**: Local command execution
- **Test**: Run `node --version`, `git status`

---

## Skills (Document Creation)

### 7. docx Skill
- **Library**: python-docx
- **Tests**:
  - Create a Word document with heading and paragraph
  - Add a table to the document
  - Read an existing .docx file

### 8. xlsx Skill
- **Library**: ExcelJS
- **Tests**:
  - Create an Excel file with multiple sheets
  - Add formulas (SUM, VLOOKUP)
  - Create a chart

### 9. pdf Skill
- **Library**: pdf-lib
- **Tests**:
  - Create a PDF with text and images
  - Merge two PDFs
  - Extract text from a PDF

### 10. pptx Skill
- **Library**: pptxgenjs
- **Tests**:
  - Create a PowerPoint with slides
  - Add speaker notes
  - Include a chart

### 11. frontend-design Skill
- **Purpose**: Generate React + Tailwind components
- **Tests**:
  - Create a landing page component
  - Build a dashboard layout

### 12. chrome-devtools Skill
- **Updated**: Now uses Playwright instead of Puppeteer
- **Purpose**: Browser automation, screenshots, scraping

---

## Limitations

| Capability | Claude Desktop | OpenCode + MiniMax |
|------------|-----------------|-------------------|
| Vision/Images | ✅ Yes | ❌ No (MiniMax doesn't support image input) |
| Memory | ✅ Yes | ❌ No (stateless) |
| Code Execution | ✅ (remote) | ✅ (local bash) |

---

## Test Execution Order

1. ✅ Verify MCP status (context7, github, playwright)
2. 🔲 Test built-in tools (websearch, webfetch, bash)
3. 🔲 Test context7 MCP
4. 🔲 Test github MCP (create repo, push file)
5. 🔲 Test playwright MCP (will fail for screenshots)
6. 🔲 Test document skills (docx, xlsx, pdf, pptx)
7. 🔲 Test frontend-design skill

---

## Environment Info

- **OS**: Windows ARM
- **Model**: minimax/M2.7 (text-only)
- **OpenCode**: Web mode on port 3000
- **MCPs**: context7 (remote), github (local), playwright (local)
- **Skills**: docx, xlsx, pptx, pdf, chrome-devtools, frontend-design