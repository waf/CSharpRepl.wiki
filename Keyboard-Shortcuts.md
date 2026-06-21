# Keyboard Shortcuts

C# REPL aims for an editing experience similar to Visual Studio. Several key bindings can be customized; see [Configuring CSharpRepl](Configuring-CSharpRepl).

## Basic usage

- <kbd>Enter</kbd>: run the current line if it is a complete statement, otherwise add a newline
- <kbd>Ctrl+Enter</kbd> or <kbd>Ctrl+Alt+Enter</kbd>: run and show a detailed representation of the result
- <kbd>Shift+Enter</kbd> or <kbd>Alt+Enter</kbd>: insert a newline without running
- <kbd>Ctrl+C</kbd>: cancel the current line (or copy when text is selected)
- <kbd>Ctrl+L</kbd> or `clear`: clear the screen
- <kbd>Ctrl+D</kbd> or `exit`: exit the REPL
- <kbd>Ctrl+Z</kbd> / <kbd>Ctrl+Y</kbd>: undo / redo
- <kbd>Ctrl+Alt+Space</kbd>: request an AI completion at the caret; the result streams directly into the prompt (needs an AI provider API key; see [AI Completions](AI-Completions))

## Editing and clipboard

- <kbd>Ctrl+Shift+C</kbd>: copy the entire current input
- <kbd>Ctrl+X</kbd>: cut the selection, or the current line if nothing is selected
- <kbd>Shift+Delete</kbd>: cut the current line
- <kbd>Ctrl+V</kbd>, <kbd>Shift+Insert</kbd>, <kbd>Ctrl+Shift+V</kbd>: paste (leading indentation is trimmed)
- <kbd>Ctrl+A</kbd>: select all
- <kbd>Ctrl+Backspace</kbd> / <kbd>Ctrl+Delete</kbd>: delete the word to the left / right
- <kbd>Ctrl+K</kbd> / <kbd>Ctrl+U</kbd>: delete to the end / start of the line
- <kbd>Ctrl+Left</kbd> / <kbd>Ctrl+Right</kbd>: move one word left / right
- <kbd>Tab</kbd> / <kbd>Shift+Tab</kbd>: indent / unindent the selected lines (when nothing is selected, <kbd>Tab</kbd> inserts indentation)

## History

- <kbd>Up</kbd> / <kbd>Down</kbd>: cycle backward / forward through previous input

## Code actions

- <kbd>F1</kbd>: open MSDN documentation for the type or member under the caret
- <kbd>F12</kbd> or <kbd>Ctrl+F1</kbd>: open source via Source Link
- <kbd>F8</kbd> / <kbd>Ctrl+F8</kbd>: lowered C# (Debug / Release)
- <kbd>F9</kbd> / <kbd>Ctrl+F9</kbd>: IL (Debug / Release)

## Autocompletion

- <kbd>Ctrl+Space</kbd>: open the completion menu
- <kbd>Enter</kbd> or <kbd>Tab</kbd>: accept the selected option
- <kbd>Escape</kbd>: close the menu

## Emacs-style alternatives

- <kbd>Ctrl+B</kbd> / <kbd>Ctrl+F</kbd>: move by character
- <kbd>Alt+B</kbd> / <kbd>Alt+F</kbd>: move by word
- <kbd>Ctrl+P</kbd> / <kbd>Ctrl+N</kbd>: previous / next line
