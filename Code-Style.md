### Example of Code
- Try to keep props and functions ordered as I have done below
- Always use properties over fields *(because properties show up in VS CodeLens, as fields do not)*
- Class, struct, methods, and properties are all `PascalCase` format *(this goes for private, protected and public)*

```cs
namespace Sandbox; // 99% of the time you should be using file-scoped namespaces like this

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
    public void UserDefinedFunction1() { }
    private void UserDefinedFunction2() { }

    // Godot Signal Functions
    // If they are connected from the editor use this_format() but if they are connected from
    // within script then use PascalCaseFormat()
    private void _on_menu_btn1_pressed() { }
    private void _on_viewport_gui_input(InputEvent @event) { }
}
```

### Readability
- Most `using`'s should be defined as `global` in a main manager class
- Try to add comments to all the new things you add, not everyone will understand what you did!
- Use `var` everywhere unless there is a good reason not to
- Space out the code, consider using `=>`, and do not use `new()` if it makes the code look too cryptic

### Project Specific
- Use `Logger.Log()` over `GD.Print()`

### Indentation
*All of these settings should be set in the `.editorconfig` already but if they are not then please use these*

- Use Spaces over Tabs *(I use spaces because they give finer control over indentation and they look nicer in GitHub)*
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`

### GitHub
- Try not to commit all your work in one commit, create commits with meaningful messages describing small things you add here and there. Or at least create a commit for each separate file. For example try to separate all indentation edits in their own commit and have the meaningful changes in another commit. (I usually break this rule if I'm the only one contributing, but if I'm working with other people I'm going to make large effort to make my commit names have meaningful names)

### Comments
- Try not to use the words "you", "we", "I". For e.g. instead of "We prioritize input up for vertical dashing", say "Prioritize input up for vertical dashing" (I say "try" because I always break this rule myself)
