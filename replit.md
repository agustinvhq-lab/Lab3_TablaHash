# HashMap Lab (C)

## Project Overview
A C-based laboratory assignment implementing a HashMap (Hash Table) Abstract Data Type.

## Tech Stack
- **Language:** C (Standard C)
- **Compiler:** gcc
- **Debugger:** gdb

## Key Files
- `hashmap.h` — HashMap struct and function declarations
- `hashmap.c` — **Student implementation file** (DO NOT MODIFY — exercises for students)
- `main.c` — Word counter demo using the HashMap
- `test.c` — Automated test suite
- `test.sh` — Shell script to compile and run tests

## Building & Running

### Run the main demo:
```bash
gcc main.c hashmap.c -o main -lm && ./main
```

### Run the tests:
```bash
bash test.sh
```

## Functions to Implement (in hashmap.c)
1. `createMap(capacity)` — Initialize the HashMap
2. `insertMap(map, key, value)` — Insert with linear probing collision resolution
3. `searchMap(map, key)` — Lookup by key
4. `eraseMap(map, key)` — Soft-delete (sets key to NULL)
5. `firstMap(map)` / `nextMap(map)` — Iteration
6. `enlarge(map)` — Double capacity and rehash
