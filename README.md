# ChapterBuilder

Book-specific files and chapter output for the Full Book Automation: Outline to Chapters n8n workflow.

## Per-book setup

Populate these files for the book you are currently working on before running the workflow:

| File | Contents |
|------|----------|
| `prose_style.md` | Prose style guide and sample passages |
| `forbidden_words.md` | Words and phrases the AI must not use |
| `character_sheet.md` | Full character list with descriptions and arcs |
| `worldbuilding.md` | World details, rules, locations, factions |
| `outline.md` | Full chapter-by-chapter outline |

## Output

- `chapters/<ChapterName>.md` — individual chapter files, created per run
- `draft.md` — accumulating full draft; each chapter is appended automatically

## Notes

- `draft.md` is read at the start of each loop iteration to give the AI context
  (the last ~2000 words of what has already been written)
- Reset `draft.md` to an empty file when starting a new book
- The workflow requires a `GITHUB_TOKEN` environment variable set in your n8n instance
