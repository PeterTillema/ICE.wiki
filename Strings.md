In ICE, you can store a string into any of the 10 string vars (Str0 through Str9) using the standard syntax: `"THIS IS A STRING" → Str1`. You also have the `length()`, `sub()`, and `+` commands that work similarly to how they would in TI-BASIC:

`length()` returns the length, in characters, of the string you give it: `length("ALPHABET")` returns 8, `"SOMETHING" → Str1:length(Str1)` returns 9.

`sub()` cuts out part of a string, puts it into temporary memory, and returns a pointer to it. Proper usage would be: `sub(STRING,OFFSET,SIZE)`. With STRING being either a string variable (Str0-Str9) or a string on it's own ("EXAMPLE"), OFFSET being the amount of characters to skip before beginning the cut, and SIZE being the length of the cut, in characters, starting from the offset. (If you wish to start cutting from the beginning of a string, you may use 0 as an offset). With the pointer, you can read the temporary memory and put it back into a string. Remember that all strings in memory are null-terminated (simply meaning that their end is signified by a 0 byte).

`+` concatenates two strings:

| Concatenation                   | Result                                      |
|---------------------------------|---------------------------------------------|
| `"SOME" + "BODY" → Str1`        | Str1 would then be "SOMEBODY".              |
| `"BODY" + "SOME" → Str3`        | Str3 would then be "BODYSOME".              |
| `Str1 + " ONCE TOLD ME" → Str0` | Str0 would then be "SOMEBODY ONCE TOLD ME". |