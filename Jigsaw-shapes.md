Jigsaw shapes are defined inline in the Sudoku input file.

The characterising character can be any digit, lowercase or uppercase letter. Case matters.

Strategy:
* check that each shape contains exactly `maxNumber` members
* after reading the distinct chars, sort them alphabetically
* store the sorted array of "shape objects" in the `parameters` structure
* use it to generate the "names" of the shapes. The names of the shapes should directly reflect the chosen chars in the Sudoku input file (in the `shapes` section)

## Sorting

use `qsort()`

compare function, safe:

    return (f > s) - (f < s); 

Example for sorting based on structure keys: http://stackoverflow.com/questions/1787996/c-library-function-to-do-sort