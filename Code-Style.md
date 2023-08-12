### Access modifiers, properties and fields
```cs
// Variables accessed from other scripts should be public properties
public int Property { get; }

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
// Do not do this because you can't see the type on the right side
var sheep = GetSheepCount();

// This is okay
var sheep = 12;

// This is okay
int sheep = GetSheepCount();
```

### Global and local usings
```cs
// These are always defined in the global usings in the 'game manager' script so there is no need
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
// Using CallDeferred on Godot functions is completely fine. My reason for this is you can't Ctrl + Click 
// on functions that use CallDeferred to go to the source of that function.
// For my specific scenario, if call deferred was not used below then the focus would not be grabbed for 
// my LineEdit node
CallDeferred("grab_focus");

// CallDeferred can also be used like this
// Since AddChild() is a Godot function this is fine as well
CallDeferred("add_child", myChild);

// If you need to CallDeferred on a user-defined function, please do the following instead
await GUtils.WaitOneFrame(this);

MyUserDefinedFunction();
```

### Use C# Delegate Events over Godot Signals
```cs
// My reason for this is the same with CallDeferred(), you cannot Ctrl + Click to go to the 
// original definition.
// Signals are more performant with the engine and can be seen inside the inspector but this is 
// negligible when compared to readability for me.
// Below is an example of how to setup and use a C# delegate
public static event Action<int> RaccoonCountChanged;

void OnAddRaccoonButtonPressed()
{
    // raccoonCount is a private field defined above
    // Add 1 to raccoonCount and notify all listeners that this event was fired
    RaccoonCountChanged?.Invoke(++raccoonCount);
}

// Listen and do something when the event is fired (this can be done from any script since the event was made static)
RaccoonCountChanged += count => 
{
    UpdateUI(count);
}

// I will take this opportunity to show there are several ways to do the above syntax

// '=>' can be used if there is only one statement in the function
RaccoonCountChanged += count => UpdateUI(count);

// Maybe we do not care about count
RaccoonCountChanged += _ => UpdateUI();

// Another way
RaccoonCountChanged += UpdateUI;

// Here is what UpdateUI function looks like
void UpdateUI(int count) { ... }
```

### Indentation
- Use Spaces over Tabs
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`
- Please separate very large indentation commits from more sophisticated commits
