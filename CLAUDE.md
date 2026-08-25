# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Setup

```bash
# Create a virtual env and activate it
uv venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install the package in development mode
uv pip install -e .
```

## Commands

```bash
# Start the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run a single test file / test case
uv run pytest tests/test_document.py
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_pdf
```

## Architecture

This is a Python MCP (Model Context Protocol) server that exposes document-processing utilities as tools for AI assistants, built on `mcp[cli]` (FastMCP) with `markitdown` doing the actual format conversion.

- **`main.py`** is the server entry point. It creates a `FastMCP("docs")` instance and registers tool functions onto it via `mcp.tool()(function)`. A function in `tools/` is inert until it is explicitly registered here — adding a new file under `tools/` does not expose it automatically.
- **`tools/`** holds plain Python functions (no MCP-specific code inside them) that implement the actual logic — e.g. `tools/document.py` converts binary document data to markdown via `markitdown`, `tools/math.py` has a simple `add` example. Keeping tool logic decoupled from MCP registration means these functions can be unit-tested directly (see `tests/`) without spinning up a server.
- **`tests/`** mirrors `tools/` and tests the underlying functions directly (not through the MCP protocol). `tests/fixtures/` holds binary sample files (`.docx`, `.pdf`) used as input for document-conversion tests.

### Defining a new MCP tool

1. Implement the function in the appropriate module under `tools/` (plain function, fully unit-testable on its own).
2. Register it in `main.py` with `mcp.tool()(my_function)`.
3. Always apply appropriate types to function args (and return type). Use `Field` from `pydantic` to annotate each parameter with a description:

   ```python
   from pydantic import Field

   def my_tool(
       param1: str = Field(description="Detailed description of this parameter"),
       param2: int = Field(description="Explain what this parameter does")
   ) -> ReturnType:
       """Comprehensive docstring here"""
       # Implementation
   ```

4. Write the docstring so it works standalone as tool documentation for an AI assistant consuming it — not just as an implementation comment:
   - Begin with a one-line summary
   - Provide a detailed explanation of functionality
   - Explain when to use (and not use) the tool
   - Include usage examples with expected input/output (see `tools/math.py::add` for the expected shape)
