# ApplyTrack

[![CI](https://github.com/nickmori05/applytrack/actions/workflows/tests.yml/badge.svg)](https://github.com/nickmori05/applytrack/actions/workflows/tests.yml)

ApplyTrack is a command-line tool for tracking job applications and the dates
you need to follow up on them. Applications are kept in a local SQLite database,
so there is no account, server, or network access involved. It uses only the
Python standard library.

- Record applications with their submission and follow-up dates.
- See what needs a follow-up today, filter by status, and search company, role,
  and note text.
- Keep a dated history of each application's status changes, and undo a change
  made by mistake.
- Keep dated notes on each application, such as who you spoke to and what comes
  next, and correct or remove them later.
- Summarize your search: statuses, response and interview rates, and how long
  employers take to respond, for any date range and by company or month.
- Correct details, archive applications you no longer want to see, or delete mistakes.
- Export to CSV for a spreadsheet, and import from one.
- Back up everything, including history, notes, and archive dates, to a JSON
  file, and restore it into a new database.
- Find open applications that have gone quiet, with no status change or note for
  a number of days.

## Quick start

Requires Python 3.10 or later and nothing else.

```sh
git clone https://github.com/nickmori05/applytrack.git
cd applytrack
python3 applytrack.py add "Example Company" "Software Engineer" --applied-on 2026-09-01 --follow-up 2026-09-16
python3 applytrack.py update 1 --status interviewing
python3 applytrack.py list
python3 applytrack.py list --due
```

The company is fictional; use your own applications and follow-up dates, and the
ID printed by `add`. Run `python3 applytrack.py --help`, or `--help` after any
command, for every option. `python3 -m applytrack` works the same way.

## Usage

### Adding applications

```sh
python3 applytrack.py add "Example Company" "Engineer"
python3 applytrack.py add "Example Company" "Engineer" --applied-on 2026-09-01 --follow-up 2026-09-15
python3 applytrack.py add "Example Company" "Engineer" --follow-up-in 14
```

The submission date defaults to today and can be any valid `YYYY-MM-DD` date up
to today. A follow-up date can be any valid date on or after the submission date,
including the same day, so an application sent earlier with a follow-up before
today needs its `--applied-on`. Company and role are trimmed and cannot be blank.
Invalid input is rejected without saving anything.

`--follow-up-in DAYS` sets the follow-up that many days from today instead of on
a date you type, and prints the date it saved, for example
`Added application #2. Follow up on 2026-09-15.` It counts from today even with an
earlier `--applied-on`, so the follow-up is never before the submission date. `0`
means today, the largest value is 3650, and it cannot be combined with
`--follow-up`. The date is saved as an ordinary follow-up date and does not move
later.

All dates use the computer's local calendar date. A follow-up represents a day,
not a reminder at a particular time.

### Listing and searching

```sh
python3 applytrack.py list
python3 applytrack.py list --due
python3 applytrack.py list --status interviewing
python3 applytrack.py list --search "backend"
python3 applytrack.py list --search "sam"
python3 applytrack.py list --search "backend" --search "remote"
python3 applytrack.py list --search "backend" --exclude "contract"
```

`list` shows the newest application first. `--due` shows follow-ups due today or
earlier, oldest first, leaving out `rejected` and `withdrawn` applications. An
`offer` can still have a follow-up, such as a response deadline.

Statuses are `applied`, `interviewing`, `offer`, `rejected`, and `withdrawn`.

`--search` finds literal text anywhere in a company name, role, or any of an
application's notes, so you can find an application by the recruiter's name or a
detail you wrote down. It ignores case, including Unicode case differences
(`STRASSE` matches `Straße`), but not accents (`Montreal` does not match
`Montréal`). `%`, `_`, quotes, and backslashes are ordinary text, not patterns, and
a blank search is rejected.

Give `--search` more than once to find applications that contain every term, in
any order. Each term can match on its own, in the company, the role, or any note,
so `--search backend --search remote` finds a backend role whose notes mention
working remotely. A phrase with spaces in one `--search` is still matched as
written.

`--exclude` leaves out applications whose company, role, or notes contain the
text, compared the same way as `--search`. Give it more than once to leave out
applications containing any of the terms. It works with or without `--search`
and wins when both match, so `--search backend --exclude contract` drops a
backend role whose notes say it is a contract.

`list --search` shows each matching note's date and the line that matched below
its application, so you can see why it was found. With several terms, a note is
shown if it contains any of them, around the first one it contains:

```text
#1  Example Company — Software Engineer
    interviewing | Applied: 2026-09-01 | Follow up: 2026-09-15
    Note 2026-09-03: Recruiter call with Sam; take-home due Friday.
```

A line longer than 100 characters is shortened around the match, with `…` where
it was cut. Use `notes ID` to read the full notes.

`--due`, `--status`, `--search`, and `--exclude` can be combined, and like the
other filters, they look only at active applications unless `--archived` is given.
Company, role, and note text is shown with control characters escaped, so stored
text cannot rewrite the terminal.

### Updating

```sh
python3 applytrack.py update 1 --status interviewing
python3 applytrack.py update 1 --follow-up 2026-09-23
python3 applytrack.py update 1 --follow-up-in 7
python3 applytrack.py update 1 --clear-follow-up
python3 applytrack.py update 1 --company "Example Labs" --role "Backend Engineer"
python3 applytrack.py update 1 --applied-on 2026-08-28
python3 applytrack.py update 1 --status offer --changed-on 2026-09-30
```

Any of these options can be combined. They follow the same rules as `add`, and if
any requested change is invalid, the whole update is rejected. The ID never changes.
A new `--follow-up` is checked against the submission date, saved or given in the
same command. Moving `--applied-on` past the saved follow-up is rejected unless the
same command also gives a new `--follow-up`, `--follow-up-in`, or `--clear-follow-up`.
`--follow-up-in DAYS` works as it does for `add`, counting from today and printing
the new date, so `update 1 --status interviewing --follow-up-in 7` records the
change and schedules the next check-in together. Only one of `--follow-up`,
`--follow-up-in`, and `--clear-follow-up` can be given.

### Status history

```sh
python3 applytrack.py update 1 --status interviewing --changed-on 2026-09-12
python3 applytrack.py history 1
```

```text
#1  Example Company — Software Engineer
    2026-09-01  applied
    2026-09-12  interviewing
    2026-09-30  offer
```

Every `update --status` that changes the status adds a dated entry to the
application's history; setting the status it already has adds nothing. The date
is today unless `--changed-on` gives the day the change really happened, such as
the day an interview invitation arrived. It cannot be in the future, before the
submission date, or before the last recorded change, so the history always reads
in order and ends with the current status. For the same reason, `--applied-on`
cannot move the submission date after the first recorded change. Changes made on
the same day are kept in the order they were entered.

The history starts with the submission date. Applications saved before history
was kept, or imported with a status other than `applied`, show that status with
the date `unknown` until it next changes. A saved status that is not the last
change entered is shown the same way, and `check` reports it. Archiving does
not change the history, and deleting an application deletes its history.

### Undoing a status change

```sh
python3 applytrack.py undo-status 1
python3 applytrack.py update 1 --status rejected --changed-on 2026-09-22
```

```text
Removed the change to rejected on 2026-09-20; application #1 is interviewing again.
```

`undo-status` removes the latest entry in an application's history and puts back
the status it replaced, so a status set by mistake, or with the wrong
`--changed-on`, can be corrected: undo it, then record it again with `update`.
Running it again removes the entry before that, back to the submission. Only the
status and its history change; dates, names, notes, and archiving stay as they
are. It is not confirmed first, since `update --status` can always record the
change again.

Each change records the status it replaced, including a status from an import.
Changes recorded before this was kept, or restored from a backup, fall back on the
entry before them, so every change but an application's first can still be
undone; undoing that first one is refused, because the status before it is not
known. Undoing is also refused when the current status was not set by a recorded
change, such as one from an import.

### Notes

```sh
python3 applytrack.py note 1 "Recruiter call with Sam; take-home due Friday." --on 2026-09-03
python3 applytrack.py note 1 "Sent the take-home."
python3 applytrack.py notes 1
```

```text
#1  Example Company — Software Engineer
    1  2026-09-03  Recruiter call with Sam; take-home due Friday.
    2  2026-09-05  Sent the take-home.
```

`note` adds a note to an application, dated today unless `--on` gives the day it
is about. The date cannot be in the future but can be before the submission date,
for example a conversation with a referrer. The text is trimmed and cannot be blank.
`notes` shows an application's notes oldest first, with notes from the same day in
the order they were added, each with its number. A note spanning several lines
keeps its line breaks, and control characters are escaped as in `list`.

```sh
python3 applytrack.py edit-note 1 1 --text "Recruiter call with Sam Lee; take-home due Friday."
python3 applytrack.py edit-note 1 2 --on 2026-09-04
python3 applytrack.py delete-note 1 2
```

`edit-note ID NUMBER` corrects a note's text, its date, or both, using the number
`notes` shows. The new values follow the same rules as `note`, and an invalid edit
changes nothing. Notes stay in date order, so a new date can move a note; `edit-note`
says when it does, with the note's new number. Numbers belong to one application
and are not stored, so they are the same after a backup is restored, but they can
change when another note is added, moved, or deleted. Run `notes` again before
editing if you are unsure.

`delete-note ID NUMBER` shows the note and asks for confirmation like `delete`:
only `y` or `yes` deletes it, and `--yes` skips the question. Later notes move up
one number. If the number refers to a different note by the time you answer,
because another command changed the notes in between, nothing is deleted.

Archived applications can have notes added, edited, and shown. Deleting an
application deletes its notes.

### Summary statistics

```sh
python3 applytrack.py stats
python3 applytrack.py stats --since 2026-09-01
python3 applytrack.py stats --since 2026-09-01 --until 2026-09-30
```

```text
Applications: 4 (1 archived)
    applied       1
    interviewing  0
    offer         1
    rejected      1
    withdrawn     1
Responses: 2 of 4 (50%)
Interviews: 1 of 4 (25%)
Days to first response: median 12, fastest 3, slowest 21 (from 2 responses)
```

`stats` counts every application, archived ones included, since archiving tidies
lists but does not change what happened. `--since` and `--until` count only
applications submitted on or after and on or before a date; both days are
included, and they can be combined to look at one week or month. The range picks
applications by submission date only: a response that arrived after `--until`
still counts, so an earlier period is not made to look quieter than it was. A
`--since` after `--until` is an error.

An application has a response once it reaches `interviewing`, `offer`, or
`rejected`, and an interview once it reaches `interviewing` or `offer`. These come
from its status history, so one that was interviewed and later rejected or
withdrawn still counts as interviewed, while one withdrawn before any response
does not count as a response. Rates are out of all counted applications, so recent
applications that have not had time for a reply lower them.

Days to first response run from the submission date to the first response in the
history. Responses whose date is `unknown`, from before history was kept or from
an import, count toward the response rate but not the timing, and the summary says
how many were left out. The line is omitted when there are no responses.

`--by company` or `--by month` adds a table after the summary, with each group's
applications, responses, interviews, and median days to a first response:

```sh
python3 applytrack.py stats --by company
python3 applytrack.py stats --by month --since 2026-08-01
```

```text
Company          Applications  Responses  Interviews  Median days
Example Labs                2   2 (100%)     1 (50%)          9.5
Example Company             1   1 (100%)    1 (100%)           15
Other Co                    1     0 (0%)      0 (0%)            -
```

Company names that differ only in case are one company, shown as most recently
entered, and companies with the most applications come first. Months are the
submission month, oldest first, so you can see whether replies are getting faster
or a change to your résumé made a difference. The groups add up to the summary
above them and follow `--since` and `--until`. Archived applications are included
as in the summary. `-` means no response in that group has a recorded date. Names
longer than 30 characters are shortened with `…`.

### Archiving and deleting

```sh
python3 applytrack.py archive 1
python3 applytrack.py list --archived
python3 applytrack.py restore 1
python3 applytrack.py delete 1
python3 applytrack.py delete 1 --yes
```

Archiving hides an application from `list`, `list --due`, and `export` and keeps
its status and dates. `--archived` shows or exports only archived applications,
with the date each was archived, and combines with the other filters. Archived
applications can still be updated or deleted by ID. Archiving one that is already
archived, or restoring one that is not, is an error and changes nothing.

`delete` shows the application and asks for confirmation. Only `y` or `yes`
deletes it; any other answer, or no input, leaves it saved and exits with status 1.
`--yes` skips the question for scripts. Deletion is permanent, so run `backup`
first if you may want the record back, and prefer archiving or the `rejected` and
`withdrawn` statuses for applications that simply ended. A deleted application's
ID is never given to another application.

### Quiet applications

```sh
python3 applytrack.py quiet
python3 applytrack.py quiet --days 7
```

```text
#1  Example Company — Software Engineer
    applied | Quiet for 34 days, since 2026-10-01 (submitted) | Follow up: not set
#2  Example Labs — Backend Engineer
    interviewing | Quiet for 19 days, since 2026-10-16 (became interviewing) | Follow up: 2026-11-02
```

`quiet` shows the applications that have gone silent, so you can chase them or
mark them `rejected` or `withdrawn`. An application's last activity is the latest
of its submission date, its last status change, and its last note, and `quiet`
lists those whose last activity is at least `--days` days ago (default 14, from 0
to 3650), quietest first. If several kinds of activity fall on that day, a status
change is named before a note, and a note before the submission.

Only applications still waiting on an outcome are shown: `applied`,
`interviewing`, and `offer`, not `rejected`, `withdrawn`, or archived ones. A
follow-up date does not hide an application, since a planned follow-up is not
news, but it is shown so you can see which quiet applications already have one.
A note dated before the submission does not count as later activity, and an
imported status with no recorded date counts from the submission.

### Exporting to CSV

```sh
python3 applytrack.py export > applications.csv
python3 applytrack.py export --due --status interviewing > interview-follow-ups.csv
python3 applytrack.py export --archived > archived.csv
```

`export` takes the same filters as `list`, uses the same order, and writes to
standard output; errors go to stderr. `export --search` and `--exclude` also look
at notes, though the notes themselves are not exported. The columns
are `id`, `company`, `role`, `status`, `applied_on`, and `follow_up_on`. A missing
follow-up is an empty cell, and an empty export still has its header. Company and
role text that a spreadsheet would treat as a formula, such as text starting with
`=`, `+`, `-`, or `@`, is written with a leading apostrophe; the stored value is
unchanged. CSV files are ignored by Git.

### Importing from CSV

```sh
python3 applytrack.py import --dry-run applications.csv
python3 applytrack.py import applications.csv
```

The header row must include `company` and `role`. `status`, `applied_on`, and
`follow_up_on` are optional, in any order, and header names ignore case and
surrounding spaces. An `id` column is ignored, so a file from `export` can be
imported directly; imported rows receive new IDs. Any other column is rejected so
a misspelled header is not silently dropped.

Blank cells use the same defaults as `add`, and values follow the same rules,
including a follow-up no earlier than the row's submission date. If any row is
invalid, nothing is imported and the error names the row as numbered in a
spreadsheet (the header is row 1). `--dry-run` runs every check and reports
how many applications would be added without saving them.

Rows matching a saved application's company, role, and submission date exactly,
including an archived one, are skipped and counted, so importing the same file
twice does not create copies. Matching rows within one file are all imported,
since two applications to the same role on the same day can be intentional.

Files are read as UTF-8, with or without the byte order mark some spreadsheet
programs add. Use `-` as the file name to read standard input. The apostrophe that
`export` adds to formula-like text is removed again.

### Backing up and restoring

```sh
python3 applytrack.py backup applytrack-backup.json
python3 applytrack.py --database .local/restored.sqlite3 restore-backup --dry-run applytrack-backup.json
python3 applytrack.py --database .local/restored.sqlite3 restore-backup applytrack-backup.json
```

`backup` saves every application, active and archived, with its ID, dates,
status history, and notes, to a JSON file. Unlike `export`, it takes no filters
and loses nothing, so it is the way to keep a copy or move to another computer.
The file is written next to its final name and then moved into place, so an
interrupted backup never leaves a partial file, and on macOS and Linux it is
readable only by you. An existing file is not replaced unless you pass `--force`.
Use `-` as the file name to write to standard output. JSON files are ignored by Git.

`restore-backup` loads a backup into a database with no applications, keeping
every ID, so `history`, `notes`, `update`, and the other commands work on the same
numbers as before. It never merges with or overwrites saved applications: restore
into a new file with `--database`, or move the old database aside first. The whole
file is checked before anything is saved, with the same rules as the other
commands: valid statuses and `YYYY-MM-DD` dates, non-blank text, and a status
history in date order that starts no earlier than the submission date. If any
value is invalid, nothing is restored and the error names the application by its
position in the file. Dates after today are accepted, since the backup may come
from a computer whose calendar was already on the next day. A follow-up before the
submission date is also accepted, since earlier versions allowed one. `--dry-run`
runs every check, including that the database is empty, without saving. Use `-` to
read standard input.

A backup also records the highest ID ever given out, so IDs deleted before the
backup are not given to new applications after a restore. Files from a newer
version of ApplyTrack are rejected rather than partly read. The format is
indented UTF-8 JSON:

```json
{
  "format": "applytrack-backup",
  "version": 1,
  "last_id": 1,
  "applications": [
    {
      "id": 1,
      "company": "Example Company",
      "role": "Software Engineer",
      "status": "interviewing",
      "applied_on": "2026-09-01",
      "follow_up_on": null,
      "archived_on": null,
      "status_history": [{"status": "interviewing", "changed_on": "2026-09-12"}],
      "notes": [{"noted_on": "2026-09-03", "body": "Recruiter call with Sam."}]
    }
  ]
}
```

### Checking the database

```sh
python3 applytrack.py check
```

```text
Schema version 1.
Applications: 4. Status changes: 2. Notes: 3.
No problems found.
```

`check` reads the database and reports inconsistencies the other commands
cannot create. It names a blank company, role, or note, a status outside the
five, a date that is not a real `YYYY-MM-DD` day, a status change dated before
the application's submission or before a change that was entered earlier, a
status change that repeats the status entered immediately before it, a saved
status that is not the last status change entered for that application, and a
status change or note whose application is gone. It also runs SQLite's
integrity check, which reports a broken constraint or a damaged file. Nothing
is written. `check` exits with status 1 when it finds a problem, and the report
goes to standard output.

A follow-up saved before it had to fall on or after the submission date is not
reported, and neither is a status that has no history: that is how an import,
or a database from before history was kept, looks. Dates after today are not
reported either, since a backup from another computer may contain them. Going
back to an earlier status is not reported when another status was entered in
between. `update` does not record a status the application already has, so a
second entry of that same status is a problem. When history does exist and does
not end with the saved status, `history` shows that status as `unknown`, just
as it does for an import; `check` names that case.

## Data

The default database is `.local/applications.sqlite3` at the top of the checkout,
whichever directory the command is run from; `.local/` is ignored by Git. Use
`--database` for a separate one, for example to experiment or to restore a backup:

```sh
python3 applytrack.py --database .local/demo.sqlite3 add "Example Company" "Engineer"
```

Databases created by earlier versions are upgraded automatically the first time
they are opened, keeping every application and its ID. The status history and
notes start empty, so a status set before the upgrade shows the date `unknown`.
Each upgrade step runs in a single transaction, so if one fails the database is
left as it was and the error is shown. Upgrading needs write access to the
database file. SQLite records the highest saved ID during the upgrade; an ID above
that, deleted before upgrading, can still be used once more.

Earlier versions allowed a follow-up date before the submission date. Applications
saved that way are kept as they are and still appear in `list --due`, and their
status, company, and role can be updated as usual. The rule applies the next time
either date is changed, so fix one with `update ID --follow-up DATE`,
`--clear-follow-up`, or an `--applied-on` no later than the follow-up.

The database records a schema version. Opening one written by a newer
ApplyTrack stops without changing it, and says to update ApplyTrack; an older
database is still upgraded as described above, then marked with the version
this ApplyTrack knows. `check` prints the version. It is SQLite's own
`user_version`, so it is not one of the tables.

## Design

```text
applytrack.py         thin entry point for running from a checkout
applytrack/
  validation.py       statuses and the date and text rules shared by every command
  storage.py          SQLite schema, automatic upgrades, and record operations
  history.py          dated status changes and the timeline shown by history
  notes.py            dated notes: numbering, edits, deletion, and matching for --search
  stats.py            the status, response, and timing summary shown by stats, and
                      its breakdown by company or month
  csv_io.py           CSV export and import
  backup.py           JSON backups of the whole database, and restoring them
  backup_check.py     reading a backup and checking every value before a restore
  activity.py         last activity dates and the quiet applications shown by quiet
  cli.py              argument parsing, terminal output, and exit codes
  __main__.py         python3 -m applytrack
tests/                unittest suite, one file per area
```

- **SQLite:** durable local storage without running a server. One table holds
  applications, and two more hold their status changes and notes. A shared or web
  version would need a different storage and access design.
- **Schema version:** `connect` marks the database with the schema it understands
  and refuses to open one written by a newer ApplyTrack, without changing it.
  `check` reports rows that the other commands could not have saved, including
  a history that does not end with the saved status and a status entered twice
  in a row.
- **Storage is separate from the interface:** `storage` and `csv_io` raise
  `ValueError` for invalid input and never print. `cli` turns errors into an
  `Error: ...` message on stderr with exit status 1.
- **Validate, then write once:** every value in a command or import is checked
  before anything is saved, and each write runs in a transaction, so a rejected
  command leaves the database unchanged.
- **Parameterized SQL:** user-entered values are always data, including
  punctuation in names.
- **Calendar dates as ISO text:** follow-ups are days, and validated `YYYY-MM-DD`
  strings sort correctly in SQL.
- **IDs are never reused:** the table uses `AUTOINCREMENT`, so an ID always refers
  to the same application, even after it is deleted.
- **History is written with the status:** `update` takes the write lock, checks
  the new dates against the recorded history, and saves the status and its history
  entry, including the status it replaced, in one transaction. `delete` removes the application, its history, and its
  notes in one transaction, so neither table depends on SQLite foreign keys being
  enabled. A note is saved only if its application exists.
- **Backups restore only into an empty database:** a restore checks the whole
  file first, then inserts every application with its ID, history, and notes in
  one transaction and raises the ID counter to the backup's highest ID. Refusing
  a non-empty database avoids having to decide how two sets of IDs should merge.
- **Archiving is separate from status:** an `archived_on` date hides an
  application without changing its status, so restoring it brings back exactly
  what was saved.

## Development

Run the test suite from the top of the checkout:

```sh
python3 -m unittest discover -s tests -v
```

Linting uses [Ruff](https://docs.astral.sh/ruff/), configured in `pyproject.toml`.
Install it, for example in a virtual environment, and run `ruff check .`.

The tests use temporary databases and cover persistence across connections,
due-date boundaries, validation and rejected changes, search of names, roles, and
notes, CSV quoting and round trips, imports, deletion prompts, archiving, status
history, notes and their numbering, edits, and deletion, summary statistics with
date ranges and breakdowns by company and month, JSON backup round trips and
rejected backups, follow-up dates checked against submission dates, ID reuse,
upgrading databases from earlier versions, including failed upgrades, and the
inconsistencies `check` reports. GitHub Actions runs the tests on Python 3.10 and
3.14 and `ruff check` for pushes to `main` and for pull requests.

## Limitations

- One local database per checkout. There is no synchronization between devices,
  no notifications, and no web interface.
- Importing does not merge rows into existing applications; it only adds or skips.
  A backup can be restored only into an empty database, not merged into one.
- Deleted applications cannot be restored unless they are in a backup taken
  before deleting them. CSV exports do not record whether an application is
  archived, its status history, or its notes; use `backup` for those.
- Backups are not scheduled or encrypted. Run `backup` yourself, and keep the
  file somewhere private, since it holds every note.
- Status history records days, not times, and only changes made with `update`.
  Only the latest change can be removed, with `undo-status`; an earlier one is
  corrected by undoing back to it. Backups do not keep the status each change
  replaced.
- Notes are plain text with a date. Editing or deleting a note keeps no copy of
  the earlier text, so run `backup` first if you may want it back.
- `--search` matches literal text, not word stems or spelling variants, and
  several terms all have to match; there is no "either" search. It does not look
  at statuses or dates, which have their own filters. It reads every note on each
  search, which is fast for a personal job search but has no full-text index.
- `stats` timing covers only responses recorded with a date. The breakdown has no
  per-role grouping, and companies are matched by exact name apart from case, so
  `Example Labs` and `Example Labs Inc.` are separate rows. Output is for reading,
  not a machine-readable format.
- ApplyTrack is meant to be run from a checkout and is not published as a package.
  The default database location assumes a checkout, so pass `--database` if you
  install it with `pip`.
- `quiet` judges activity only by what you record: an email you did not write
  down as a note does not count. It counts calendar days, with no weekday or
  business-day counting, and it is a list you run, not a reminder.
