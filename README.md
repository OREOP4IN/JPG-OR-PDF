# JPG or PDF: reading file headers

Two short C experiments from January 2022, written while I was studying at Institut Teknologi Bandung. They look at the first bytes of a file, which is where a file shows its real type whatever its extension says.

| Program | What it does |
|---|---|
| `JPG OR PDF/main.c` | Prints the first line of a PDF, for example `%PDF-1.5` |
| `TEST/main.c` | Reads the first 14 bytes of a JPG and prints them in pairs as hex |

These are experiments, not a finished detector: neither program decides which type a file is. `TEST` also merges each pair of bytes into one value, so its output is not a plain hex dump.

## Build and run

```bash
cd "JPG OR PDF"
gcc main.c -o readpdf
./readpdf
```

```bash
cd TEST
gcc main.c -o readjpg
./readjpg
```

Run each program from its own folder, because the sample filenames are fixed in the code. On Linux, rename `Latihan 1.pdf` to `latihan 1.pdf` first.
