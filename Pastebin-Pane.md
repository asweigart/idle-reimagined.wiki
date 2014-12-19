The pastebin pane provides a way for users to post their code online to make it easier for others to collaborate with them. I envision a simple pastebin service being maintained by python.org. See [[Pastebin Feature]].

The pastebin pane is accessible through Help > Paste to Pastebin

## Design

    +-----------------------------------------------------------+
    | Pastebin                                              [X] |
    | Text to paste to online pastebin:                         |
    | +-------------------------------------------------------+ |
    | | Prepopulated from tab or selection                    | |
    | |                                                       | |
    | |                                                       | |
    | |                                                       | |
    | +-------------------------------------------------------+ |
    | Paste name: [My pasted code____________________]  [Paste] |
    |                                                           |
    | [Name   ][Link   ][Timestamp][Size  ][    ][    ][      ] |
    | |...     ...       ...        ...     Copy  Open  Delete| |
    | |...     ...       ...        ...     Copy  Open  Delete| |
    | |...     ...       ...        ...     Copy  Open  Delete| |
    | |...     ...       ...        ...     Copy  Open  Delete| |
    | |...     ...       ...        ...     Copy  Open  Delete| |
    | +-------------------------------------------------------+ |
    +-----------------------------------------------------------+