This document outlines the coding standards for Godot C# projects to ensure readability and maintainability. Adhering to these guidelines will help in creating a consistent and clean codebase.

- [General Formatting](#1-general-formatting)
  - [Line Endings](#11-line-endings-📏)
  - [Indentation](#12-indentation-🧱)
  - [Curly Braces](#13-curly-braces-🪢)

- [Naming Conventions](#2-naming-conventions)
  - [PascalCase](#21-pascalcase-🅿️)
  - [camelCase](#22-camelcase-🐪)
  - [Private Fields](#23-private-fields-🔒)

- [Language Features](#3-language-features)
  - [Static Functions](#31-static-functions-🛡️)
  - [CallDeferred()](#32-calldeferred-⏳)
  - [var Keyword](#33-var-keyword-🔍)
  - [Global Usings](#34-global-usings-🌍)
  - [C# Delegate Events](#35-c-delegate-events-🎟️)
  - [Global Services](#36-global-services-🌐)

- [Commit Practices](#4-commit-practices)
  - [Commit Separation](#41-commit-separation-🧩)

## 1. General Formatting

### 1.1 Line Endings 📏
- **Use Line Feed (LF) characters** to break lines. Avoid using Carriage Return + Line Feed (CRLF) or Carriage Return (CR) characters.
  - **Rationale**: LF is the standard for Unix-based systems, including Linux and macOS, which are commonly used in development environments.

### 1.2 Indentation 🧱
- **Use 4 spaces** for indentation instead of tabs.
  - **Rationale**: Consistent indentation enhances readability and avoids issues with different tab settings across editors.

### 1.3 Curly Braces 🪢
- **Always expand curly braces** for blocks of code.
  - **Rationale**: Expanded braces improve readability and reduce the likelihood of introducing bugs with misplaced braces.

```csharp
if (condition)
{
    // Code here
}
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
- **Use camelCase** for local variables and method arguments.
  - **Rationale**: camelCase is standard for local scope identifiers, making it clear that these are not publicly accessible.

```csharp
void MyMethod(int myArgument)
{
    int myLocalVariable = myArgument + 10;
}
```

### 2.3 Private Fields 🔒
- **Use camelCase** for private fields, prefixed with an underscore.
  - **Rationale**: This convention helps in distinguishing private fields from other identifiers.

```csharp
public class MyClass
{
    private int _myPrivateField;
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
- **Avoid using `var`** except when the type name is extremely long.
  - **Rationale**: Explicit type names improve readability and maintainability.

### 3.4 Global Usings 🌍
- **Do not include local `using` directives** if they are already defined by global `using` directives.
  - **Rationale**: This reduces redundancy and keeps the code cleaner.

### 3.5 C# Delegate Events 🎟️
- **Always use C# delegate events** over Godot signals.
  - **Rationale**: C# delegate events are more idiomatic and integrate better with C#'s type system.

```csharp
public event Action MyEvent;
```

### 3.6 Global Services 🌐
- **Make use of `Global.Services.Add(this, persistent: false)` and `Global.Services.Get<T>()`** as a replacement for using the `static` keyword everywhere.
  - **Rationale**: This approach promotes better dependency management and reduces the reliance on static state.

## 4. Commit Practices

### 4.1 Commit Separation 🧩
- **Separate very large indentation commits** from more sophisticated commits.
  - **Rationale**: This helps in reviewing changes more effectively and avoids mixing formatting changes with functional changes.

By following these guidelines, you can ensure that your Godot C# projects are readable, maintainable, and consistent. 🌟