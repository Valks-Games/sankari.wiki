# Valks Coding Style Reference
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

```cs
// These are always defined in the global usings in the 'game manager' script so there is no need
// to add them to every script
using Godot;
using System;

// As long as you define the namespace the global usings will be included
// This is called a file-scoped namespace, notice there are no '{ }'
namespace MyProject;
```

## Indentation
*All of these settings should be set in the `.editorconfig` already but if they are not then please use these*

- Use Spaces over Tabs *(I use spaces because they give finer control over indentation and they look nicer in GitHub)*
- Set `Indent Size` to `4` and `End of Line Sequence` to `CRLF`
- Please separate very large indentation commits from more sophisticated commits

