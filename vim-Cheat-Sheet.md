# vim notes



## Quick-Reference

**Show line numbers**
<kbd>esc</kbd>,<code>:set number</code>,<kbd>return</kbd>

**Hide line numbers**
<kbd>esc</kbd>,<code>:set nonumber</code>,<kbd>return</kbd>

**Force Quit (exit without saving):**
<kbd>esc</kbd>, <code>:q!</code>, <kbd>return</kbd>

**Save:**
<kbd>esc</kbd>, <code>:w</code>, <kbd>return</kbd>
 
**Go-to line 42:**
<kbd>esc</kbd>, <code>42</code>, <kbd>shift + G</kbd>

**Find:**
<kbd>?</kbd>, <code>text</code>, <kbd>n</kbd> (Hitting <kbd>n</kbd> will bring you to the next instance, <kbd>N</kbd> for the previous instance)

**Undo most recent:**
<kbd>esc</kbd>, <kbd>u</kbd>

**Undo entire line:**
<kbd>shift + U</kbd>

**Redo:**
<kbd>esc</kbd>,<kbd>ctrl + shift + R</kbd>

## Cursor movement
**End of line:**
<kbd>$</kbd>

**End of current word:** 
<kbd>e</kbd>

**Beginning of next word:**
<kbd>w</kbd>

**More Resources:**
[All the right moves](http://vim.wikia.com/wiki/All_the_right_moves)

## Insert / Delete
**Insert at cursor:**
<kbd>i</kbd>

**Insert at end of line (Append):**
<kbd>a</kbd>

**Delete Character:**
<kbd>x</kbd>

**Delete entire line:**
<kbd>d</kbd>,<kbd>d</kbd>

## Deleting w/ `Operator, [number], Motion:`
Delete operator : <code>d</code>
 * Delete Motions:
   * through beginning of next word : <code>dw</code>
   * through end of current word : <code>de</code>
   * through end of line : <code>d$</code>
   * through end of next two words : <code>d2e</code>


## Clipboard:
**Cut and paste:**
 * Position the cursor where you want to begin cutting.
   * Press <code>v</code> to select characters (or uppercase V to select whole lines).
   * Move the cursor to the end of what you want to cut.
   * Press <code>d</code> to cut (or <code>y</code> to copy).
   * Move to where you would like to paste.
   * Press <kbd>shift + P</kbd> to paste before the cursor, or <kbd>p</kbd> to paste after the cursor.
 * Copy all to clipboard
gg"*yG

Explanation:

gg to get the cursor to the first character of the file
"*y to start a yank command to the register * from the first line, until...
G to go the end of the file

## intelliJ plugin
[ideavim](https://github.com/JetBrains/ideavim)

:%s/foo/bar/g
Find each occurrence of 'foo' (in all lines), and replace it with 'bar'.
:s/foo/bar/g
Find each occurrence of 'foo' (in the current line only), and replace it with 'bar'.


