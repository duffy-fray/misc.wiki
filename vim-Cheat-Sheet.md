# vim notes

## Quick-Reference
**Force Quit (exit without saving):**
<kbd>esc</kbd>, <code>:q!</code>, <kbd>return</kbd>

**Save:**
<kbd>esc</kbd>, <code>:w</code>, <kbd>return</kbd>
 
**Go-to line 42:**
<kbd>esc</kbd>, <code>42</code>, <kbd>shift + G</kbd>

**Find:**
<kbd>?</kbd>, <code>text</code>, <kbd>n</kbd> (Hitting <kbd>n</kbd> will bring you to the next instance)

**Undo most recent:**
<kbd>esc</kbd>, <kbd>u</kbd>

**Undo entire line:**
<kbd>shift + U</kbd>

**Redo:**
<kbd>esc</kbd>,<kbd>ctrl + shift + R</kbd>

## Cursor movement
**End of line:**
<kbd>$</kbd>

End of current word : e
Beginning of next word : w

Insert @ cursor : i

Insert @ end of line (Append) : a
Delete Character : x
Delete entire line : dd

Deleting w/ Operator, [number], Motion:
Delete operator : d
Delete Motions:
 through beginning of next word : operator , w
 through end of current word : operator , e
 through end of line : operator + <kbd>$</kbd>
 through end of next two words : operator , 2 , e


Copy/Paste:
Cut and paste:
Position the cursor where you want to begin cutting.
Press v to select characters (or uppercase V to select whole lines).
Move the cursor to the end of what you want to cut.
Press d to cut (or y to copy).
Move to where you would like to paste.
Press P to paste before the cursor, or p to paste after.


