Lists in ICE a very different to lists in TI-BASIC, mainly because of ICE's pointers. You can no longer store data directly into lists using `{1,2,3,4,5} → L1` and instead have to use the `Copy()` and/or `CopyData()` commands to load data into lists. `CopyData()` allows you to copy data from one place to another (hence the name), and when used with lists can be used to emulate TI-BASIC list syntax. The syntax for `CopyData()` is: 

```
CopyData(DESTINATION,SIZE,DATA1,DATA2...) 
```

With DESTINATION being a memory address, and SIZE being the size in bytes for each entry, all other arguments are the data that is to be copied into the destination. Using this to store `{1,2,3,4,5}` into L1 would look like this:

```
CopyData(L1,3,1,2,3,4,5
```

This has one small detail you'll need to understand. The second argument in the example above, 3, says that each entry will be copied as a 3-byte number. The size of each entry in a list is very important to how you will access data from a list. There are many different ways to access data from a list, but these are the main 5:

* `L1(X)`
* `{L1+X}`
* `***{L1+X}`
* `**{L1+X}`
* `*{L1+X}`

The first three work exactly the same way and are just different ways of typing it out, they access the Xth byte, the Xth+1 byte, and the Xth+2 byte, and return them as a single number. This means that if your list has 3-byte entries in it and you want to access one of those 3-byte entries, you want to use a multiple of 3 in your command. So let's say you previously used the example command, `CopyData(L1,3,1,2,3,4,5)`, accessing your list after this would look like:

| TI-BASIC syntax | ICE syntax 1 | ICE syntax 2 | Result            |
|-----------------|--------------|--------------|-------------------|
| `L1(0)`         | `{L1+0}`     | `***{L1+0}`  | **All** return 1. |
| `L1(3)`         | `{L1+3}`     | `***{L1+3}`  | **All** return 2. |
| `L1(6)`         | `{L1+6}`     | `***{L1+6}`  | **All** return 3. |
| `L1(9)`         | `{L1+9}`     | `***{L1+9}`  | **All** return 4. |
| `L1(12)`        | `{L1+12}`    | `***{L1+12}` | **All** return 5. |