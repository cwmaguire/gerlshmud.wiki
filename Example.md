There is a working example in erlmud_world and I've put some instructions in the README, but here's an example of what happens anyway.

Objects:

room1(player1, sword1) <-n- exit1 -s-> room2

where:

* room1 contains player1 and sword1
* room1 has an exit south (s) to room2
* room2 has an exit north (n) to room1

If we use a gen_server:cast to any of these objects (for now) with the message {move, player1, s} then
that process will propagate that message:

gen_server:cast(player1, {move, player1, s})

player1 will grab all of its connected processes (found in #state.props), put them in a list
and send the message to the first one, along with the list and player1's current room:

gen_server:cast(sword1, {attempt, {move, player1, room1, s}, [room1]).

sword1 is the first process player1 found.
[room1] is the list of processes that sword1 should pass the message onto unless
sword1 chooses to block it and return {fail, Reason}.

sword1 decides that it has no reason to block player1 from going 's' and passes the message to room1:

gen_server:cast(room1, {attempt, {move, player1, room1, s}, []).

sword1 didn't have any attached processes that hadn't seen the message so the list of processes for room1 to pass the message onto is empty. room1 will send it out to any processes that it knows about so the empty list doesn't stop the message.

This continues until exit1 receives the message. exit1 knows that it connects room1 to room2 with 's'. (It also connects room2 to room1 with 'n', but that is irrelevant in this case and not strictly necessary.)

Since exit1 knows that 's' from room1 leads to room2, exit1 rewrites the message to be {move, player1, room1, room2} and resends it back to player1 to start a new chain of messages:

(Note that because we're casting messages and not waiting for a reply player1 has no idea that the message has been changed and doesn't care because it isn't waiting for a return message; it just fires and forgets.)

gen_server:cast(player1, {attempt, {move, player1, room1, room2}, []).

Now we go through the whole chain again passing the message to sword1, room1, exit1, room2. If no one returns a {fail, Reason} message then the last process to receive a message sends a {succeed, {move, player1, room1, room2}} message back to everyone who registered an interest in the result. player1 will definitely be interested so player1 receives back a success message.

player1 sent out a {move, player1, s} and later receives {succeed, {move, player1, room1, room2}}.

These two events are completely unrelated as far as the code for player1 is concerned.

player1 handles a {succeed, {move ...}} event by "moving" itself from room1 to room2. This involves sending {remove, room1, player1} and {add, room2, player1} messages as well as setting the {room, _} property of the player to room2.

Along the way, while changing a relative move to an absolute move or while moving, any process could throw a wrench in works to prevent the player moving:
* an item that prevents the player from using that exit (e.g. metal that sets off a metal detector)
* an enemy that prevents the player from leaving the room
* the room itself prevents the player from leaving (e.g. dense jungle, giant magnet, etc.)
* the exit doesn't allow the player through (e.g. locked door, subway turnstyle)
* etc.

Also, any process can turn a message into something else. Other than deciphering relative move commands I haven't thought of any other uses for this or situations that might require it.

If no process changed the relative {move, player1, room1, s} message into an absolute {move, player1, room1, SomeOtherRoom} message then player1 would eventually (because it subscribed to the result) receive back a "success" message for {move, player1, room1, s}. player1 will interpret this as a failure to find an exit linking room1 to another room via 's'.

"Subscribing" simply means adding a process to the list of subscribers that is passed along with the message.