(This is mostly just scrawling notes from Al.)

After diving through a lot of the current IDLE codebase, making even a simple IDE is *a lot more work than you'd think, even if you'd think it'd be a lot of work*.

There is a rich amount of history and issue fixes that I'd rather not rediscover by trying to create an IDE from scratch. Further, the major design changes in mind for IR don't require changes to large parts of the code.

As an example for this case, IDLEX (the only other IDE written in Python with tkinter) improves on IDLE but did not do a rewrite.

Ideally, I'd like to have a release candidate of IR done sometime in 2015. There is a large emphasis on minimizing risk by reducing the amount of effort needed to bring IR to completion. Basically, **if IR takes longer than several months to complete, most likely it will NEVER be completed**.

Time is of the essence. As mobile platforms begin replacing desktop/laptops, the audience for IDLE will also be shrinking. IR is not a moonshot. Small steps will be a big win for IDLE and the Python community.

##Negative Features

To avoid feature-creep, here's a list of features that IR would **not** have:

- *Style checking* - The limited [[Real Time Lint]] tool would not include style or PEP 8 checking. 
- *New, advanced text editor features* - Such as bookmarking, a preview-pane (like Sublime Text has), etc.
- *Using non-standard library modules*
- *Adding graphics* - Such as inline image pasting that sikuli or DrRacket have. Images also add to disk space increase.

Adding these features could be done later, but would not be a priority for an initial version of IR.