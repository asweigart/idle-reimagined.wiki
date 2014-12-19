The main problem with IDLE's current find dialog is that it is big and can overlap the window, covering up the found text:

![](https://inventwithpython.com/blogstatic/idlereimagined/overlappingfind.jpg)

Sublime Text solves this by having a small bar at the bottom of the file editor pane:

![](http://inventwithpython.com/blogstatic/idlereimagined/sublime_find.jpg)

Implemented as a horizontal bar that appears when needed (see [[Panes and Bars]]), the new Find bar will not suffer from the problems currently in IDLE.

Clicking on Find finds the next occurrence. Clicking on Find Prev finds in the up direction. Finds automatically wrap around the end of the file (displaying a message in the status bar). Doing any find will automatically find all occurrences of the text and highlight them, however the file editor will *navigate* to the next/previous occurrence in particular.

## Design

Minimizing the vertical space (i.e. the number of lines) is important, as is maximizing the amount of horizontal space since the bar will be 100% width of the window.

The bar design for the Find bar:

    +----------------------------------------------------------------------------------+
    | Find: [text to search for______________________________________________________] |
    | [ ] Regex [ ] Match case [ ] Whole word [ ] In selection      [Find] [Find Prev] |
    +----------------------------------------------------------------------------------+

The bar design for the Replace bar:

    +----------------------------------------------------------------------------------------------------------+
    |    Find: [text to search for___________________________________________________________________________] |
    | Replace: [text to replace it with______________________________________________________________________] |
    | [ ] Regex [ ] Match case [ ] Whole word [ ] In selection      [Find] [Find Prev] [Replace] [Replace All] |
    +----------------------------------------------------------------------------------------------------------+

Using buttons instead of checkboxes with labels would save a lot of screen real estate. Hovertext could relay what the button stands for.
