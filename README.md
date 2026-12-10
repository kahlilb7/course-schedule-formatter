# Course Schedule Formatter

A Python program that takes messy course registration input, cleans it up, and prints a formatted schedule with a conflict check. I wrote it for my CS course to practice string handling and loops.

## Input

Type one course per line in this format, and type `DONE` when you're finished:

```
code|title|days|time|room
```

Example line (made-up course): `csc 101|intro to programming|mw|9:00am|room 204`

## What it cleans up

- **Course code:** `engl 331` becomes `ENGL 331`.
- **Title and room:** each word gets capitalized.
- **Days:** compressed codes expand to full names, so `MW` becomes Monday/Wednesday (T is Tuesday and R is Thursday).
- **Time:** `9:00am` becomes `9:00 AM`.

## What it prints

1. Every course, one field per line.
2. A count of the total courses.
3. A conflict report.
4. A fixed-width table that's ready to print, with the days shortened to Mon, Tue, and so on.

## How conflicts are found

It compares every pair of courses. If two courses share a day and have the same start time, it reports them. It only catches courses that start at the same time, not ones that overlap partway through, so that's something I'd improve.

## Run it

```
python course_schedule_formatter.py
```

## Ideas for next

- Check for overlapping times, not just identical start times.
- Add input validation so a bad line doesn't crash it.
- Break the logic into functions.
