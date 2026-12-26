# Repository Guidelines

## Project Structure & Module Organization

This is a Python 3.12 CLI package using a `src` layout. The implementation and Click entry point live in `src/time_entry/__init__.py`; keep pure allocation and file-I/O logic separate from the asynchronous Playwright automation in that module. Tests are in `test/test_time_entry.py`. User instructions live in `README.org`, while `docs/time-entry.md` records Workday selectors, SPA behavior, and the browser-automation roadmap. Packaging and dependencies are defined in `pyproject.toml`; lint and formatting policy is in `ruff.toml`.

## Build, Test, and Development Commands

- `uv tool install -e .` installs the `time-entry` command from the working tree.
- `uv run time-entry --help` exercises the local CLI without a separate install.
- `uv run pytest` runs the complete non-browser test suite.
- `uv run pytest -k allocation` runs a focused subset by test-name expression.
- `ruff check .` runs the repository's configured lint checks.
- `ruff format .` formats Python code.
- `time-entry install-browser` installs the Chromium revision matching Playwright; use this instead of a system Playwright command.

## Coding Style & Naming Conventions

Use four spaces, double-quoted strings, and Ruff formatting. Follow standard Python naming: `snake_case` for functions and variables, `PascalCase` for dataclasses, and `UPPER_CASE` for constants. Keep Click command adapters thin and place reusable behavior in testable helpers. Preserve multi-variant Workday selectors and deliberate SPA settle waits unless verified against the live tenant.

## Testing Guidelines

Pytest discovers `test_*.py` files under `test/`; name individual tests `test_<behavior>`. Add regression tests for allocation, date handling, config/record I/O, output, and CLI wiring. Tests touching configuration or state must redirect XDG paths to `tmp_path` so they never write to a developer's real account. Browser flows require manual verification: run `get`, `diff`, `apply` as a dry run, then `apply --yes`, re-run `diff`, and invoke `submit --yes` only after checking the result.

## Commit & Pull Request Guidelines

Recent commits use short, imperative, sentence-case subjects such as `Improve first-run setup errors`. Keep each commit focused and explain non-obvious behavior in the body. Pull requests should summarize the change, list verification commands, and call out config/state migrations. For Workday UI changes, include sanitized selector evidence or screenshots and the tested tenant flow; never commit auth state, real project codes, or captured pages containing sensitive data.

<!-- BEGIN KATA (managed by `kata init --with-agents`) -->
Use kata for changes, not questions, explanations, or no-change reviews.

Before a change, search for an issue:

    kata search "<one or two distinctive words>" --agent

Search matches every word. Reuse an open issue or create one:

    kata create "<title>" --body "<what and why>" --idempotency-key <key> --agent

Use --priority, not p0-p4 or priority: labels.

Reuse look-alikes unless the work differs (--force-new).
Link related work with --related <ref> or its parent with --parent <ref>.

Claim before you work:

    kata claim <ref> --if-unowned --ttl 2h --agent

Renew before expiry by claiming again with --ttl, without --if-unowned.
When asked only to record something, create the issue and stop.

Comment only with findings a later reader needs. Use a quoted heredoc;
replies such as --reply c:<id> take --body-stdin too:

    kata comment <ref> --body-stdin --agent <<-'EOF'
	<finding>
	EOF

Correct your own comment with kata comment edit <ref> <comment-uid>. Keep
live status in work.attention_msg and an open PR's URL in work.pr_url:

    kata meta set <ref> work.attention_msg "<what remains>"
    kata meta set <ref> work.pr_url <url>

Before replacing the URL, clear work.pr_state. The tool with forge access
records open (including draft and queued PRs), merged, or closed.

A PR that is open and not merged is unfinished. If you stop before the work is
done, leave the issue open, update work.attention and work.attention_msg, and
run kata label add <ref> needs-review.

Close a done issue that has a PR with --pr <url>; otherwise --commit <sha> or
--test "<command>" is valid evidence.

Close verified work with a message of 40+ characters and evidence.
For work without a PR:

    kata close <ref> --done --message "<what changed and how you verified it>" --test "<command>" --agent

Run kata delete or kata purge only when the user asks for that exact action.

For subagents, inboxes, attention signals, scheduling, and relationship rules,
run kata quickstart.
<!-- END KATA -->
