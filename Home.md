# Commandline Syntax
  There are 2 types of commandline option recognized by the utility:
  - Flags
    - Single-dash prefix `-`
    - Cannot capture other parameters.
    - Each character is parsed individually, ex. `-svq` will designate the `s`, `v`, and `q` flags.
  - Options
    - Double-dash prefix `--`
    - Some options "capture" the parameter after it, even if there is a space.
    - Alternatively, you can append an equals sign `=` to specify a value.

# Commandline Options
| Option(s)      | Type | Description |
| -------------- | ---- | ----------- |
| `-h` `--help`  | Mode | Prints the usage guide & built-in documentation, then exits. |
| `--validate`   | Mode | Prints the locations of the various required files & whether they exist or not, then exit. |
| `-l`           | Mode | Lists all ingredients in the `.ingredients` registry. |
| `-s`           | Mode | Searches for additional parameters one at a time, and prints all matches. |
| `-S`           | Mode | Smart-search mode, similar to search mode, but each parameter is applied as a filter to the results before printing them. Requires at least 2 inputs. |
| `-b`           | Mode | Show the resulting potion when combining up to 4 ingredients, defined by _(up to 4)_ additional ingredient names. |
| `-i`           | Mode | Build-from-file mode. Accepts a list of up to 4 ingredients piped to STDIN & shows the result of combining them. See the `-E` option for creating these files. |
| `-E`           | Modifier | Change the format of all output to use the registry format. This can be combined with pipe operators and the `-i` option. |
| `-a`           | Modifier | Shows all information. |
| `-e`           | Modifier | Only allows whole-word matches. |
| `-q`           | Modifier | Hides effects that weren't directly searched for. |
| `-v`           | Modifier | Verbose output. Shows keywords when printing effects. |
| `-R`           | Modifier | Reverse output. Prints all output in the reverse order it would normally use. |
| `-c`           | Option | Disables colorization of effect names based on keywords. |
| `--load-registry <path>` | Option | Override the default registry filepath. |
| `--load-ini <path>` | Option | Override the default INI filepath. |
| `--load-gameconfig <path>` | Option | Override the default gameconfig filepath. |
| `--reset-gameconfig` | Option | Creates the gameconfig file if it doesn't exist, otherwise resets it to default. |
| `--get [setting]` | Option | Get the value of [setting] in the gameconfig file, if it exists. If no setting name is provided, all settings are shown. |
| `--set <<setting>:<value>>` | Option | Set the value of <setting> in the gameconfig file. |