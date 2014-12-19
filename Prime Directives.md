The prime directives are the guiding principles behind the design of IR. They form the general mission statement of the project.

## Prime Directives

1. IR is designed not for experienced developers or those new to Python, but specifically for those new to programming.
1. IR will be a modification of the existing IDLE codebase.
1. IR is fully-featured offline, but also has features for finding help or sharing code online.
1. "Simple is better than complex."

I've simplified the Prime Directives with the decision of using the existing IDLE codebase. (See [[Why Use the Existing IDLE Codebase?]]) A few corollaries to keep in mind follow from them: 

1. IR is meant to be a drop-in replacement of IDLE, and be installed with the default Python installer. Making it possible for IR to be adopted by Python leads a lot of the technical decisions behind it.
1. IR's code will use the tkinter GUI toolkit, because it's the one bundled with Python.
1. IPython Notebook already exists. Eclipse PyDev already exists. The goal of IR is not to make yet another IDE with sophisticated features, but improve the default IDE that comes with Python specifically for a non-technical, new-to-programming audience.
1. IR will be made for Python 3. Backwards compatibility with Python 2 is a low priority.
