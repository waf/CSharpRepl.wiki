# Exploring Code

C# REPL includes tools for inspecting objects, documentation, and compiler output. The key bindings below are the defaults; see [Keyboard Shortcuts](Keyboard-Shortcuts) for the full list.

## Object output

- <kbd>Enter</kbd> prints a compact representation of a result.
- <kbd>Ctrl+Enter</kbd> prints a detailed view with members, nested values, and stack traces.

## Documentation and source

- <kbd>F1</kbd>: open the MSDN documentation for the type or member under the caret.
- <kbd>F12</kbd> (or <kbd>Ctrl+F1</kbd>): open the source code in your browser, when the assembly supports [Source Link](https://github.com/dotnet/sourcelink).

## IL and lowered C#

These show how the compiler translates your code, applied to the current statement. Decompilation is powered by ILSpy.

- <kbd>F8</kbd>: show the lowered C#. Compiler-generated constructs are made explicit, including async/await and iterator state machines, lambda closures, and the expansion of `foreach`, `using`, and `lock`.
  - <kbd>Ctrl+F8</kbd>: lowered C# with Release-mode optimizations.
- <kbd>F9</kbd>: show the IL (intermediate language).
  - <kbd>Ctrl+F9</kbd>: IL with Release-mode optimizations.

## IntelliSense

- <kbd>Ctrl+Space</kbd> opens the completion menu.
- Documentation and overloads appear as you type.
