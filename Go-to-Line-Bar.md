Currently, IDLE's "Go to Line" feature is a dialog with OK and Cancel buttons. This is needlessly verbose and large. Go to Line can be implemented as a Bar that appears when needed.

## Design

    +-------------------------------------------------------------------+
    | Go to Line: [line number here_________]                           |
    +-------------------------------------------------------------------+

Instead of a Cancel button, pressing Escape can hide the bar. Instead of an OK button, pressing Enter in the text field will send the user to the line.