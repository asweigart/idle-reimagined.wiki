The Grep Pane is similar to the current "Find in Files" menu item. It will be accessible through the Edit > Grep in Files menu item.

This feature finds text (or regex patterns) inside files. The dialog and output look like this:

![](http://inventwithpython.com/blogstatic/idlereimagined/findinfiles.png)

I'd much rather the user think of it in terms of a built-in grep application (though simpler in features), and also become familiar with the term "grep". However, "Grep in Files..." and looking at the Grep pane is enough for them to learn that it is a "find in files" feature.

## Design

    +-----------------------------------------------------------------------+
    | Grep                                                              [X] |
    | Find:    [text or pattern to search for______________________]        |
    | In path: [C:\*.py____________________________________________]        |
    | Options: [ ] Regex  [ ] Match case  [ ] Whole word  [ ] Invert match  |
    |          [x] Find in subfolders                                       |
    |                                                             [Search]  |
    |                                                                       |
    |  +-----------------------------------------------------------------+  |
    |  |   C:\spam.py: 1367:   blah blah blah                            |  |
    |  |   C:\spam.py: 1368:   blah blah blah                            |  |
    |  |   C:\spam.py: 2410:   blah blah blah                            |  |
    |  |                                                                 |  |
    |  |                                                                 |  |
    |  |                                                                 |  |
    |  |                                                                 |  |
    |  |                                                                 |  |
    |  |                                                                 |  |
    |  +-----------------------------------------------------------------+  |
    |  Matches found: 3                                                     |
    |  Right-click to open locations.                                       |
    +-----------------------------------------------------------------------+

The design isn't much different than the current one.