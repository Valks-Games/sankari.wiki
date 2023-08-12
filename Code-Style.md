# Valks Coding Style Reference
I try to be as consistent as possible when coding new things so that's why I created this. **You do not have to follow this to the letter** as sometimes even I don't follow this, all that counts is the effort you make. 

This is by no means complete, things are constantly being added and removed. If you know something that could be improved on, please tell me!

```cs
// Variables accessed from other scripts should be public properties
public int Property { get; }

// Variables that only exist within the scope of a script should be private fields
// Notice how the private keyword was not added here
int field;
```

```cs
// Do not do this because you can't see the type on the right side
var sheep = GetSheepCount();

// This is okay
var sheep = 12;

// This is okay
int sheep = GetSheepCount();
```

- Most `using`'s should be defined as `global` in the main manager class
- Try to add comments to all the new things you add, not everyone will understand what you did!
- Space out the code, consider using `=>`, and do not use `new()` if it makes the code look too cryptic
- Class, struct, methods, and properties are all `PascalCase` format *(this goes for private, protected and public)*

```cs
// While reading everything here take note of the order things are defined from top to bottom

// Please always use file-scoped namespaces
namespace MyProject; 

// Put local using's after namespace declaration otherwise they will not override the global using's
// Do not add 'using System; using Godot;' as these are most likely defined in global usings
using Godot.Collections;
using Timer = Godot.Timer;

public abstract partial class Foo : Node
{
    public static int StaticProp { get; set; }

    public static void StaticFunction() { }

    [Export] HBoxContainer hbox;

    public Dictionary<int, string> Prop1 { get; } = new();
    public int Prop2 { get; set; } = 5;

    protected int field;
    
    int field;

    public Foo() { }

    // Godot Functions
    public override void _Ready() { }
    public override void _PhysicsProcess(double delta) { }

    // User Defined Functions
    public void UserDefinedFunction1() { }
    void UserDefinedFunction2() { }

    // Godot Signal Functions
    // If they are connected from the editor use_this_format() but if they are connected from
    // within script then use PascalCaseFormat()
    void _on_menu_btn1_pressed() { }
    void _on_viewport_gui_input(InputEvent @event) { }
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
- Please separate very large indentation commits from more sophisticated commits

