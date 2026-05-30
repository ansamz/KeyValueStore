# Key-Value Store

A hash table–based key-value store implemented in C. Built as a learning project to practice memory management, data structures, and systems programming fundamentals.

## Features

- **Hash Table Storage** — Store string key-value pairs in a dynamically sized hash table
- **Insert & Update** (`kv_put`) — Add new entries or update existing ones
- **Lookup** (`kv_get`) — Retrieve values by key
- **Delete** (`kv_delete`) — Remove entries by key
- **Collision Handling** — Linear probing to resolve hash collisions
- **Tombstone Deletion** — Correct deletion that preserves probe chains
- **Memory Safe** — All memory is managed manually with no leaks

## Project Structure

```
KeyValueStore/
├── inc/            # Header files (.h)
├── src/            # Source files (.c)
├── bin/            # Compiled binaries (git-ignored)
├── Makefile        # Build configuration
└── README.md
```

## Prerequisites

- **GCC** (or any C99-compatible compiler)
- **Make**
- **Valgrind** (optional, for memory leak checking)

```bash
# Ubuntu / Debian
sudo apt update
sudo apt install build-essential valgrind
```

## Building

```bash
make            # Build the project
make clean      # Remove compiled files
```

## Running

```bash
./bin/kv_store
```

## Memory Leak Checking

```bash
valgrind --leak-check=full ./bin/kv_store
```

## API Overview

| Function     | Description                              |
|------------- |------------------------------------------|
| `kv_put`     | Insert a new key-value pair or update an existing key |
| `kv_get`     | Look up a value by its key               |
| `kv_delete`  | Delete an entry by key (uses tombstones) |

## How It Works

### Hash Table

Keys are hashed to an index in a fixed-size array. Each slot stores a key-value pair (both heap-allocated strings).

### Linear Probing

When a hash collision occurs (two keys map to the same index), the table searches forward through consecutive slots until an empty one is found.

### Tombstone Deletion

Deleting an entry doesn't clear the slot entirely — it marks it as a **tombstone**. This preserves the probe chain so that lookups for keys inserted after the deleted one still work correctly. Tombstoned slots can be reused by future insertions.

## Learning Goals

- Dynamic memory allocation (`malloc`, `free`, `strdup`)
- Pointer manipulation and struct design
- Hash function implementation
- Collision resolution strategies
- Understanding why naive deletion breaks open addressing
- Writing clean, well-commented C code

## License

This project is for educational purposes.
