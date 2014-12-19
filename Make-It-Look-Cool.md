Tkinter is not the most modern looking GUI toolkit. And while "looking cool" won't override UI design decisions for IR, there are visual design improvements that can be made. This page lists various ideas for visual design improvements to IR.

## Font

IDLE currently uses the Courier font, which has a typewriter and old look to it:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Courier.svg/200px-Courier.svg.png)

The font can be changed, but the default font can be something more modern. Whatever it is, it needs to match this criteria:

1. Be monospace.
1. Be installed by default on the operating system.

## Color Schemes

IDLE already supports color schemes, selectable from the Options > Configure IDLE... window. However, there is only "IDLE Classic" and "IDLE New". We can add several color schemes used by modern systems such as Sublime Text and [Pygments](http://pygments.org/demo/):

![](https://inventwithpython.com/blogstatic/idlereimagined/colorschemes.jpg)

## Sliding/Transition Animations

When the [[Panes and Bars]] appear or disappear, a sliding transition effect would look cooler than a simple appear-and-rerender-the-ui effect. This could also be used for the tabs at the top of the file editor area (think of the behavior in Chrome/Firefox/Sublime Text when tabs are added/closed).
