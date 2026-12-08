---
'@timlassiter11/yatl-ui': patch
---

`yatl-dialog` (and `yatl-confirmation-dialog`) no longer run off the screen when their content is taller than the window. The dialog now stays within the window's height and its body scrolls, with the header and footer actions kept in view. Before, the dialog grew past the top and bottom of the window with nothing to scroll, so its footer buttons could not be reached.
