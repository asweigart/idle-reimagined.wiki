##Feature

This feature is based off of the Scratch editor's foreign language support. A single Globe Icon button brings up a menu of several different languages, making it easy to switch between them. IR would have a similar button-and-menu system. Although Python's keywords, standard library, and error messages would not change, the editor would be able to provide help in the user's native language along with [[Plain-Spoken Error Messages Feature]] .

The language will be selectable from the top-level "A / あ" menu item. This will make it easy to identify should the user accidentally change the language, and also easy for non-English speakers to find the language selection feature.

The [gettext module](https://docs.python.org/3/library/gettext.html) is in the Python standard library and can be used for this "I18N" internationalization work. I've written a [blog post tutorial on gettext](http://inventwithpython.com/blog/2014/12/20/translate-your-python-3-program-with-the-gettext-module/) (though I'm not an expert).

![](http://inventwithpython.com/blogstatic/scratch_languages1.png)

![](http://inventwithpython.com/blogstatic/scratch_languages2.png)

This has been discussed on the mailing list: https://mail.python.org/pipermail/idle-dev/2013-April/003254.html

There is an open issue for this on the Python tracker: http://bugs.python.org/issue17776

##What Should Be Translated?

This is a list of things that will **not** be translated:

- Python keywords
- Python standard library names (modules, functions, etc.)
- The IDLE source code (comments, documentation)
- Any part of the Python language. (Basically, leave Python itself untouched)

Here is what should be translated:

- IDLE's GUI (menu, buttons, help, etc.)
- Error messages (see below)
- IR's proposed [[Plain Spoken Error Messages Feature]]

While error messages such as "SyntaxError: EOL while scanning string literal" will stay in English, IDLE itself can replace these with local language equivalent. Essentially, IDLE sees the error message produced by Python and swaps it out before displaying it to the user.

Since the [[Plain Spoken Error Messages Feature]] is an addition to IDLE, it can be set up with i18n from the start.

##Other Localization

(At this time, I'm uncertain if things like dates or numbers appear in the IDLE GUI need to be localized.)