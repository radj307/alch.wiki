# Commandline Syntax
  Each argument is assigned a type depending on its prefix.
  | Prefix | Type      | Description |
  | ------ | --------- | ----------- |
  | `--`   | Option    | These are parsed as full words, and can capture additional arguments. Ex: `--help` |
  | `-`    | Flag      | These are parsed as individual characters, and can be chained together using a single prefix. Ex: `-svq` = `-s`, `-v`, `-q`. Only the last flag in a chain can capture additional arguments. |
  |        | Parameter | Any argument that is not one of the above. Also includes negative numbers. |
  
  Example: `alch -sq root`  
  Expands: `alch -s -q root`  
  This will print a list of all ingredients with "root" in their name.   
Since the `-q` modifier was specified, all effects that don't have "root" in their name are hidden.

# Commandline Arguments
An option name followed by `[...]` means it accepts an optional capture parameter.  
An option name followed by `<...>` means it requires an additional capture parameter.  
| Argument(s)    | Type | Description |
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