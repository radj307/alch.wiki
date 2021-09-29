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

# Commandline Flags
  - `-h`  
    Shows the help display.
  - `-l`  
    Lists all ingredients parsed from the registry file.
  - `-a`  
    Displays all information.
  - `-s`  
    Search mode. Any parameters not captured will be treated as strings to search for. Accepts both ingredient names & effect names.
  - `-e`  
    Exact modifier. Will only show results that match the given search string, but is not case sensitive.
  - `-q`  
    Quiet modifier. Only prints what you searched for, does not show all effects for ingredients.
  - `-v`  
    Verbose modifier. Shows effect keywords.
  - `-b`  
    Build mode. Any parameters not captured will be treated as ingredient names to combine into a potion.
  - `-c`  
    Enable usage of additional colors when outputting to the terminal.
  - `-R`  
    Reverse order. Prints output in reverse-alphabetical order.
  - `-i`  
    Receive an ingredient list from STDIN and attempt to build a potion with it. Implies `-b`, you do not need to include it.  
    Ex: `cat <file> | alch -i`
  - `-E`  
    Export modifier. Prints output in the file format used by the registry, which can be read in again using `-C`.  
    Ex: `alch -E >> <file>`
  - `-S`  
    Smart search mode. Implies `-s`, you do not need to include it. Only prints ingredients that have multiple matches from the given search strings.  
    ***Requires at least 2 search parameters.***

# Commandline Options  
  - `--help`  
    Same as `-h`, shows the help display.
  - `--load` `<filename>`  
    Overrides the default registry file name.
  - `--validate`  
    Prints debug information about which files are being loaded, whether they are valid, and where they are located.
  - `--color` `<color-string>`  
    Changes the color of the ingredient name text. Currently only accepts color names via a string, ex. `red`, `blue`, `yellow`
  - `--precision` `<unsigned int>`  
    Changes the decimal precision when outputting float values.
  - `--ini` `<setting>:<value>`  
    Change a value in the INI, 
  - `--ini-reset`  
    Generates a new INI file with default values.
  - `--ini-load` `<filename>`  
    Override the default INI filename and load a different one instead.