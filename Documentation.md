### [printc(int color, char *output, ...)]()
**Action:** prints [output]() colored by [color]() to the console. If output includes format specifiers (subsequences beginning with **%**), the additional arguments following output are formatted and inserted in the resulting string replacing their respective specifiers. \
**Return:** None \
**Arguments:** 
* output => [char *]() the output to print
* color => [int]() The color to use for printing, the colors supported are [GREY](), [YELLOW](), [RED](), [GREEN](), [BLUE](), [WHITE]()
