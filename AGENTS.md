# AGENTS.md — File-Remover

## What this is
A command-line C tool that scans a local folder, fetches a JSON list of allowed filenames from a remote URL, and deletes local files that are not present in the remote list.

## Stack
- C
- libcurl (HTTP fetch)
- jansson (JSON parsing)
- CMake/GLib-style CLI argument parsing

## Build
```bash
./build.sh   # runs cmake and make
```

## Run
```bash
./file_remover -f <folder-path> -u <json-url>
```

## Structure
- `src/main.c` — entry point and argument parsing
- `src/curl_list.c` / `.h` — fetch JSON list over HTTP
- `src/filelist.c` / `.h` — scan local folder
- `src/list_diff.c` / `.h` — compute diff between local and remote
- `src/remove_file.c` / `.h` — delete files
- `CMakeLists.txt` — build config

## Conventions
- No comments in code unless asked.
- Verify: `cmake . && make`