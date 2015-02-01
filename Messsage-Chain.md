Messages are typically {attempt, {Command, argument1, ..., argumentN}, Procs}.

Procs is {Done, Next, Subs}.

Done is the list of processes that have allowed this message to pass (and that we don't want to send the message back to, creating a cycle.)

Next is the list of processes that still need to get this message (if it keeps succeeding).

Subs are all the processes that have subscribed to get the result of the message chain.

If the message succeeds or fails then the failing process or the last process will send the result to every subscriber. This would allow a room to report that someone left, or tried to leave, or that a player picked up an item or failed to pick up an item, etc.