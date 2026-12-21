# rho help

```
rho help
rho --help
rho -h
```

Print the usage guide. The guide lists:

- `rho init`
- `rho build`
- `rho code [<prompt>]`
- `rho help`
- `rho` with no arguments (in a terminal: choose init/build/code/manage/help from a menu)
- A note that plugins and language environments are managed only from the interactive menu, and there is no `rho manage` command
- Examples: `rho build`, `rho`

Exit status is 0. Unknown commands print the same guide after an error and exit with status 1.
