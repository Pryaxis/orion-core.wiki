# Contributing Guidelines
##### This page is incomplete, and will be expanded upon as needed.
##### All guidelines are subject to change on short notice. Please keep up to date on your obligations as a contributor.

## Code Guidelines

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

* Document everything that is visible outside of Orion. At the minimum, include `<summary>`, `<param>`, `<typeparam>`, and `<returns>` tags.

* Try to follow the naming guidelines covered [here](https://msdn.microsoft.com/en-us/library/ms229002(v=vs.110).aspx).

* Avoid `var` unless it is necessary or the type is completely clear. Acceptable uses:
```c#
var dictionary = new ConcurrentDictionary<string, SomeLongGenericType<int>>();
var anonymous = { A = 3, B = 4 };
```

* Use tabs with a size of 4.

## Pull Requests

* Formatting **must** use tabs rather than spaces. Any pull requests using spaces will be rejected.