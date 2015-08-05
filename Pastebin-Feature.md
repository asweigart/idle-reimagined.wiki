Sending buggy code to instructors and mentors is a difficult problem, especially for Python due to its significant indentation and tabs/spaces distinction.

Pastebin sites (such as [pastebin.com](http://pastebin.com) , [hastebin.com](http://hastebin.com), [chopapp.com](http://chopapp.com) , and many others) solve this by giving the user a way to post plaintext and get a shortened URL. Users don't need accounts in order to post on these sites.

A "Paste to Pastebin" menu item will share the current tab (i.e. a .py file or the interactive shell) or, if text is highlighted, just a selection of text to a python.org pastebin. 

A small UI could show a history of shared items, along with timestamp, and a delete link in case text with sensitive information was accidentally shared. These pastes can be automatically deleted after 14 days. Size can be limited, such as 1 MB. This can also be a total pasted limit as well (say, 10 MB). Paste frequency can also be limited on the client-end (and enforced on the back-end).

Each IDLE install can have a GUID for ID'ing pasters to track the limit. However, ultimately the back end will have to not trust this. This GUID could change whenever there are no more pastes under the previous GUID (this simple trick helps prevent spying on other people's pastes by knowing there GUID.)

A warning should be displayed in the UI not to rely on these pastes as a backup.

Features such as logging in to pastebin to post under a certain account would be complicated and not supported.

Pastes are not publicly browse-able. You must have the link in order to view a paste.

Links to other free pastebin service websites can be given as well.

## Backend Implementation

Despite the expense of maintaining this online service, it would be best for Python.org to administer the IDLE pastebin. This can be more manageable by lacking rich features and a web interface (i.e. only pasteable through IDLE).

Pastes would not be editable (except for deleting by accessing a link) and would automatically delete after a set period (e.g. 14 days).

Security is focused on spam control. Individual pastes can be limited in size (e.g. 1 MB) and the total amount of pastes from a GUID can be limited (e.g. 10 MB). Paste frequency from an IP can be limited as well. To mitigate, links to other pastebin sites can be given to the user if the pastebin service is down or blocking them.

A Report feature can allow others to report a paste as spam or inappropriate. Reported pastes can be auto deleted after a number of reports.

<span style="font-size:20px;">Sending Code Through Email is Error-Prone</span>

A pastebin solution is much better than a built-in email feature. Emailing Python code presents several possibilities for errors, especially significant indentation errors:

1. A mistake in copying the code to the clipboard (such as not copying from the start of the line).
1. An email client mangling the indentation.
1. The recipient's email client mangling the indentation.
1. The recipient making a mistake copying the code from their email client

Or, if the code is not in the body of the email, email anti-virus features removing the .py attachment. (Common in corporate environments.)

Sending emails directly from IR would introduce several complicated setup issues for SMTP configuration, firewall issues, and having access to an email account. IR would only have a send feature, making replies a separate step.

Also, this would be a case of [Zawinsky's Law](https://en.wikipedia.org/wiki/Jamie_Zawinski#Zawinski.27s_law_of_software_envelopment).

## Comments

beni.cherniavsky@gmail.com:
> While using a PSF-hosted service has obvious trust benefits, I think existing external services should be considired — at least as inspiration.
> 
>  1. Saving effort - tho backend & anti-abuse discussed above sounds quite non-trivial.
>     (Most of the effort could also be saved by hosting an existing open source server instead of custom development.)
>
>  2. There are existing services that offer *so much more* than just a pastebin!
>
>   - https://gist.github.com offers comments (though not per-line as elsewhere on github)
>     and versioning (underneath it's actual git; that's not important to beginners asking for help but
>     what *is* useful is that the receiver of the link can click "Fork" -> "Edit" -> modify the code,
>     and send back a link to the prettily highlighted changes ([example](https://gist.github.com/cben/bee6c0b7425739a21166/revisions)).
>
>   - http://chopapp.com/ supports per-line comments ([example](http://chopapp.com/#ypuo7962)).
>
>   - There are platforms for collaborating on code in real time — shared editing, chat and the like.
>     https://floobits.com is a good example of what's possible.
>
> The point is that if the use case is sending code to a mentor, you can do better than emails with code replaced by pastebin links — the whole **conversation** could happen on the code page.
>
>   - https://ideone.com, http://codepad.org/, http://code.runnable.com can **run** your code (as well as a forked/modified variant of the code).
>     The first 2 do batch->stdout execution, Runnable lets you interact via a live shell console or even expose a running web server ([example](http://code.runnable.com/Unq2c2CaTc52AAAm/basic-turbogears-example-for-python)).
>
>       - Some such as https://trinket.io/python run a subset of python directly in the browser.
>         (Trinket is based on Skulpt; Brython and PyPy.js based options might also exist.)
>         That's very neat but less appropriate for users coming from IDLE (it'd be confusing when code that worked in IDLE doesn't work there).
>
> https://PythonAnywhere.com has the tech to do all of the above.  Running a file (">>>" button) creates a "python -i" live console — after it's done you can inspect variables and call functions.  This console can be shared by url, and all interaction is mirrored in real-time ([example](https://www.pythonanywhere.com/shared_console/3a1f6b9d-ce6a-40fa-9bd5-bd4568018959)), though the only way to get the url is have PythonAnywhere email it.
> The missing piece is actually being a pastebin: (1) being able to share a file by URL, not a console (2) being  able to create & share a file without registration.  But I suspect they'd be happy to add those.
>
> ----
>
> BTW, "Paste to Pastebin" would be a bad name for the menu item, as beginner programmers might have no idea what's a pastebin and why they'd want it.  Something like "Share online..." would be better.