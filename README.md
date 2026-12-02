# cat-digest

This utility collects recent GitHub content (issues, pull requests, comments) for specified user(s), and optionally provides an LLM-generated summary of work for each user using the Google Gemini API.

> [!IMPORTANT]
> Use this code at your own risk. Individuals are responsible for ensuring the accuracy of all information included in reports and other communications.

## Getting started

# Installation
Install the latest version from TestPyPI:
```console
pip install --extra-index-url https://test.pypi.org/simple/ cat-digest
```
*or* clone manually:
```console
git clone https://github.com/AlexanderRichert-NOAA/cat-digest
cd cat-digest
python -m venv .venv
. .venv/bin/activate
pip install -e .
```

# Usage
First, set the following API keys as environment variables, or provided when prompted by `cat-digest`:

- `GITHUB_TOKEN`: Fine-grained token with read access for Issues, Pull requests,
  and Contents on the target repositories.
- `SMARTSHEET_ACCESS_TOKEN`: Smartsheet API token (only needed if querying Smartsheet reports).
- `GEMINI_API_KEY`: Google AI Studio key, needed only when generating LLM reports.
  Not available through NOAA Google Workspace.

Then run the `cat-digest` executable:
```sh
cat-digest
```

On first run, it offers to create your config (users and Smartsheet URLs) at `~/.config/cat-digest/config.yaml`. Results are saved under `catdigests/`.

## Configuration

Everything lives in `~/.config/cat-digest/config.yaml` (respects `XDG_CONFIG_HOME`); create it with `cat-digest --init-config`. `--init-config` creates a single user; for multiple users, edit the file by hand and add entries under `users:`:

```yaml
users:
  - name: Example Person
    email: example.person@noaa.gov
    github_user: example-user
  - name: Another Person
    email: another.person@noaa.gov
    github_user: another-user
smartsheet_report_urls:
  - https://app.smartsheetgov.com/sheets/AbC123
```

Smartsheet rows are matched to people by `Submitted By` name or a contact/email column. Rows without a recognized date or matching person are omitted.

## Options

| Option | Description |
|---|---|
| `--init-config` | Create the config interactively, then exit. |
| `--user NAME\|EMAIL\|GITHUB_USER` | Select a configured user (repeatable). Default: prompt, or all users without a terminal. |
| `--all-users` | Use every configured user without prompting. |
| `--[no-]smartsheet`, `--[no-]github` | Include or omit a source. |
| `--smartsheet-days N`, `--github-days N` | Lookback per source (default 30). |
| `--start-date`, `--end-date` | Inclusive `YYYY-MM-DD` range for both sources; use together. Overrides lookback days. |
| `--smartsheet-date-column TITLE` | Date column to use if auto-detection picks the wrong one. |
| `--output-dir DIR` | Where output is written (default `catdigests/`). Existing files and directories are never overwritten or deleted; a colliding run directory gets a `-2`, `-3`, … suffix. |
| `--[no-]llm` | Generate (or skip) per-person LLM reports. |
| `--llm-prompts-only` | Save LLM prompts without querying Gemini or requiring a Gemini API key or model selection. Cannot be combined with `--no-llm`. |
| `--print-llm-prompts` | Also print each saved LLM prompt to stdout, delimited by its filename. Cannot be combined with `--no-llm`. |
| `--llm-config FILE` | Use this LLM settings file instead of the defaults below. |
| `--model MODEL[/LEVEL]` | Gemini model and thinking level, e.g. `gemini-3.8-flash/low`. Required without a terminal. |
| `--summarize-from DIR\|FILE` | Generate missing LLM reports from an existing digest without re-collecting. Add `--start-date`/`--end-date` for digests that lack a period. |
| `--debug` | Show detailed requests and progress. Review the output for credentials before sharing. |

Example: `cat-digest --user person@example.com --smartsheet-days 14 --no-github`

## Output

Each run creates `CAT-Digest-YYYY-MM-DD-HH-MMZ/` (UTC) under the output directory, containing the raw digest `CAT-Digest-<timestamp>.txt` and one LLM report per person, e.g. `John-Smith.txt`; each report is also printed to stdout. The raw digest is saved first, so if the Gemini API fails you can finish later with `--summarize-from`.

Each LLM request also saves the system prompt followed by the person's raw input
as plain text in `John-Smith-llm-prompt.txt`, ready to copy and paste. The file
is saved before sending the request, even if the request fails; retries and later
runs use numbered filenames without overwriting earlier prompts. Model and
generation settings are available with `--debug`; API keys are not saved.
Prompt files contain the same potentially sensitive content sent to Gemini, so
handle them as you would the raw digest. No prompt file is created when LLM
generation is skipped.

Use `--llm-prompts-only` to save prompts without generating reports; it also works
with `--summarize-from` and creates prompts for selected people even if their
reports already exist. Existing prompt files are never overwritten. The model
setting and `--model` have no effect in this mode.
Add `--print-llm-prompts` to print the saved prompts to stdout for copying; it
works with both prompt-only and normal report generation. Prompts can contain
sensitive data, so use care when capturing or sharing stdout.

To customize, copy the packaged `llm.toml` (in the `cat_digest` package) to `~/.config/cat-digest/llm.toml` and keep only the keys you want to change (it overrides the packaged defaults key by key). You can change the prompt (`{name}`, `{start_date}`, `{end_date}` are substituted), default model, temperature, thinking levels, and hidden models (`exclude_models`, default `gemini-2.5-*`).

Raw content, including issue text, is sent to Google for summarization; use `--no-llm` to avoid this.

## Tests

```sh
pytest
```
