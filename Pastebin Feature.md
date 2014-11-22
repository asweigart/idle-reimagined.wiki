Sending buggy code to instructors and mentors is a difficult problem, especially for Python due to its significant indentation and tabs/spaces distinction.

Pastebin sites (such as [pastebin.com](http://pastebin.com) , [hastebin.com](http://hastebin.com), [chopapp.com](http://chopapp.com) , and many others) solve this by giving the user a way to post plaintext and get a shortened URL. Users don't need accounts in order to post on these sites.

The pastebin feature could be as simple as a "Share on Pastebin" menu item, which would automatically handle sharing the current file and returning a shortened url. This url could be emailed or tweeted as needed.

A small UI could show a history of shared items, along with a delete link in case text with sensitive information was accidentally shared.

Features such as logging in to pastebin to post under a certain account would be complicated and not supported.

## Backend Implementation

In order to reduce dependency on any single service, the pastebin feature should be set up with multiple web pastebins. Ideally, the PSF could administer it's own pastebin service on python.org. By having the service lack rich features and a web interface (only pasteable through IDLE), this service wouldn't require large amounts of bandwidth or administration. The website for this service would in effect be read-only.

Additionally a captcha feature could be added in cases where an IP address is spamming too many pastes. This would be a low-priority feature however.

Alternatively, the APIs for several pastebin websites could be supported in IDLE.

<span style="font-size:20px;">Sending Code Through Email is Error-Prone</span>

A pastebin solution is much better than a built-in email feature. Emailing Python code presents several possibilities for errors, especially significant indentation errors:

1. A mistake in copying the code to the clipboard (such as not copying from the start of the line).
1. An email client mangling the indentation.
1. The recipient's email client mangling the indentation.
1. The recipient making a mistake copying the code from their email client

Or, if the code is not in the body of the email, email anti-virus features removing the .py attachment. (Common in corporate environments.)

Sending emails directly from IR would introduce several complicated setup issues for SMTP configuration, firewall issues, and having access to an email account. IR would only have a send feature, making replies a separate step.

Also, this would be a case of [Zawinsky's Law](https://en.wikipedia.org/wiki/Jamie_Zawinski#Zawinski.27s_law_of_software_envelopment).