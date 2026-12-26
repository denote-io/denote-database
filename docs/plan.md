# Plan for the first version of Database

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Database: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Frontmatter database with query blocks. A note joins the index only when the
plugin reads it inside a command.

Commands:
1. index the open notes.
2. index the notes linked from the current note: resolve wikilinks and
   Markdown links to `.md` targets (as written, with `.md`, relative to the
   note's folder, relative to the vault root); failed reads are skipped and
   counted; at most 200 notes per run.
3. update the query blocks of the current note: for each fenced `query`
   block, write the result right after it between `<!-- database:begin -->`
   and `<!-- database:end -->` as a Markdown table whose first column links to
   the note (setting `linkStyle`: wikilink or markdown); everything else stays
   byte for byte.
4. show the queries of the current note: same result in the sidebar, no write.
5. show the index: note count, fields with counts and sample values.
6. forget the index.

Query language, one clause per line, keywords case-insensitive:
`from "Projects/"` (path prefixes, comma separated), `where <expr>`,
`sort <field> [asc|desc], ...`, `fields a, b as "Label"`, `limit N`.
Expressions: `= != < <= > >=`, `contains` (substring or list membership),
`exists <field>`, `and`, `or`, `not`, parentheses; literals: quoted strings,
numbers, `true`, `false`, `null`, ISO dates compared as text, `today`.
Built-in fields: `file.path`, `file.name`, `file.folder`, `title`, `tags`.
Errors name the line and the token and appear in the managed region as a
blockquote and in the sidebar.

Frontmatter reader written in the plugin (YAML subset: scalars, quotes,
numbers, booleans, null, inline and block lists, one level of nested maps as
`parent.child`). Storage: records in 16 shards by path hash, each record at
most 2 KiB, at most 1,500 notes, inside the storage quotas, with a clear
message on a quota error.
Permissions: commands, sidebar, note-events, workspace-write.
Not yet possible: an index of the whole vault (no listing), live views that
update and render in place, editing a cell to change frontmatter.
