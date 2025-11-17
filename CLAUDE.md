# CLAUDE.md - AI Assistant Guide for NotebookLM Skill

**Purpose**: Comprehensive guide for AI assistants (Claude, GPT, etc.) working with this codebase
**Audience**: AI coding assistants, automated tools, future AI maintainers
**Last Updated**: 2025-11-17

---

## Quick Reference

```bash
# Repository Type
Claude Code Skill - Browser automation for NotebookLM queries

# Language & Stack
Python 3.8+ | Patchright (browser automation) | JSON storage

# Key Directories
scripts/      # All Python code (~2,000 lines)
references/   # Extended documentation
data/         # Runtime data (gitignored, auto-created)
.venv/        # Virtual environment (gitignored, auto-created)

# Entry Point
scripts/run.py - Universal wrapper that handles all environment setup

# Documentation
README.md     # User guide (405 lines)
SKILL.md      # Claude Code skill instructions (256 lines)
UPDATES.md    # Project status and roadmap
CLAUDE.md     # This file - AI assistant guide
```

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Testing Strategy](#testing-strategy)
7. [Debugging Guide](#debugging-guide)
8. [Git Workflow](#git-workflow)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Architecture Overview

### System Design Philosophy

1. **Self-Contained**: Everything in skill directory, no global pollution
2. **Stateless Queries**: Each question = fresh browser session (no persistent state)
3. **Auto-Setup**: First run creates venv, installs deps, configures everything
4. **Graceful Degradation**: Clear error messages, recovery instructions
5. **Security First**: All sensitive data in gitignored `data/` directory

### Architecture Pattern: Stateless Browser Automation

```
User Request (via Claude)
    ↓
SKILL.md Instructions Load
    ↓
scripts/run.py (venv wrapper)
    ↓
scripts/ask_question.py
    ↓
1. Load auth from data/browser_state/
2. Launch Chromium with persistent context
3. Navigate to notebook URL
4. Type question (human-like speed)
5. Wait for stable answer (3-poll confirmation)
6. Extract text
7. Close browser
    ↓
Return answer + FOLLOW_UP_REMINDER
    ↓
Claude asks follow-ups if needed
    ↓
Claude synthesizes complete answer for user
```

### Key Architectural Decisions

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
| **Stateless sessions** | Simpler, no session management complexity | No conversation context, must include context in each question |
| **Browser automation** | No official NotebookLM API available | Slower than API, fragile to UI changes |
| **Persistent browser context** | Maintains authentication across queries | Larger storage footprint (~100MB) |
| **run.py wrapper** | Ensures correct venv activation | Extra layer of indirection |
| **JSON storage** | Simple, human-readable, no DB needed | Not suitable for large-scale usage |
| **Follow-up reminder** | Encourages comprehensive research | Adds to answer length |

---

## Codebase Structure

### Directory Layout

```
notebooklm-skill/
├── scripts/                    # All Python code
│   ├── __init__.py             # Auto-setup on import
│   ├── run.py                  # Universal wrapper (ALWAYS use this)
│   ├── ask_question.py         # Main query interface
│   ├── notebook_manager.py     # Library CRUD operations
│   ├── auth_manager.py         # Google authentication
│   ├── browser_session.py      # Low-level browser utils (unused)
│   ├── cleanup_manager.py      # Data cleanup
│   └── setup_environment.py    # Venv setup
├── references/                 # Extended docs
│   ├── api_reference.md        # Complete API docs
│   ├── usage_patterns.md       # Best practices
│   └── troubleshooting.md      # Common issues
├── images/                     # Screenshots
│   └── example_notebookchat.png
├── data/                       # Runtime data (GITIGNORED!)
│   ├── library.json            # Notebook metadata
│   ├── auth_info.json          # Auth status
│   └── browser_state/          # Browser cookies/session
├── .venv/                      # Virtual environment (GITIGNORED!)
├── README.md                   # User guide
├── SKILL.md                    # Claude Code instructions
├── UPDATES.md                  # Project status report
├── CLAUDE.md                   # This file
├── requirements.txt            # Python dependencies
├── .gitignore                  # Protects sensitive data
└── LICENSE                     # MIT License
```

### File Responsibilities

#### Core Scripts

**`run.py` (100 lines)** - Universal Wrapper
- **Purpose**: Ensures all scripts run with correct venv
- **Functions**:
  - `ensure_venv()`: Creates venv if missing, calls setup_environment.py
  - `get_venv_python()`: Returns venv Python path (cross-platform)
  - `main()`: Parses script name, validates, executes with venv Python
- **Usage**: `python scripts/run.py <script_name> [args]`
- **Critical**: ALWAYS use this, never call scripts directly

**`ask_question.py` (247 lines)** - Query Interface
- **Purpose**: Ask questions to NotebookLM notebooks
- **Key Components**:
  - `ask_notebooklm()`: Main query function
  - `QUERY_INPUT_SELECTORS`: List of textarea selectors (fallback system)
  - `RESPONSE_SELECTORS`: List of response element selectors
  - `FOLLOW_UP_REMINDER`: Appended to every answer to prompt more questions
- **Flow**:
  1. Check authentication
  2. Launch browser with persistent context
  3. Navigate to notebook
  4. Type question with 50ms delay (human-like)
  5. Poll for stable response (3 consecutive identical reads)
  6. Return answer + reminder
- **Error Handling**: Returns None on failure, prints errors
- **Dependencies**: auth_manager, notebook_manager, browser_session (StealthUtils unused)

**`notebook_manager.py` (410 lines)** - Library Management
- **Purpose**: CRUD operations for notebook library
- **Class**: `NotebookLibrary`
- **Key Methods**:
  - `add_notebook()`: Add with metadata (name, desc, topics, use_cases, tags)
  - `remove_notebook()`: Delete and manage active notebook
  - `list_notebooks()`: Return all notebooks
  - `search_notebooks()`: Query by keywords in all fields
  - `select_notebook()`: Set active notebook
  - `get_active_notebook()`: Return currently active
  - `increment_use_count()`: Track usage statistics
  - `get_stats()`: Library analytics
- **Storage**: `data/library.json` (auto-created)
- **ID Generation**: `name.lower().replace(' ', '-')`

**`auth_manager.py` (352 lines)** - Authentication
- **Purpose**: Google authentication via interactive browser
- **Class**: `AuthManager`
- **Key Methods**:
  - `setup_auth()`: Interactive login (browser MUST be visible)
  - `is_authenticated()`: Check if auth exists
  - `validate_auth()`: Test auth by navigating to NotebookLM
  - `clear_auth()`: Remove browser state
- **Storage**: `data/browser_state/` (browser profile, state.json)
- **Critical**: Authentication requires visible browser (no headless)

**`browser_session.py` (309 lines)** - Browser Utils
- **Purpose**: Low-level browser automation utilities
- **Classes**:
  - `StealthUtils`: Human-like typing, mouse movement (unused in current implementation)
  - `BrowserSession`: Persistent chat sessions (unused - skill is stateless)
- **Status**: Available but not actively used (MCP server uses these)
- **Future**: Could be used for session-based queries

**`cleanup_manager.py` (302 lines)** - Data Management
- **Purpose**: Clean up skill data with safety checks
- **Functions**:
  - `preview_cleanup()`: Show what would be deleted
  - `cleanup()`: Actually delete (requires --confirm)
  - `cleanup_preserving_library()`: Keep library.json, delete rest
- **Safety**: Preview mode by default, never deletes .venv

**`setup_environment.py` (201 lines)** - Environment Setup
- **Purpose**: Create venv, install dependencies, install Chromium
- **Flow**:
  1. Create .venv with venv module
  2. Upgrade pip
  3. Install requirements.txt
  4. Install Chromium via patchright
- **Cross-Platform**: Handles Windows vs Unix paths
- **Called By**: run.py on first use

**`__init__.py` (81 lines)** - Auto-Setup
- **Purpose**: Ensure venv on package import
- **Behavior**: Calls setup_environment.py if .venv missing
- **Use Case**: Importing scripts as module triggers setup

#### Configuration Files

**`requirements.txt`**
```
patchright==1.55.2      # Browser automation (Playwright fork with stealth)
python-dotenv==1.0.0    # Environment variable management
```

**`.env` (Optional, User-Created)**
```env
HEADLESS=false           # Browser visibility (default: true)
SHOW_BROWSER=false       # Show browser for debugging
STEALTH_ENABLED=true     # Human-like behavior
TYPING_WPM_MIN=160       # Typing speed range
TYPING_WPM_MAX=240
DEFAULT_NOTEBOOK_ID=     # Default notebook for queries
```

**`.gitignore` (Critical)**
- Protects: `data/`, `.venv/`, `.env`, auth files, logs
- **WHY**: Contains Google credentials, personal notebook library
- **NEVER**: Commit data/ or .venv/ contents

#### Data Files (Runtime, Gitignored)

**`data/library.json`**
```json
{
  "notebooks": {
    "notebook-id": {
      "id": "notebook-id",
      "url": "https://notebooklm.google.com/notebook/...",
      "name": "Display Name",
      "description": "What this notebook contains",
      "topics": ["topic1", "topic2"],
      "content_types": ["pdf", "markdown"],
      "use_cases": ["when to use this"],
      "tags": ["custom", "tags"],
      "created_at": "2025-01-01T00:00:00",
      "updated_at": "2025-01-01T00:00:00",
      "use_count": 5,
      "last_used": "2025-01-01T00:00:00"
    }
  },
  "active_notebook_id": "notebook-id",
  "updated_at": "2025-01-01T00:00:00"
}
```

**`data/auth_info.json`**
```json
{
  "authenticated": true,
  "auth_date": "2025-01-01T00:00:00",
  "last_validated": "2025-01-01T00:00:00"
}
```

**`data/browser_state/`**
- `state.json`: Browser cookies, local storage
- `browser_profile/`: Chromium profile data (~100MB)

---

## Development Workflows

### Adding New Features

#### 1. Adding a New Script

```python
#!/usr/bin/env python3
"""
Brief description of what this script does
"""

import argparse
import sys
from pathlib import Path

# Add parent directory to path (standard pattern)
sys.path.insert(0, str(Path(__file__).parent))

# Import other scripts
from auth_manager import AuthManager
from notebook_manager import NotebookLibrary

def main():
    parser = argparse.ArgumentParser(description='Your script')
    parser.add_argument('--example', help='Example argument')
    args = parser.parse_args()

    # Your logic here

    return 0  # or 1 for error

if __name__ == "__main__":
    sys.exit(main())
```

**Conventions**:
- Shebang: `#!/usr/bin/env python3`
- Docstring at top
- Import path manipulation for local imports
- argparse for CLI
- Return 0 for success, 1 for error
- Always use `if __name__ == "__main__"`

**Integration**:
1. Add to `scripts/`
2. Update `run.py` help text
3. Document in `references/api_reference.md`
4. Add usage pattern to `references/usage_patterns.md`
5. Update SKILL.md if Claude should use it

#### 2. Adding New Functionality to Existing Scripts

**Example**: Adding export to notebook_manager.py

```python
# In NotebookLibrary class:

def export_library(self, format: str = 'json') -> str:
    """
    Export library to different formats

    Args:
        format: Export format ('json', 'csv', 'markdown')

    Returns:
        Exported data as string
    """
    if format == 'json':
        return json.dumps(self.notebooks, indent=2)
    elif format == 'csv':
        # Implementation...
        pass
    elif format == 'markdown':
        # Implementation...
        pass
    else:
        raise ValueError(f"Unsupported format: {format}")

# In main() function, add subcommand:
export_parser = subparsers.add_parser('export', help='Export library')
export_parser.add_argument('--format', default='json',
                          choices=['json', 'csv', 'markdown'])

# In command handler:
elif args.command == 'export':
    exported = library.export_library(args.format)
    print(exported)
```

**Conventions**:
- Type hints for all parameters
- Comprehensive docstrings
- Raise ValueError for invalid inputs
- Print user-friendly output
- Add argparse subcommand

#### 3. Updating Browser Selectors

NotebookLM UI changes frequently. Update selectors in `ask_question.py`:

```python
# Current selectors (line 35-44)
QUERY_INPUT_SELECTORS = [
    "textarea.query-box-input",  # Primary
    'textarea[aria-label="Feld für Anfragen"]',  # Fallback
    # Add new selector here
    "textarea.new-selector-class",
]

RESPONSE_SELECTORS = [
    ".to-user-container .message-text-content",  # Primary
    "[data-message-author='bot']",
    "[data-message-author='assistant']",
    # Add new selector here
    ".new-response-selector",
]
```

**Process**:
1. Open NotebookLM in browser DevTools
2. Find new selector for query input or response
3. Add to BEGINNING of list if it's more reliable
4. Add to END if it's a fallback
5. Test with `--show-browser` flag
6. Update troubleshooting.md with findings

### Testing Changes

#### Manual Testing Checklist

```bash
# 1. Test environment setup
cd /path/to/notebooklm-skill
rm -rf .venv data/  # Fresh start
python scripts/run.py auth_manager.py status
# Expected: Creates .venv, installs deps, reports "Not authenticated"

# 2. Test authentication
python scripts/run.py auth_manager.py setup
# Expected: Opens browser, prompts for Google login
# Action: Log in manually
# Expected: "✅ Authentication successful"

# 3. Test notebook management
python scripts/run.py notebook_manager.py add \
  --url "https://notebooklm.google.com/notebook/test" \
  --name "Test Notebook" \
  --description "Test description" \
  --topics "test,example"
# Expected: "✅ Added notebook: Test Notebook (test-notebook)"

python scripts/run.py notebook_manager.py list
# Expected: Shows added notebook with metadata

# 4. Test query
python scripts/run.py ask_question.py \
  --question "What is this notebook about?" \
  --notebook-id test-notebook \
  --show-browser
# Expected: Opens browser, types question, returns answer

# 5. Test cleanup
python scripts/run.py cleanup_manager.py
# Expected: Shows preview of what would be deleted

python scripts/run.py cleanup_manager.py --confirm --preserve-library
# Expected: Deletes browser state, keeps library.json
```

#### Automated Testing (Future)

**TODO**: Set up pytest framework
```python
# tests/test_notebook_manager.py
import pytest
from scripts.notebook_manager import NotebookLibrary

def test_add_notebook(tmp_path):
    """Test adding a notebook to library"""
    # Mock library file in tmp_path
    library = NotebookLibrary()

    notebook = library.add_notebook(
        url="https://example.com",
        name="Test",
        description="Test desc",
        topics=["test"]
    )

    assert notebook['id'] == 'test'
    assert notebook['name'] == 'Test'
    assert notebook['use_count'] == 0

# Run with: pytest tests/
```

---

## Key Conventions

### Python Style

- **PEP 8**: Follow Python style guide
- **Type Hints**: Use where helpful, but not required everywhere
- **Docstrings**: Google style for functions/classes
- **Imports**: Standard library → Third-party → Local
- **Line Length**: ~80-100 chars (not strict)

### Naming Conventions

```python
# Files: lowercase_with_underscores.py
# Classes: PascalCase
# Functions: snake_case
# Constants: UPPER_CASE
# Private: _leading_underscore

# Examples:
class NotebookLibrary:          # Class
    def add_notebook(self):     # Public method
        pass

    def _save_library(self):    # Private method
        pass

QUERY_INPUT_SELECTORS = []      # Constant
notebook_id = "example"         # Variable
```

### Error Handling

```python
# Pattern 1: Return None on failure (for library use)
def ask_notebooklm(question: str, notebook_url: str) -> str:
    try:
        # ... logic ...
        return answer
    except Exception as e:
        print(f"❌ Error: {e}")
        return None

# Pattern 2: Raise exception (for validation)
def add_notebook(self, url: str, name: str) -> Dict:
    if not url.startswith('https://notebooklm.google.com'):
        raise ValueError("Invalid NotebookLM URL")
    # ... logic ...

# Pattern 3: Exit with code (for CLI scripts)
def main():
    if error:
        print("❌ Error occurred")
        return 1  # Error code
    return 0  # Success
```

### Print Statements

Use emoji prefixes for user-friendly output:
- ✅ Success: `print("✅ Operation successful")`
- ❌ Error: `print("❌ Error occurred")`
- ⚠️ Warning: `print("⚠️ Warning: something to note")`
- 💬 Info: `print("💬 Asking question...")`
- 📚 Library: `print("📚 Loaded library")`
- 🔧 Setup: `print("🔧 Setting up...")`
- ⏳ Waiting: `print("⏳ Waiting for response...")`

### File Paths

```python
# Always use pathlib.Path for cross-platform compatibility
from pathlib import Path

# Get skill directory (from any script)
skill_dir = Path(__file__).parent.parent

# Build paths
data_dir = skill_dir / "data"
library_file = data_dir / "library.json"

# Create directories
data_dir.mkdir(parents=True, exist_ok=True)

# Read/write files
with open(library_file, 'r') as f:
    data = json.load(f)
```

### Cross-Platform Support

```python
# Virtual environment Python path
if os.name == 'nt':  # Windows
    venv_python = venv_dir / "Scripts" / "python.exe"
else:  # Unix/Linux/Mac
    venv_python = venv_dir / "bin" / "python"

# Use Path for all file operations (handles separators automatically)
config_file = Path.home() / ".config" / "app" / "config.json"
```

---

## Common Tasks

### Task 1: Update NotebookLM Selectors (UI Changed)

**Symptom**: Queries fail with "Could not find query input"

**Process**:
1. Open NotebookLM in browser with DevTools (F12)
2. Navigate to a notebook
3. Inspect the query textarea element
4. Note the selector (class, aria-label, data attribute)
5. Update `ask_question.py`:
   ```python
   QUERY_INPUT_SELECTORS = [
       "textarea.new-selector",  # Add new primary
       "textarea.query-box-input",  # Keep old as fallback
       # ... existing selectors
   ]
   ```
6. Test with visible browser:
   ```bash
   python scripts/run.py ask_question.py \
     --question "Test" \
     --notebook-url "..." \
     --show-browser
   ```
7. Update `references/troubleshooting.md` with findings
8. Commit with message: "Update selectors for NotebookLM UI changes"

### Task 2: Add New Metadata Field to Notebooks

**Example**: Add "author" field

**Changes Required**:

1. **notebook_manager.py**: Update `add_notebook()`
   ```python
   def add_notebook(
       self,
       url: str,
       name: str,
       description: str,
       topics: List[str],
       author: Optional[str] = None,  # New field
       # ... other fields
   ) -> Dict[str, Any]:
       notebook = {
           'id': notebook_id,
           'url': url,
           'name': name,
           'author': author,  # Add to dict
           # ... other fields
       }
   ```

2. **notebook_manager.py**: Update `update_notebook()`
   ```python
   def update_notebook(
       self,
       notebook_id: str,
       author: Optional[str] = None,  # New parameter
       # ... other parameters
   ):
       if author is not None:
           notebook['author'] = author
   ```

3. **notebook_manager.py**: Update CLI
   ```python
   add_parser.add_argument('--author', help='Notebook author')

   # In main():
   notebook = library.add_notebook(
       url=args.url,
       name=args.name,
       author=args.author,  # Pass to function
       # ...
   )
   ```

4. **Update docs**: Add to API reference, usage patterns

5. **Test**: Add notebook with new field, verify in library.json

### Task 3: Add Logging System

**Goal**: Replace print statements with proper logging

**Implementation**:

1. Create `scripts/logger.py`:
   ```python
   import logging
   from pathlib import Path

   def setup_logger(name: str, level: str = 'INFO') -> logging.Logger:
       """Set up logger with file and console handlers"""
       logger = logging.getLogger(name)
       logger.setLevel(getattr(logging, level.upper()))

       # File handler
       skill_dir = Path(__file__).parent.parent
       log_dir = skill_dir / "data" / "logs"
       log_dir.mkdir(parents=True, exist_ok=True)

       fh = logging.FileHandler(log_dir / f"{name}.log")
       fh.setLevel(logging.DEBUG)

       # Console handler
       ch = logging.StreamHandler()
       ch.setLevel(getattr(logging, level.upper()))

       # Formatter
       formatter = logging.Formatter(
           '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
       )
       fh.setFormatter(formatter)
       ch.setFormatter(formatter)

       logger.addHandler(fh)
       logger.addHandler(ch)

       return logger
   ```

2. Update scripts to use logger:
   ```python
   from logger import setup_logger

   logger = setup_logger('ask_question', level='INFO')

   # Replace print statements:
   # print("✅ Got answer!") becomes:
   logger.info("Got answer!")

   # print("❌ Error: ...") becomes:
   logger.error(f"Error: {e}", exc_info=True)
   ```

3. Add CLI flags for log level:
   ```python
   parser.add_argument('--log-level', default='INFO',
                      choices=['DEBUG', 'INFO', 'WARNING', 'ERROR'])
   ```

4. Update .gitignore to exclude logs:
   ```
   data/logs/
   *.log
   ```

### Task 4: Add Unit Tests

**Setup**:
```bash
# Install pytest
source .venv/bin/activate
pip install pytest pytest-cov

# Create test directory
mkdir tests
touch tests/__init__.py
```

**Example Test File** (`tests/test_notebook_manager.py`):
```python
import pytest
import json
import tempfile
from pathlib import Path
from scripts.notebook_manager import NotebookLibrary

@pytest.fixture
def temp_library(tmp_path, monkeypatch):
    """Create temporary library for testing"""
    # Mock data directory to tmp_path
    monkeypatch.setattr(
        'scripts.notebook_manager.Path',
        lambda *args: tmp_path if 'data' in args else Path(*args)
    )
    return NotebookLibrary()

def test_add_notebook(temp_library):
    """Test adding a notebook"""
    notebook = temp_library.add_notebook(
        url="https://notebooklm.google.com/notebook/test",
        name="Test Notebook",
        description="Test description",
        topics=["test", "example"]
    )

    assert notebook['id'] == 'test-notebook'
    assert notebook['name'] == 'Test Notebook'
    assert len(notebook['topics']) == 2
    assert notebook['use_count'] == 0

def test_search_notebooks(temp_library):
    """Test searching notebooks"""
    # Add test notebooks
    temp_library.add_notebook(
        url="https://example.com/1",
        name="Python Docs",
        description="Python documentation",
        topics=["python", "programming"]
    )
    temp_library.add_notebook(
        url="https://example.com/2",
        name="JavaScript Docs",
        description="JS documentation",
        topics=["javascript", "programming"]
    )

    # Search by topic
    results = temp_library.search_notebooks("python")
    assert len(results) == 1
    assert results[0]['name'] == 'Python Docs'

    # Search by common topic
    results = temp_library.search_notebooks("programming")
    assert len(results) == 2

def test_duplicate_notebook(temp_library):
    """Test adding duplicate notebook raises error"""
    temp_library.add_notebook(
        url="https://example.com",
        name="Test",
        description="Desc",
        topics=["test"]
    )

    with pytest.raises(ValueError, match="already exists"):
        temp_library.add_notebook(
            url="https://example.com",
            name="Test",
            description="Desc",
            topics=["test"]
        )
```

**Run Tests**:
```bash
# Run all tests
pytest tests/

# Run with coverage
pytest --cov=scripts tests/

# Run specific test
pytest tests/test_notebook_manager.py::test_add_notebook

# Verbose output
pytest -v tests/
```

---

## Testing Strategy

### Current State
- **No formal tests**: Manual testing only
- **Validation**: Real-world usage testing
- **Documentation**: Comprehensive troubleshooting guide

### Recommended Testing Approach

#### Unit Tests (High Priority)
- **Target**: Individual functions in isolation
- **Tools**: pytest, pytest-mock
- **Coverage Goals**:
  - `notebook_manager.py`: 80%+ (pure Python, no browser)
  - `auth_manager.py`: 60%+ (mock file operations)
  - `cleanup_manager.py`: 70%+ (mock file system)

#### Integration Tests (Medium Priority)
- **Target**: Multi-component workflows
- **Challenges**: Requires browser, Google auth, NotebookLM access
- **Approach**: Mock browser responses
- **Tools**: pytest, patchright mock

#### End-to-End Tests (Low Priority)
- **Target**: Full workflow with real browser
- **Challenges**: Requires real Google account, NotebookLM notebook
- **Approach**: Dedicated test account, test notebook
- **Frequency**: Pre-release only

### Test Structure

```
tests/
├── __init__.py
├── conftest.py                 # Shared fixtures
├── test_notebook_manager.py    # Unit tests for library
├── test_auth_manager.py        # Unit tests for auth
├── test_cleanup_manager.py     # Unit tests for cleanup
├── integration/
│   ├── __init__.py
│   ├── test_query_flow.py      # Mock browser tests
│   └── test_library_flow.py    # Multi-step workflows
└── e2e/
    ├── __init__.py
    └── test_real_query.py       # Real browser tests (slow)
```

---

## Debugging Guide

### Debug Flags

```bash
# Show browser (see what's happening)
python scripts/run.py ask_question.py \
  --question "..." \
  --show-browser

# Enable stealth logging (if implemented)
export DEBUG=true
python scripts/run.py ask_question.py --question "..."

# Python debug mode
python -m pdb scripts/ask_question.py --question "..."
```

### Common Issues

#### Issue: "Module not found" errors

**Cause**: Script not run through run.py wrapper
**Fix**: Always use `python scripts/run.py <script>`

#### Issue: "Not authenticated" after successful login

**Cause**: Browser state not saved
**Debug**:
```bash
# Check if browser state exists
ls -la data/browser_state/

# Check auth info
cat data/auth_info.json

# Re-authenticate
python scripts/run.py auth_manager.py setup
```

#### Issue: Query hangs, never returns answer

**Cause**: Selector change or loading issue
**Debug**:
```bash
# Run with visible browser
python scripts/run.py ask_question.py \
  --question "Test" \
  --notebook-url "..." \
  --show-browser

# Watch browser behavior
# - Does it type the question?
# - Does it submit?
# - Does response appear?
# - Check DevTools for selector
```

#### Issue: "Timeout waiting for answer"

**Causes**:
1. NotebookLM is slow (processing large documents)
2. Selector changed (can't find response)
3. Network issue

**Debug**:
```python
# In ask_question.py, add debug logging:
print(f"Polling for answer... {time.time()}")
for selector in RESPONSE_SELECTORS:
    elements = page.query_selector_all(selector)
    print(f"  Selector '{selector}': {len(elements)} elements")
    if elements:
        print(f"  Text: {elements[-1].inner_text()[:100]}")
```

### Browser Automation Debugging

```python
# In ask_question.py, add debugging:

# Take screenshot
page.screenshot(path="debug_screenshot.png")

# Print page content
print(page.content())

# Log all network requests
page.on("request", lambda req: print(f"→ {req.url}"))
page.on("response", lambda res: print(f"← {res.url} {res.status}"))

# Wait for selector with verbose error
try:
    element = page.wait_for_selector(
        "textarea.query-box-input",
        timeout=10000,
        state="visible"
    )
except Exception as e:
    print(f"Failed to find selector: {e}")
    print("Available textareas:")
    textareas = page.query_selector_all("textarea")
    for ta in textareas:
        print(f"  - {ta.get_attribute('class')}")
        print(f"    aria-label: {ta.get_attribute('aria-label')}")
```

---

## Git Workflow

### Branch Strategy

- **Main Branch**: Not specified (use default from clone)
- **Feature Branches**: `claude/<description>-<session-id>`
- **Critical**: Branch MUST start with `claude/` and end with session ID
- **Example**: `claude/document-repo-status-01EtFp9nCiYckEdjqYpWGhtJ`

### Commit Message Conventions

```bash
# Format: <type>: <description>

# Types:
# - feat: New feature
# - fix: Bug fix
# - docs: Documentation changes
# - refactor: Code restructuring
# - test: Adding tests
# - chore: Maintenance

# Examples:
git commit -m "feat: Add logging system with file output"
git commit -m "fix: Update NotebookLM selectors for UI changes"
git commit -m "docs: Add testing guide to CLAUDE.md"
git commit -m "refactor: Extract selector constants to config file"
git commit -m "test: Add unit tests for notebook_manager"
git commit -m "chore: Update dependencies to latest versions"
```

### Git Commands

```bash
# Check current branch
git branch --show-current

# Create feature branch
git checkout -b claude/my-feature-<session-id>

# Stage changes
git add scripts/notebook_manager.py
git add references/api_reference.md

# Commit
git commit -m "feat: Add export functionality to notebook manager"

# Push to remote (CRITICAL: use -u for first push)
git push -u origin claude/my-feature-<session-id>

# Subsequent pushes
git push
```

### Pre-Commit Checklist

Before committing:
- [ ] Run manual tests (see Testing Changes section)
- [ ] Update documentation if API changed
- [ ] Check .gitignore protects new sensitive files
- [ ] Verify no `data/` or `.venv/` content staged
- [ ] Check code follows conventions
- [ ] Add comments for complex logic

### Git Ignore Verification

```bash
# Check what would be committed
git status

# Should NEVER see:
# - data/
# - .venv/
# - .env
# - *.pyc
# - __pycache__/

# If you see these, check .gitignore!
```

---

## AI Assistant Guidelines

### When Working With This Codebase

#### DO:
1. **Always use run.py**: Never call scripts directly
   ```bash
   # ✅ Correct
   python scripts/run.py ask_question.py --question "..."

   # ❌ Wrong
   python scripts/ask_question.py --question "..."
   ```

2. **Read existing code first**: Before suggesting changes
3. **Maintain simplicity**: This skill's advantage is simplicity vs MCP server
4. **Update all docs**: README, SKILL.md, references, CLAUDE.md
5. **Test manually**: Run through manual test checklist
6. **Preserve isolation**: Keep everything in skill directory
7. **Follow conventions**: Use emoji prints, pathlib, error patterns

#### DON'T:
1. **Don't add global dependencies**: Everything must be in requirements.txt
2. **Don't break stateless design**: This is intentional, not a bug
3. **Don't make it complex**: Simple is the goal
4. **Don't ignore cross-platform**: Test on Windows + Unix
5. **Don't commit sensitive data**: Check .gitignore before commits
6. **Don't bypass run.py**: It's critical for venv management
7. **Don't assume browser selectors are stable**: They change frequently

### Responding to User Requests

#### "Add feature X"
1. Check if it aligns with "simple skill" philosophy
2. Consider if it belongs in MCP server instead
3. Propose implementation approach
4. Discuss trade-offs
5. If approved, implement with tests + docs

#### "Fix bug Y"
1. Reproduce the bug
2. Check if it's NotebookLM UI change (common)
3. Identify root cause
4. Propose fix
5. Test manually
6. Update troubleshooting docs

#### "Why doesn't X work?"
1. Check UPDATES.md for known limitations
2. Check troubleshooting.md for common issues
3. Review relevant code section
4. Provide explanation with code references
5. Suggest workarounds if available

#### "How do I do X?"
1. Check if it's documented in README or references
2. Provide code example
3. Explain the why, not just how
4. Reference relevant files with line numbers
5. Consider adding to usage_patterns.md

### Code Review Checklist

When reviewing or generating code:
- [ ] Type hints used appropriately
- [ ] Docstrings present and accurate
- [ ] Error handling follows patterns
- [ ] Cross-platform compatible (Path, os.name checks)
- [ ] User-friendly output (emoji prefixes)
- [ ] No hardcoded paths
- [ ] No credentials in code
- [ ] Follows existing code style
- [ ] Documented in API reference
- [ ] Added to SKILL.md if Claude should use it

### Understanding the Follow-Up Mechanism

**Critical Concept**: The skill is stateless, so Claude must ask comprehensive questions.

**How it works**:
1. Every answer includes: `FOLLOW_UP_REMINDER`
2. Claude sees: "Is that ALL you need to know?"
3. Claude should analyze if answer is complete
4. If gaps exist, ask another question with full context
5. Repeat until complete
6. Then synthesize all answers for user

**AI Assistant Role**:
- Recognize follow-up prompts
- Analyze answer completeness
- Formulate comprehensive follow-up questions
- Include context in each question (stateless!)
- Synthesize multiple answers before responding to user

---

## Quick Command Reference

```bash
# Authentication
python scripts/run.py auth_manager.py setup    # First-time login
python scripts/run.py auth_manager.py status   # Check auth status
python scripts/run.py auth_manager.py reauth   # Re-authenticate
python scripts/run.py auth_manager.py clear    # Remove auth

# Library Management
python scripts/run.py notebook_manager.py list
python scripts/run.py notebook_manager.py add \
  --url "..." --name "..." --description "..." --topics "..."
python scripts/run.py notebook_manager.py search --query "keyword"
python scripts/run.py notebook_manager.py activate --id notebook-id
python scripts/run.py notebook_manager.py remove --id notebook-id
python scripts/run.py notebook_manager.py stats

# Querying
python scripts/run.py ask_question.py --question "..."
python scripts/run.py ask_question.py --question "..." --notebook-id id
python scripts/run.py ask_question.py --question "..." --notebook-url "..."
python scripts/run.py ask_question.py --question "..." --show-browser

# Data Management
python scripts/run.py cleanup_manager.py                    # Preview
python scripts/run.py cleanup_manager.py --confirm          # Execute
python scripts/run.py cleanup_manager.py --preserve-library # Keep library

# Environment
python scripts/setup_environment.py  # Manual setup (rarely needed)
```

---

## Appendix: File Dependency Graph

```
run.py (entry point)
  └─ setup_environment.py (if .venv missing)
      └─ Creates .venv
      └─ Installs requirements.txt
      └─ Installs Chromium

ask_question.py
  ├─ auth_manager.py (check auth, get browser state)
  ├─ notebook_manager.py (resolve notebook ID to URL)
  └─ browser_session.py (StealthUtils - currently unused)

notebook_manager.py
  └─ Standalone (no internal dependencies)

auth_manager.py
  └─ Standalone (uses patchright)

cleanup_manager.py
  └─ Standalone (file operations only)

browser_session.py
  └─ Standalone (not actively used)

__init__.py
  └─ setup_environment.py (auto-setup)
```

---

## Version History

- **v1.0** (2025-11-17): Initial production release
  - Full core functionality
  - Comprehensive documentation
  - Manual testing verified
  - No formal tests yet

---

**End of AI Assistant Guide**

*For user documentation, see README.md*
*For project status, see UPDATES.md*
*For skill instructions, see SKILL.md*
*For API details, see references/api_reference.md*
