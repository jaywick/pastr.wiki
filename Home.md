##Advanced copy/paste methods

Please check the `Events.cs` class to see which hotkeys invoke which operations.

###Push
Copies X and pushes to stack with oldest item lost

    select X, push A B C D  =  X A B C

Shortcut: <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>C</kbd>

###Shunt
Same as `Push` but X is cut

    select X, push A B C D  =  X A B C, selection cleared

###Poke
Copies X and overwrites youngest item in stack

    select X, poke A B C D  =  X B C D

###Pop
Pastes youngest item then removes it from stack

    pop A B C D  =  B C D, pastes A

###Peek
Pastes youngest item with no change to stack

    peek A B C D  =  A B C D, pastes A

##Stack manipulation

###Drop
Removes youngest item from stack

    drop A B C D  =  B C D

###Expire
Removes oldest item from stack

    expire A B C D  =  A B C

###Swap
Swaps youngest and second-youngest items in stack

    swap A B C D  =  B A C D

###RotateRight
Move items up closer by 1 to youngest item, and move youngest item to where oldest was

    rotateright A B C D  =  B C D A

###RotateLeft
Same as `RotateRight` but in the opposite direction

    rotateleft A B C D  =  D A B C

###Reverse
Reverses order of items

    reverse A B C D  =  D C B A

###Wipe
Removes all items in stack

    wipe A B C D = {}

###Pinch
Remove all items in stack except first

    pinch A B C D = A
