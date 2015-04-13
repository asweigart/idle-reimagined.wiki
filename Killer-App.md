# Features that Will Make IR Awesome

These are the features that will distinguish IR and make it a good candidate to replace IDLE:

1. Single window design, with file editor on the upper pane and interactive shell on the lower pane. (No more confusing separate windows for shell & file editor, while encouraging experimenting with the interactive shell even as the user is writing a program.)
1. Tabbed file editor. No more 90s-style-web-browser design with separate windows for each document.
1. [[Foreign language support|Foreign Language Feature]]. Though Python's keywords and standard library will still be in English, IDLE itself can be multi-lingual.
1. Auto-save. (See http://bugs.python.org/issue19042 )
1. Integrated pip GUI to install packages.
1. [[Pastebin Feature]] to make it easy to share code with those who can help you.
1. [[Better Tracebacks]] with more information.
1. [[Plain-Spoken Error Messages Feature]] translations. Instant Google-search for error messages.
1. Detects and warns if you are trying to run Python 2 code on Python 3.
1. Lightweight [[real-time lint]] tool that will point out missing variables, bad indentation, and other syntax errors.
1. Tutorial plugin system for downloadable, crowd-created, Codecademy-like tutorials. (This is a heavy feature and will require a lot of thought, so it is low priority.)

## Minor Feature Ideas

These probably should be added as general IDLE enhancements, but are things I'd like to see in IR.

1. Line numbers in the file editor. (Maybe. It might be better to have them off by default though. See http://bugs.python.org/issue17535 )
1. Detect if changes have been made on disk and automatically update the editor (if changes haven't been made). (This is what Sublime Text does.)
1. Start window as maximized. (Nobody seems to maximize the window when it first starts.)

## Notes

Ned Batchelder's "choosy" project looks like a good start for the tutorial plugin system, except you must trust the code/run it under a sandbox: https://github.com/nedbat/choosy