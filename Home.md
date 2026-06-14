# C# REPL

C# REPL is a cross-platform command-line REPL for the rapid experimentation and exploration of C#. It evaluates C# as you type, with IntelliSense, NuGet and project references, and rich object output.

<div align="center">
  <img src="https://raw.githubusercontent.com/waf/CSharpRepl/main/.github/readme_assets/csharprepl.gif" alt="C# REPL animated demo" style="max-width:80%;">
</div>

Install it as a .NET global tool and run it:

```console
dotnet tool install -g csharprepl
csharprepl
```

## Documentation

- [Installation](Installation): install, update, and PATH setup
- [Evaluating Code](Evaluating-Code): run code, multi-line input, detailed output
- [References and Scripts](References-and-Scripts): add NuGet, assembly, and project references; load `.csx` files
- [Exploring Code](Exploring-Code): documentation, source navigation, IL and lowered C#
- [Keyboard Shortcuts](Keyboard-Shortcuts): full key binding reference
- [AI Completions](AI-Completions): OpenAI-powered code completion
- [Inspecting a Running Process](Inspecting-a-Running-Process): attach to another .NET app and evaluate code inside it
- [Configuring CSharpRepl](Configuring-CSharpRepl): command-line options and the config file
- [Themes and Colors](Themes-and-Colors): built-in themes and custom `theme.json`
- [Integrations](Integrations): Windows Terminal, VS Code, and shell aliases

## At a glance

- Syntax highlighting and IntelliSense with documentation and overloads
- Automatic formatting of typed input
- Install NuGet packages and reference local projects, solutions, and assemblies
- Dump and explore objects with rich formatting
- Inspect a running .NET application and evaluate code against its live state
- Navigate to source via Source Link
- IL disassembly and lowered C# decompilation (Debug and Release)
- OpenAI integration (bring your own API key)
