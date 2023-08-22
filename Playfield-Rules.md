# The Step Cycle

The step cycle is the state machine that pops actions from the on-field units and handles the resulting mutations.

## Substep

A step is made up one or more substeps. A substep needs mutations or movements in the queue to do anything.

# Unit Tags

## Counterattack

Counterattack is a significant beneficial tag that allows a unit to automatically attack any attackers. The attack happens as if the unit were conflicting a space with another unit; that is, damage takes place in the same substep.

## Defender

Defender is a unit-defining detrimental tag that prevents the unit from attacking via movement.

Defender will probably be paired with Counterattack quite often.

Take a unit named Dave with Defender.

* If Dave tries to move to the space of a stationary unit, the movement is cancelled.
* If Dave tries to move and contest a space with another moving unit, the moving unit attacks Dave and Dave does nothing.
* If Dave tries to swap space with another moving unit, the moving unit attacks Dave and Dave does nothing.