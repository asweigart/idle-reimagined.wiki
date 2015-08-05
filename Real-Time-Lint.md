The real-time lint feature will show the user syntax and other errors as they are typed, allowing for much more immediate feedback when invalid code is written. **The real-time linter does not advise on coding style.** The idea of having a style checker (such as for PEP8) was [already considered and rejected](http://bugs.python.org/issue18704).

Lines with lint errors will have their line number highlighted with red, with an error message appearing in the [[status bar]] when the cursor is on that line. (This behavior is copied from Sublime Text's linter.)

Examples on things that cause the linter to show errors:

- Invalid syntax
- Undefined names
