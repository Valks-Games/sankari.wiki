# Welcome to Valks Coding Style Reference
I try to be as consistent as possible when coding new things so that's why I created this. **You do not have to follow this to the letter** as sometimes even I don't follow this, all that counts is the effort you make. 

This is by no means complete, things are constantly being added and removed. If you know something that could be improved on, please tell me!

## Decoupling Code
If a function has too many parameters consider creating a class to contain those parameters.

A class should only handle things related to itself and any of its dependencies but should never manage its dependents. For this look into using the observer pattern.

Try to avoid creating a class that acts as a dumping ground for all sorts of public static data that's not related to each other. Instead try to keep the appropriate data related to the appropriate classes. This is not always clear on how to do.

If a function has more than 20 lines of code, then that function may be too long. Consider splitting that function up into smaller functions.

If all classes share similar functionality consider making all those classes extend from a abstract class.

Don't over engineer code. I'm looking at you reflection.

## Common Mistakes
Lets say you have hotkeys stored as `Dictionary<StringName, Array<InputEvent>>`. You want to store a copy of this to keep track of the default hotkeys. So you do the following.

```cs
Hotkeys = new(DefaultHotkeys);
```

Even though they are now stored in different dictionaries, they are still referencing the same array and each element in that array is referencing the same element. This means if you change a hotkey, the default hotkeys dictionary will also be updated.

In order to fix this we have to ensure everything is unique.

```cs
// Create a new dictionary
Hotkeys = new();

foreach (var element in DefaultHotkeys)
{
    // Create a new array
    var arr = new Array<InputEvent>();

    foreach (var item in DefaultHotkeys[element.Key])
        // Ensure each InputEvent is unique
        // Note that Duplicate() is a built in Godot function from the Godot.Resource class
        arr.Add((InputEvent)item.Duplicate());

    Hotkeys.Add(element.Key, arr);
}
```

## Readability
- Always use properties over fields *(because properties show up in VS CodeLens, as fields do not)*
- Most `using`'s should be defined as `global` in a main manager class
- Try to add comments to all the new things you add, not everyone will understand what you did!
- Use `var` everywhere unless there is a good reason not to
- Space out the code, consider using `=>`, and do not use `new()` if it makes the code look too cryptic
- Class, struct, methods, and properties are all `PascalCase` format *(this goes for private, protected and public)*

## Order of Things
```cs
namespace Sandbox; // 99% of the time you should be using file-scoped namespaces like this

// Put local using's after namespace declaration otherwise they will not override the global using's
using Godot.Collections;

// Please define alias's after the namespace declaration as well
using Timer = Godot.Timer;

public abstract partial class Foo : Node
{
    // Static Props
    public static int StaticProp { get; set; }

    // Static Functions
    public static void StaticFunction() { }

    // Exported Godot Props
    [Export] public int    ExportedProp1 { get; set; }
    [Export] public string ExportedProp2 { get; set; }

    // Public Props
    public Dictionary<int, string> Prop1 { get; } = new();
    public int Prop2 { get; set; } = 5;

    // Protected Props
    protected int Prop3 { get; set; }
    
    // Private Props
    private int Prop4 { get; set; }

    // If you must define private fields, define them here (for e.g. maybe you are using Interlocked.Read(...))
    private int _field;

    // Constructor
    public Foo() { }

    // Godot Functions
    public override void _Ready() { }
    public override void _PhysicsProcess(double delta) { }

    // Overrides
    public override string ToString() { }

    // Abstract and virtual functions
    public abstract AbstractFunction();
    public virtual VirtualFunction() { }

    // User Defined Functions
    public  void UserDefinedFunction1() { }
    private void UserDefinedFunction2() { }

    // Godot Signal Functions
    // If they are connected from the editor use_this_format() but if they are connected from
    // within script then use PascalCaseFormat()
    private void _on_menu_btn1_pressed() { }
    private void _on_viewport_gui_input(InputEvent @event) { }
}
```

## Naming Godot Assets
Lets use `snake_case` for naming all Godot assets like scenes, pngs, and resources. All scripts will use `PascalCase` format.

## Project Specific
- Use `Logger.Log()` over `GD.Print()`

## Indentation
*All of these settings should be set in the `.editorconfig` already but if they are not then please use these*

- Use Spaces over Tabs *(I use spaces because they give finer control over indentation and they look nicer in GitHub)*
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`

## Commits
- Try not to commit all your work in one commit, create commits with meaningful messages describing things you add here and there. Separate all indentation edits in their own commit and have the meaningful changes in other commits. I highly recommend using the [GitHub Desktop App](https://desktop.github.com/) as with this you can highlight specific lines from a file to commit instead of committing the entire file.

