Mailpit stores all email data in a SQLite database.

Mailpit stores both an email summary and the raw email (compressed with zstd) in the database, and has two storage options:

## Temporary storage (default)

Mailpit will by default create a temporary database to store its data. When the applications exits, the temporary database is deleted from disk.


## Persistent storage

Mailpit allows you to provide a path to a file for persistent database storage (`--db-file <file-path>`). This file will not get deleted when the application terminates, and restarting Mailpit with the same `--db-file` will reload previous stored messages.