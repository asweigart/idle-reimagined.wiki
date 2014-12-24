Tkinter is not the most modern looking GUI toolkit. And while "looking cool" won't override UI design decisions for IR, there are visual design improvements that can be made. This page lists various ideas for visual design improvements to IR.

IR targets resolutions of 1366x768 and larger.

## First Impression

IDLE should be approachable, whether the user is young, is not a native-English speaker, or unfamiliar with computers and sees IDLE as a weird version of Microsoft Word.

Thought should be given as to what the first impression is when IDLE first starts up for new users. It should overcome the "blank editor" intimidation.

For example, the interactive shell pane could run the following instructions at start up to help indicate that code can be typed at the &gt;&gt;&gt; prompt:

`>>> 2 + 2`

`4`

`>>> myName = 'Python'`

`>>> print('Hello world, from ' + myName + '!')`

`Hello world, from Python!`

This would:

1. Point out that you can type commands into the &gt;&gt;&gt; prompt.
1. Python can do math.
1. Python has variables that you can then print to the screen.

## Font

IDLE currently uses the Courier font, which has a typewriter and old look to it:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Courier.svg/200px-Courier.svg.png)

The font can be changed, but the default font can be something more modern. Whatever it is, it needs to match this criteria:

1. Be monospace.
1. Be installed by default on the operating system.

[This page tells what the defaults for Sublime Text are.](https://stackoverflow.com/questions/25857899/what-is-the-default-font-of-sublime-text). On Wndows it's Consolas, on Mac OS X it's Menlo Regular, on Linux it's Monospace.

The font can be configured from the Configure IDLE pane. The font and size can be set here. Unlike the current Configure IDLE screen, there will not be an option to use Bold text.

Ideally this monospace font would support a wide set of characters. IDLE currently shows non-ASCII characters at different widths from ASCII characters:

![](http://inventwithpython.com/blogstatic/idlereimagined/unicode_monospace.jpg)

## Color Schemes

IDLE already supports color schemes, selectable from the Options > Configure IDLE... window. However, there is only "IDLE Classic" and "IDLE New". We can add several color schemes used by modern systems such as Sublime Text and [Pygments](http://pygments.org/demo/):

![](https://inventwithpython.com/blogstatic/idlereimagined/colorschemes.jpg)

## Sliding/Transition Animations

When the [[Panes and Bars]] appear or disappear, a sliding transition effect would look cooler than a simple appear-and-rerender-the-ui effect. This could also be used for the tabs at the top of the file editor area (think of the behavior in Chrome/Firefox/Sublime Text when tabs are added/closed).

## Flat Design

IR will adopt a flat design for it's general look. Mostly this is to shift IDLE away from it's "classic-looking" GUI style and make it appear more modern and simple. In practice this means discouraging the use of gradients, drop shadows, and beveled buttons. (Tkinter already does this.)

Buttons in particular should use a FLAT or GROOVE relief style, [which tkinter provides](http://www.tutorialspoint.com/python/tk_relief.htm):

![](http://inventwithpython.com/blogstatic/idlereimagined/tkrelief.jpg)

Related reading:

- [The history of flat design: How efficiency and minimalism turned the digital world flat](http://thenextweb.com/dd/2014/03/19/history-flat-design-efficiency-minimalism-made-digital-world-flat/)
- [Why is Flat Design So Popular?](http://www.commonplaces.com/blog/why-flat-design-so-popular)