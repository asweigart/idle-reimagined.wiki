Features currently in IDLE that I would not include in IR:

- **Run > Code Context** - The usefulness of this feature doesn't seem too high. If anything, users would want to be able to navigate to functions in the file easier, rather than see which function the top line of the file editor is in. Also, this reveals the function of the top line, rather than the line where the cursor is.
- **Run > Check Module** - This feature would be replaced by the real-time lint tool. Also, it only detects syntax errors, which attempting to Run the program would do anyway.
- **Edit > Show Completions** - It only works with built-in functions, doesn't work in the file editor, doesn't work with the mouse (only the keyboard).
- **Edit > Expand Word** - Doesn't list the completion options, doesn't differentiate between function/method names and words that appear in strings or comments, and doesn't work with identifiers inside modules.
- **Windows > Zoom Height** - No pressing need for this feature. Maximize window does this, and Windows' Win+Left or Win+Right does a similar thing.
- **Detachable Menus** - No pressing need for this feature, and it's unintuitive since software applications don't have it.
- **Pressing Enter with the cursor on a previous line in the interactive shell to repeat the line.** - This can be replaced by 