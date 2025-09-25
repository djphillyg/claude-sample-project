# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Setup (create virtual env and install dependencies)
uv venv
source .venv/bin/activate
uv pip install -e .

# Run the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_document.py

# Run specific test method
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_docx
```

## Architecture

This is a Python package that implements document processing tools exposed through an MCP (Model Context Protocol) server interface. The architecture follows a simple modular pattern:

### Core Components

- **main.py**: Entry point that creates the FastMCP server instance and registers tools
- **tools/**: Directory containing tool implementations as Python functions
- **tests/**: Test suite with fixtures for testing document conversion functionality

### MCP Tool Registration

Tools are implemented as regular Python functions and registered with the MCP server using decorators:

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("docs")
mcp.tool()(your_function)
```

The server is named "docs" and runs via `mcp.run()`.

### Tool Definition Guidelines

When creating new MCP tools, follow this pattern (based on tools/math.py):

```python
from pydantic import Field

def your_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does")
) -> ReturnType:
    """Comprehensive docstring with one-line summary.

    Detailed explanation of functionality.

    When to use:
    - Specific use case 1
    - Specific use case 2

    Examples:
    >>> your_tool("example", 42)
    expected_output
    """
    # Implementation
```

Tool docstrings should include:
1. One-line summary
2. Detailed functionality explanation
3. "When to use" section with specific scenarios
4. Code examples with expected input/output

### Document Processing

The project uses MarkItDown for document conversion:
- **tools/document.py**: Contains `binary_document_to_markdown()` function
- Supports DOCX and PDF conversion via markitdown[docx,pdf] dependency
- Uses BytesIO and StreamInfo for handling binary document data

### Testing Structure

Tests are located in `tests/` with fixture files in `tests/fixtures/`:
- Test fixtures: `mcp_docs.docx` and `mcp_docs.pdf`
- Tests verify document conversion functionality
- Uses pytest framework

## Dependencies

Key dependencies defined in pyproject.toml:
- **markitdown[docx,pdf]**: Document conversion library
- **mcp[cli]==1.8.0**: Model Context Protocol server framework
- **pydantic**: Data validation for tool parameters
- **pytest**: Testing framework
- Always apply appripriate types to function args