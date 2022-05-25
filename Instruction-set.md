eso2d has a small instruction set, described below

## Instruction Pointer Start (`@`)
Instruction pointer starts here. You should only have one per program.

## Selection Start (`_`)
Selection starts here. You should only have one per program.

## Invalid (anything not below)
Terminates the cursor.

## Terminate (`#`)
Terminates the cursor.

## None (` `)
Terminates the cursor.
Also used for determining the direction to turn the instruction pointer when turning.

## Path (`.`)
No-op instruction.

## Skip (`:`)
Skip the next instruction.

## Left (`l`)
Move the cursor's selection to the left.

## Right (`r`)
Move the cursor's selection to the right.

## Up (`u`)
Move the cursor's selection up.

## Down (`d`)
Move the cursor's selection down.

## Widen (`w`)
Increase the width of the selection (newly selected character is on the right side of the selection) unless it is already the size of the grid.

## Shrink (`s`)
Decrease the width of the selection (no longer selected character is on the right side of the selection) unless it is only one cell wide.

## Move (`m`)
Copy data from previous selection position to current selection position. If the selection is wider than one cell, it will overwrite the middle cells with new content. Does not erase the previous data.

## Increment (`+`)
Increment the number under the selection.

## Decrement (`-`)
Decrement the number under the selection.

## Split (`%`)
Create a new cursor as a copy of the current one. Turn one left, and the other right.

## Left Indicator (`<`)
Indicates alternate behavior to certain instructions.

## Right Indicator (`>`)
Indicates alternate behavior to certain instructions.

## Set (`=`)
Move instruction pointer forward and set all of the selection to the character under the instruction pointer. This character does not need to be a valid instruction. Optionally precede with Left/Right Indicator instructions to only set the left/right side of the selection.

## Conditional (`?`)
Move instruction pointer forward and compare all of selection to the character under the instruction pointer. This character does not need to be a valid instruction. Optionally precede with Left/Right Indicator instructions to only check the left/right side of the selection.

Certain characters have special behavior when checked:
+ `?N` checks if the selection is numeric.
+ `>?W` checks if the selection is at max width.
+ `<?W` checks if the selection is at min width.
