Some states are not triggered by any automated event.

To control these states, you run the programmable block with one of the following commands:

### `activate [state]`
Sets the state as enabled, even if it already is.

### `deactivate [state]`
Sets the state as disabled, even if it already is.

### `toggle [state]`
Intelligently swaps the state, depending on it's current value.

## Usage
Create a button or hotkey binding and assign it the "Run..." option for the SSM programmable block, then enter the command as needed above.

Note that due to the way the state polling works, there may be a short delay before your state takes effect.

## Supported states.

### Battle Stations `battle`

This will put the grid on lockdown (closing all doors), disable non-tactical lighting and change all tactical lighting to flashing red.

### Self Destruct `destruct`

Ship boarded and need to scuttle? Activating this state will start a 3 minute countdown on all Warheads on the grid with the `selfdestruct` function.

If a countdown is already in progress, it will synchronise any new warheads to the lowest countdown timer.

LCD Panels will display the time remaining until the Grid destroys itself, time to abandon ship!