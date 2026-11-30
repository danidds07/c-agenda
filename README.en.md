[Português](README.md) | **English**

# Appointment book in C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

Terminal appointment book in plain C. Built it to practice linked lists, pointers and files, using only the standard library (stdio, stdlib and string).

Each appointment has a date, a time and a description of up to 80 characters. The list is always sorted by date and time: every new appointment is inserted straight into its place.

## What it does

The menu has 10 options:

- add an appointment;
- remove by date or by a word in the description;
- list the appointments of a given date;
- search by word;
- change the date of an appointment found by word;
- change the text of an appointment by date and time;
- save the book to `agenda.txt` and load it back;
- quit, freeing all the list's memory.

Tech: C | linked list | malloc/free | text file (fprintf and fgets)

## How to run

```bash
gcc c-agenda-system/agenda.c -o agenda
./agenda
```

## Structure

```text
c-agenda-system/
`-- agenda.c    # about 450 lines
```

Made by [Daniel Augusto Silva](https://github.com/danidds07).
