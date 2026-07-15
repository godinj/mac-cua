# Agent Output Discipline

- Run dependency setup quietly: `uv sync --all-groups --quiet`.
- Run tests with concise output: `uv run pytest -q`.
- Never print screenshots, base64 image data, full accessibility trees, or raw MCP responses to the terminal.
- For a verbose `uv` or Python diagnostic, redirect both streams to a temporary log outside the repository, then inspect only the relevant lines:
  `uv run python <script> > /tmp/mac-cua-diagnostic.log 2>&1`
- Have diagnostics print a small structured summary (booleans, IDs, counts, and errors), not raw application state.
- If a command fails, report the exit status and the specific error needed to diagnose it rather than rerunning with verbose output by default.
