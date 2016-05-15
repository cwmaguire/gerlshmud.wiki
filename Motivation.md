I'm an Erlang programmer by day and I was thinking at work about a previous project (erl_boids) that I could create a mud with a graph of processes that would propagate messages. So I decided to try it out. I don't place a lot of weight on leaving a legacy and I want to program something fun. As much as anyone would want to be lauded by fellow programmers for creating something useful and popular I don't there's any lasting satisfaction in it.

I've started several muds before and I usually quit once I've worked out the basics. This time I'm trying to create a framework that can host a wide variety of MUDs (fantasy, sci-fi, etc) and give the developer freedom from genre-specific constraints. Erlang, with its cheap processes and simple process communication still feels, after more than a year, like a great fit for a MUD.

[Zombunity](https://github.com/cwmaguire/zombunity-mud), written in Clojure  
Zombunity was about dispatching events to event handlers that would register for specific events. This was when I had a little more experience with Clojure and seems like a workable solution. I think I actually got a point where I could walk, look, get and attack.

[Clumsy](https://github.com/cwmaguire/clumsy), written in Clojure  
Clumsy was a very small, early attempt at a MUD in Clojure.

[Flexud](https://github.com/cwmaguire/flexmud), written in Java
Used Java's NIO (non-blocking IO). I don't really even know how this worked anymore.