The Class Browser pane offers the same functionality as the current File > Class Browser menu item. It is accessible through the Run > Class Browser menu item.

The design will be the same tree structure of classes and methods. The tree is collapsable/expandable and clicking on the individual items will go the lines of their definitions.

The main change from the current behavior is that the pane will show a "There are no classes in the current tab." when no tab is open or the tab has no classes. (Currently trying to open it with no classes shows an odd "This buffer has no associated filename." message.) Putting a new tab in focus will cause the Class Browser pane to re-render itself.