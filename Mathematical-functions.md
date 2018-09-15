ICE supports a few of the math functions you can find in TI-OS (though a few have different syntax), they are:

| Function                  | Explanation                                         |
|---------------------------|-----------------------------------------------------|
| `not(EXP)`                | Returns the negation of EXP.                        |
| `remainder(EXP1,EXP2)`    | Returns the remainder when EXP1 is divided by EXP2. |
| `min(EXP1,EXP2)`          | Returns the smaller value of EXP1 and EXP2.         |
| `max(EXP1,EXP2)`          | Returns the larger value of EXP1 and EXP2.          |
| `mean(EXP1,EXP2)`         | Returns the mean (average) value of EXP1 and EXP2.  |
| `sqrt(EXP)`               | Returns the square root of EXP.                     |
| `sin(EXP)`                | Returns the sine root of EXP. Input EXP should be a value between 0 and 255 (split the circle into 256 equal sections) and will return a value between -255 and 255. |
| `cos(EXP)`                | Returns the cosine root of EXP. Input EXP should be a value between 0 and 255 (split the circle into 256 equal sections) and will return a value between -255 and 255. |

**Note: all results will be truncated!**