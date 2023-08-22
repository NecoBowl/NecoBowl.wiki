# The Step Cycle

The step cycle is the state machine that pops actions from the on-field units and handles the resulting mutations.

It goes through the following process:

(1) Pop actions from the action stack of each unit on field. Add their results to the movement/mutation queues.

(2) Check for pre-movement mutations (e.g., Pusher units check the space in front of them at this point) and add them to the movement/mutation queue.

(3.1) Run the `PreMovementMutate` event on all mutations in the queue.

(3.2) Run the `Prepare` event on all mutations in the queue; events can opt to cancel themselves here (e.g. Death mutations will cancel themselves if there is another Death mutation with the same subject in the queue).

(3.3) Invoke the passes on all mutations in the queue.

(3.4) Add to the mutation/movement queue any mutations returned by the `GetResultantMutations` of each mutation in the queue.

(3.5) For any unit trying to move to an out-of-bounds space, cancel their movement.

(3.6) **Collision Resolution**

(3.6.1) Find all space swaps in the queue (that is, instances where, given movements $A$ and $B$ which exist in the movement queue, $A.Destination = B.Source$ and $B.Destination = A.Source$). Perform conflict resolution for these exchanges.

(3.6.2) Find all space conflicts in the queue (that is, instances where two movements in the queue share a $Destination$). Perform conflict resolution for these conflicts.

(3.6.3) **TODO**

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