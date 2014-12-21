A pane or bar is an area of UI that is visible only sometimes. Panes occupy the right side of the file editor tab area, while bars occupy a horizontal space in between the file editor tabs and the interactive shell:

![](http://inventwithpython.com/blogstatic/idlereimagined_pane_bar_ui.png)

Panes are used for the following:

* [[Debugger Pane]]
* [[Grep Pane]]
* [[Class Browser Pane]]
* [[Path Browser Pane]]
* [[Pastebin Pane]]
* [[Configure Pane]]
* [[About Pane]]
* [[Interactive Help Pane]]
* [[Tutorials Pane]]
* [[Pip Pane]]
* [[Run Pane]]

Bars are used for the following:

* [[Find Bar|Find / Replace Bar]]
* [[Replace Bar|Find / Replace Bar]]
* [[Go to Line Bar]]


## Pane Design

Currently when IDLE has to display some extra bit of UI (say, for the Configure IDLE UI) it will display a pop up window. In IR, these pop up windows will be replaced by the concept of a Pane.

Panes are hidden until summoned. The name/title is in the upper left corner of the pane. They have an ? help and X close buttons in the upper right corner:

    +----------------------------------+
    | (Title)                  [?] [X] |
    |                                  |
    |                                  |
    |       (Pane content)             |
    |                                  |
    |                                  |
    |                                  |
    |                                  |
    +----------------------------------+

Pressing Esc will close a pane. Fields in the pane will be pre-populated with the values that were last in them. In general, panes will be the same height as the file editor part of the window, and take up less than 50% of the total width of the IDLE window. The width can be adjusted by the user. For simplicity, only at most one pane will be visible at a time.

## Bar Design

Bars will take up 100% of the width and are located under the file editor part of the window. Pressing Esc will close them. If both a Bar and a Pane are open, the first Esc press closes the Bar. Bars are meant to take up as little vertical space as possible.

    +---------------------------------------------------+
    | (bar content)                                     |
    +---------------------------------------------------+
