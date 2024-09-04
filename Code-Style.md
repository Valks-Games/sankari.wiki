This document outlines the coding standards for Godot C# projects to ensure readability and maintainability. Adhering to these guidelines will help in creating a consistent and clean codebase.

## 1. General Formatting

### 1.1 Indentation 🧱
- **Use 4 spaces** for indentation instead of tabs.
  - **Rationale**: Consistent indentation enhances readability and avoids issues with different tab settings across editors.

### 1.2 Curly Braces 🪢
- **Always expand curly braces** for blocks of code.
  - **Rationale**: Expanded braces improve readability

```csharp
if (condition)
{
    // Code here
}
```

### 1.3 Using Directives 📦
- **Place `using` directives above the file-scoped namespace declaration**.
  - **Rationale**: This convention improves readability by clearly separating the external dependencies from the internal namespace structure.

```csharp
using System.IO;
using System.Reflection;

namespace MyNamespace;
```

## 2. Naming Conventions

### 2.1 PascalCase 🅿️
- **Use PascalCase** for namespaces, type names, and member-level identifiers (methods, properties, constants, events).
  - **Rationale**: PascalCase is a standard convention in C# that makes it easy to distinguish between different levels of identifiers.

```csharp
namespace MyNamespace;

public class MyClass
{
    public const int MyConstant = 10;
    public event EventHandler MyEvent;
    public void MyMethod() { }
    public int MyProperty { get; set; }
}
```

### 2.2 camelCase 🐪
- **Use camelCase** for private fields, local variables and method arguments.
  - **Rationale**: camelCase is standard for local scope identifiers, making it clear that these are not publicly accessible.

```csharp
void MyMethod(int myArgument)
{
    int myLocalVariable = myArgument + 10;
}
```

## 3. Language Features

### 3.1 Static Functions 🛡️
- **Mark functions static when possible**. This makes it easier to identify functions that do not access instance data.
  - **Rationale**: Static functions are easier to test and understand since they do not depend on instance state.

```csharp
public static class MathUtils
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}
```

### 3.2 CallDeferred() ⏳
- **Only use `CallDeferred()` if there is no alternative**.
  - **Rationale**: `CallDeferred()` can lead to less predictable behavior and should be avoided unless absolutely necessary.

### 3.3 var Keyword 🔍
- **Use explicit types everywhere** except when the type name is extremely long.
  - **Rationale**: Explicit type names improve readability and maintainability.

### 3.4 Global Usings 🌍
- **Do not include local `using` directives** if they are already defined by global `using` directives.
  - **Rationale**: This reduces redundancy and keeps the code cleaner.

### 3.5 C# Delegate Events 🎟️
- **Always use C# delegate events** over Godot signals.
  - **Rationale**: C# delegate events are more idiomatic and integrate better with C#'s type system.

```csharp
public partial class Player : Node
{
    public event Action<int> OnHealthChanged;

    public void ChangeHealth(int newHealth) => OnHealthChanged?.Invoke(newHealth);
}

public partial class Main : Node
{
    public override void _Ready()
    {
        Player player = GetNode<Player>("Player");
        player.OnHealthChanged += newHealth => GD.Print($"Health: {newHealth}");
        player.ChangeHealth(100);
    }
}
```

### 3.6 Global Services 🌐
- **Make use of `Global.Services.Add(this, persistent: false)` and `Global.Services.Get<T>()`** as a replacement for using the `static` keyword everywhere.
  - **Rationale**: This approach promotes better dependency management and reduces the reliance on static state.

### 3.7 Explicit Private Modifiers 🔒
- **Always specify the `private` access modifier for fields and methods**.
  - **Rationale**: Being explicit about the access level enhances readability and ensures clarity in the codebase.

```csharp
public class MyClass
{
    private int myPrivateField;

    private void PrivateMethod()
    {
        
    }
}
```

## 4. Commit Practices

### 4.1 Commit Separation 🧩
- **Separate very large indentation commits** from more sophisticated commits.
  - **Rationale**: This helps in reviewing changes more effectively and avoids mixing formatting changes with functional changes.

By following these guidelines, you can ensure that your Godot C# projects are readable, maintainable, and consistent. 🌟