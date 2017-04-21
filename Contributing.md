# Contributing Guidelines
##### This page is incomplete, and will be expanded upon as needed.
##### All guidelines are subject to change on short notice. Please keep up to date on your obligations as a contributor.

## General Guidelines

Everybody loves good code.  Following these general guidelines will help ensure that the quality of the code contributed to Orion stays consistently good over time.

* Where possible, treat compiler warnings as errors.  This is not enforced in the Orion solution at this stage, but care must be taken to not leave any warnings in Orion's code
* Provide _XMLDoc_ comments on all public APIs in Orion.  Public APIs must include a `<summary>` section, and a `<param>` or `<typeparam>`

## Documentation

Good documentation is an art form, and arguably the most important staple of good software projects, and plays a key role in collaborative software development where all contributors have the opportunity to equally become familiar with the system.  In Orion, there are two forms of documentation that are governed by this contribution guide: API and Code Documentation.

### API Documentation with XMLDoc

XMLDoc is the biggest enabler behind Visual Studio's IntelliSense feature.  It provides a quick synopsis about your APIs to other developers, and illustrates in brief terms what your code does.  Because of IntelliSense, it is very important that API documentation be well-written, and concise.  

It is imperative that consumers of your API be able to deduce enough information about what your code does when using Visual Studio.

```csharp
/// <summary>
/// Disposes the service and its unmanaged resources, optionally disposing its managed resources.
/// </summary>
/// <param name="disposing">
/// true if called from a managed disposal, and *both* unmanaged and managed resources must be freed. false
/// if called from a finalizer, and *only* unmanaged resources may be freed.
/// </param>
protected virtual void Dispose(bool disposing)
{
    ...
}
```

### Code Documentation with Comments

Code documentation are excerpts of helpful hints that take the form of code comments (`/* */`, or `//`), and do not form any part of any API or IntelliSense mechanism, they are simply there to guide the reader through what the code does.

1. Don't comment **what** you are doing, comment **why** the code is written in such a manner.
  
    ```csharp
    /*
     * The following is an example of poor commenting.  It simply outlines what the code does,
     * rather than why it does it.
     */
    void Method()
    {
         // Get NPC by index
         NPC npc = Terraria.Main.npc[index];

         // kill NPC
         npc.Kill();
    }
    ```

## Style Guidelines

Code is for humans to read, not machines.  Where possible, contributors **must value readability in their code over everything else**, even if it results in double the build time.  Code should be self-explanatory, and well-spaced.  Overuse of ternary `if` statements, compiler trigraphs and other esoteric programming habits make the code hard to read, and are of no benefit to people.

* Do **not** omit braces for any reason except for chained `using` statements. Single-line constructs should use explicit bracing. The only exception is chained `using` statements.

* Follow BSD-style braces:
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

* Install [VS-EditorConfig](https://visualstudiogallery.msdn.microsoft.com/c8bccfe2-650c-4b42-bc5c-845e21f96328) to follow the `.editorconfig` file.

### Naming Conventions

* Properties, types, delegates, methods, `static readonly` fields, and events should be `PascalCase`.

* Private fields should be `_camelCase`.

* Other fields, parameters, and locals should be `camelCase`.

* Events that happen before should be named with the present tense. Examples: `NpcTeleporting`, `PlayerJoining`.

* Events that happen after should be named with the past tense. Examples: `NpcTeleported`, `PlayerJoined`.

* Abbreviations/acronyms should be lower-cased except for the first letter, if necesary. If an acronym is two letters long, then it should be upper-cased. Examples: `Json`, `Html`, `Xml`, `HP`.

* For anything not covered above, try to follow the guidelines covered [here](https://msdn.microsoft.com/en-us/library/ms229002(v=vs.110).aspx).

## Contributing to Orion

Pull requests are an important part of contribution and are welcome.  If you wish to contribute we ask that you read and understand the contribution guide before submitting a pull request.  For consistency reasons, it is important that patches must follow the coding styles.  If the patchset contains conflicting code styles, missing documentation, or unreasonable amounts of coding-style errors your patch may be rejected, or you may be asked to alter the patch before it is merged into the mainline.

Patch rejections are not intended as discouragement, and may be because changes to the patch are better served in a new pull request, where it may be reviewed from a clean state.