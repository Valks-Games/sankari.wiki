### Project Specific
- Use `Logger.Log()` over `GD.Print()`

### Case Format
- Always use properties over fields *(because properties show up in VS CodeLens, as fields do not)*

```cs
// field
private int cookies = 3;

// property
private int Cookies { get; set; } = 3;
```

- Class, struct, methods, and properties are all `PascalCase` format *(this goes for private, protected and public)*

### Namespaces / usings
- All classes use file-scoped namespaces
- Most `using`'s are `global` though if a using is not used anywhere else it can be local to that file

### Readability
- Try to add comments to all the new things you add, not everyone will understand what you did!
- Favor readability over everything else, space out the code, consider using `=>`, and do not use `new()` if it makes the code look too cryptic
- Use `var` everywhere unless there is a good reason not to

## Example of code
Before
```cs
if((x*(2*z))==3){
    foo(a,b,c);
    bar();
}
if(x==(float)0.5)z=4;
return 1;
```

After
```cs
// notice how everything is nicely spaced out
if ((x * 2 * z) == 3) 
{
    foo(a, b, c);
    bar();
}

if (x == 0.5f) // use f instead of (float)
    z = 4;

return 1;
```

### Tab Size and Line Endings
- Please use Tabs over Spaces
- Please set `Tab Size` to `4` and `End of Line Sequence` to `CRLF` *(if you do not do this then you may accidentially change every single line in the project making it extremely difficult to find what you changed and solve merge conflicts)*

### The Order of Things
The order things in a class starting from top to bottom *(#1 being the very top)*

1. `static` properties and functions
2. `_Ready()` `_Process()`
3. User defined functions
    - Public functions
    - Private functions
4. Godot signal functions

### GitHub
- Try not to commit all your work in one commit, create commits with meaningful messages describing small things you add here and there. Or at least create a commit for each separate file. For example try to separate all indentation edits in their own commit and have the meaningful changes in another commit.

### Comments
- Do not use the words "you", "we", "I". For e.g. instead of "We prioritize input up for vertical dashing", say "Prioritize input up for vertical dashing"
