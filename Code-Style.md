### Access modifiers, properties and fields
```cs
// Variables accessed from other scripts should be public properties with the exception of Godot
// exports as seen below
public int Property { get; }

// Due to the limitations with properties and Godot exports, always use fields when using exports. 
// Below are two examples of what is acceptable
[Export] public int Width;
[Export] int secretId;

// Variables that only exist within the scope of a script should be private fields
// Notice how the private access modifier was not added here as it is added by default
int field;

// The private access modifier is not added anywhere
void MyFunction() 
{
  //...
}
```

### When to use '`var`'
```cs
// Do not do use var here because you cannot see what the type is on the right side
var sheep = GetSheepCount();

// This is okay
var sheep = 12;

// This is okay
int sheep = GetSheepCount();
```

### Global and local usings
```cs
// These are always defined in the global usings in the 'main manager' script so there is no need
// to add them to every script
using Godot;
using System;

// Some usings should be local as they are specific to a file
using Newtonsoft.Json;

// As long as you define the namespace the global usings will be included
// This is called a file-scoped namespace, notice there are no '{ }'
namespace MyProject;
```

### When to use `CallDeferred()` and `GUtils.WaitOneFrame()`
```cs
// Using CallDeferred on Godot functions is completely fine.
// For my specific scenario, if call deferred was not used below then the focus would not be grabbed for 
// a LineEdit node
CallDeferred("grab_focus");

// CallDeferred can also be used like this
// Since AddChild() is a Godot function this is fine as well
CallDeferred("add_child", myChild);

// If you need to CallDeferred on a user-defined function, please do the following instead.
// My reason for this is you cannot Ctrl + Click on functions that use CallDeferred to go to 
// the source of that function.
await GUtils.WaitOneFrame(this);

MyUserDefinedFunction();
```

### Use C# Delegate Events over Godot Signals
```cs
// My reason for this is the same with CallDeferred(), you cannot Ctrl + Click to go to the 
// original definition.
// Signals are more performant with the engine and can be seen inside the inspector but this is 
// negligible when compared to readability.
// Below is an example of how to setup and use a C# delegate

public partial class UIJob : Node
{
    // Define the event
    public static event Action<int> RaccoonCountChanged;

    void OnAddRaccoonButtonPressed()
    {
        // raccoonCount is a private field defined above
        // Add 1 to raccoonCount and notify all listeners that this event was fired
        RaccoonCountChanged?.Invoke(++raccoonCount);
    }
}

public partial class UIInfo : Node
{
    // Listen and do something when the event is fired (this can be done from any script 
    // since the event was made static)
    UIJob.RaccoonCountChanged += count => 
    {
        UpdateUI(count);
    }
}
```

### Try to avoid the use of `static`
- Static members exist for the duration of the applications life which can increase the memory usage.
- Static removes the 'modularity' making testability harder and a programmer is more prone to using a static where it should not be used

### Indentation
- Use Spaces over Tabs
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`
- Please separate very large indentation commits from more sophisticated commits
