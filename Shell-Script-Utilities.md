When a totolo package is installed using pip like `pip install totolo`, the following shell scripts are made available.
The following python packages are required: 
`pip install pandas openpyxl xlwt xlsxwriter`.

## A helpful reminder

```
$ to-help
Theme Ontology  https://www.themeontology.org
python-totolo   https://github.com/theme-ontology/python-totolo

To learn more about python usage, follow the github link.

The following commands are provided:
  to-mergelist        (not installed)
  to-mergefiles       (not installed)
  to-help             (not installed)
Use "command -h" to find out more about each.

Happy Theming!
MO\PS
```

## A helpful reminder

```
$ to-makelist -h
usage: to-makelist [-h] [-t] [-s] [-r] [-d] [-a] path_ontology path_changes names [names ...]

Create an excel sheet with some of the theme data from the ontology. If neither -t or -s are given, selects themes to include.

positional arguments:
  path_ontology      Path to the ontology.
  path_changes       Path to the Excel sheet file that will be written.
  names              object names or patterns

options:
  -h, --help         show this help message and exit
  -t, --themes       select themes
  -s, --stories      select stories
  -r, --regex        names are regex patterns
  -d, --descendants  also include children/descendants of selected objects
  -a, --ancestors    also include parents/ancestors of selected objects

This utility is provided as a command line script. Example: "to-makelist ./ontology/notes". mydata.xlsx -d theme1 theme2
```
