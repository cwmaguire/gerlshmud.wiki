The messaging logic treats the objects as an acyclic, directed graph: all messages go one way and they never form a loop.

Messages are typically {attempt, {Command, argument1, ..., argumentN}, Procs}.

Procs is a record containing: Room, Done, Next, Subs.

Room is the first room that the message encountered. No message can (currently) travel the graph of objects without first getting to a room (which is then connected to other rooms via exits). Once we encounter the room we store it so that connected exits can ignore the message (and not propagate it further) if they aren't attached to the "source" room.

Done is the list of processes that have allowed this message to pass (and that we don't want to send the message back to, creating a cycle.)

Next is the list of processes that still need to get this message (if it keeps succeeding).

Subs are all the processes that have subscribed to get the result of the message chain.

If the message succeeds or fails then the failing process or the last process will send the result to every subscriber. This would allow a room to report that someone left, or tried to leave, or that a player picked up an item or failed to pick up an item, etc.