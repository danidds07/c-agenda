**English** | [Português](README.pt-BR.md)

# Contact Book in C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

**A terminal contact book in pure C**: add, list, edit, remove and search contacts, saved to a file.

A terminal application to add, list, edit, remove and search contacts, with data saved to a file. I built it to practice structs, file handling and code organization in C, with no external libraries, only stdio, stdlib and string from the standard library.

## Features

- Add a contact
- List saved contacts
- Edit an existing contact
- Remove a contact
- Search for a contact
- Persistent storage in a file (read and write with fopen/fread/fwrite)

## Tech stack

- C
- Standard library (stdio, stdlib, string)
- Structs to model contacts
- File handling for data persistence

## How to run

```
gcc agenda.c -o agenda
./agenda
```

## Project structure

```
c-agenda-system/
├── agenda.c
└── README.md
```

## Author

Daniel Augusto Silva
