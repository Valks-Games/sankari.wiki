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
// Using CallDeferred on Godot functions is completely fine. My reason for this is you can't Ctrl + Click on functions that use CallDeferred to
// go to the source of that function.
// For my specific scenario, if call deferred was not used below then the focus would not be grabbed for my LineEdit node
CallDeferred("grab_focus");

// CallDeferred can also be used like this
// Since AddChild() is a Godot function this is fine as well
CallDeferred("add_child", myChild);

// If you need to CallDeferred on a user-defined function, please do the following instead
await GUtils.WaitOneFrame(this);

MyUserDefinedFunction();
```

### Indentation
- Use Spaces over Tabs
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`
- Please separate very large indentation commits from more sophisticated commits
