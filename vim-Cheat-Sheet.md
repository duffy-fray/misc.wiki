vim notes

Exit (w/o saving): esc, :, q, !, enter

Save : esc, :, w, enter

Go-to line 42:
<kbd>esc</kbd>, <kbd>4</kbd>, <kbd>2</kbd>, <kbd>shift</kbd> + <kbd>G</kbd>

Undo Command : u
Undo entire line : shift + U
Redo : ctrl + shift + R

Cursor movement
End of line : $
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


