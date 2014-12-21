This feature is based off of the Scratch editor's foreign language support. A single Globe Icon button brings up a menu of several different languages, making it easy to switch between them. IR would have a similar button-and-menu system. Although Python's keywords, standard library, and error messages would not change, the editor would be able to provide help in the user's native language along with [[Plain-Spoken Error Messages Feature]] .

The language will be selectable from the top-level "A / あ" menu item. This will make it easy to identify should the user accidentally change the language, and also easy for non-English speakers to find the language selection feature.

The [gettext module](https://docs.python.org/3/library/gettext.html) is in the Python standard library and can be used for this "I18N" internationalization work. I've written a [blog post tutorial on gettext](http://inventwithpython.com/blog/2014/12/20/translate-your-python-3-program-with-the-gettext-module/) (though I'm not an expert).

![](http://inventwithpython.com/blogstatic/scratch_languages1.png)

![](http://inventwithpython.com/blogstatic/scratch_languages2.png)