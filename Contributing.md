# Contributing Guidelines
##### This page is incomplete, and will be expanded upon as needed.
##### All guidelines are subject to change on short notice. Please keep up to date on your obligations as a contributor.

## Code Guidelines

* Treat warnings as errors.

* Try to write self-documenting code. If this isn't possible, then include comments.

* Document everything that is visible outside of Orion. At the minimum, include `<summary>`, `<param>`, `<typeparam>`, and `<returns>` tags. If the property/method can throw an exception, include `<exception>` tags.

## Style Guidelines

* Do **not** omit braces except for chained `using` statements. Also, follow BSD-style braces:
```c#
if (...)
{
}
else
{
}
```

* Start wrapping lines at 120 chars.

* Avoid `var` unless it is necessary or the type is completely clear:
```c#
// Acceptable
var dictionary = new ConcurrentDictionary<string, SomeLongGenericType<int>>();
var cast = (Terraria.Player)typeof(/*...*/).GetMethod(/*...*/).Invoke(null, null);
var anonymous = { A = 3, B = 4 };
// Unacceptable
var x = list.Find(y => ...).FirstOrDefault();
```

* Use expression-bodied members when appropriate:
```c#
// Acceptable
public int Length => array.Length;
public override string ToString() => "String";
// Unacceptable
public int ComplicatedProperty => array.Length + array2.Length + array3.Length + Math.Max(array4.Length, array5.Length);
public void VoidMethod() => CallVoidMethod();
```

* Follow `.editorconfig`. This can be done with an addon in VS.

### Naming Conventions

* Properties, types, delegates, methods, `static readonly` fields, and events should be PascalCase.

* Private fields should be _camelCase.

* Other fields, parameters, and locals should be camelCase.

* Events that happen before should be named with the present tense. Examples: `NpcTeleporting`, `PlayerJoining`.

* Events that happen after should be named with the past tense. Examples: `NpcTeleported`, `PlayerJoined`.

* Abbreviations/acronyms should be lower-cased except for the first letter, if necesary. If an acronym is two letters long, then it should be upper-cased. Examples: `Json`, `Html`, `Xml`, `HP`.

* For anything not covered above, try to follow the guidelines covered [here](https://msdn.microsoft.com/en-us/library/ms229002(v=vs.110).aspx).

## Pull Requests

* If your code does not follow these guidelines, then it will be **rejected**.