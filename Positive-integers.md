ICE only supports positive integers. This means no negative numbers, no decimals, and no fractions. The most directly affected operation by this is division. Division will always return a truncated answer, meaning that anything after the decimal point (and the decimal point itself) is simply omitted (truncated). For example:

| Expression | Returns | Explanation                 |
|------------|---------|-----------------------------|
| `10/3`       | 3       | `10/3 ≈ 3.33`, truncated = 3  |
| `84/52`      | 1       | `84/52 ≈ 1.62`, truncated = 1 |
| `8/3`        | 2       | `8/3 ≈ 2.67`, truncated = 2   |
| `7/12`       | 0       | `7/12 ≈ 0.58`, truncated = 0  |

If you try to compile a program that includes a decimal point or a fraction, you will get a `This token/function is not implemented (yet)` error. Due to ICE only having positive integers, the negative sign works differently than it does normally. It works by taking 16777216 (`2^24`) and subtracting the number after the negative sign.

| Expression   | Returns  | Explanation                     |
|--------------|----------|---------------------------------|
| -85          | 16777131 | `16777216 − 85 = 16777131`      |
| −9000000     | 7777216  | `16777216 − 9000000 = 7777216`  |
| `−(2 ∗ 8)`   | 16777200 | `16777216 − (2 ∗ 8) = 16777200` |

**Note: Remember that there is a different key for a negative sign than the key for a subtraction sign!**