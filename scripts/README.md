# Scripts

One file per script, named `YYYY-MM-DD-short-name.ext`.

Each script starts with a header comment so it can be understood without opening the code:

```
# What it does:
# Input:
# Output:
# Requires:
# Related entry: (link to the prompt entry it supports, if any)
```

- List install commands in the header comment instead of committing lockfiles or vendored dependencies.
- Keep sample input and output small, and never commit generated media files.
- Add a row to the main [index](../README.md#index) for every script.
