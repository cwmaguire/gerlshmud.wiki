I've been learning a little bit about rules engines and the Rete algorithm. It seems like Gerlshmud is a rules engine. By entering MUD commands a user is proposing a fact. The MUD consists of a graph of processes that all have rules. The proposed facts are propagated through the process nodes, which apply their rules to the fact, until the facts are re-sent, succeed or fail. Process nodes can subscribe to facts. If a fact succeeds or fails, subscribed nodes will be notified. Upon notification of a success or failure each process node will apply a further set of rules to see how this fact modifies the world. 

Each process has a subset of both the rules and the facts. For instance, a door in the MUD will have facts about that door (e.g. open/closed, locked/unlocked) and rules that pertain to doors (e.g. can't open if locked). Another door may share the same rules but have a different set of facts: a MUD where opening one door opened _all_ doors might be interesting, but I'm going to start with doors opening and closing independently.

Facts:

* are updated to have missing information
  * these are resent through the graph as new facts
* can be failed if something negates the fact
  * e.g. if someone proposes an "open the door" fact the door rules can fail that fact
* can succeed
* can be modified
  * e.g. change a hit or dmg roll as it flies by
* are subscribed to

Types of rules:

* attempt rules
  * determine if a fact can affect the world
* succeed & fail rules
  * determine what happens to the system when a fact succeeds/fails
  * objects have to subscribe to facts in order to be notified of their success/failure

An example of a failing fact would be if a player proposed the fact "open door" but the door was locked. The process handling the rules for that door would fail the proposed fact and the fact wouldn't change the world.