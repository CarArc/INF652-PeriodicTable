# Periodic Table Database

A freeCodeCamp Relational Database certification project.

## Files

- `periodic_table.sql` — PostgreSQL database dump containing elements, properties, and types tables
- `element.sh` — Bash script to query element information by atomic number, symbol, or name

## Usage

### Load the database
```bash
psql -U postgres < periodic_table.sql
```

### Query an element
```bash
./element.sh 1          # by atomic number
./element.sh H          # by symbol
./element.sh Hydrogen   # by name
```

### Example output
```
The element with atomic number 1 is Hydrogen (H). It's a nonmetal, with a mass of 1.008 amu. Hydrogen has a melting point of -259.1 celsius and a boiling point of -252.9 celsius.
```
