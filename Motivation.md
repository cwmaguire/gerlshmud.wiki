I'm an Erlang programmer by day and I was thinking at work about a previous project [erl_boids](https://github.com/cwmaguire/erl_boids). Erl_boids uses a bunch of processes that each affect the world independently. I figured that I could create a MUD with a graph of processes that would model the way real world objects respond independently to events.

Linus Torvalds said in a [TED Talk](https://www.youtube.com/watch?v=o8NPllzkFhE) that he always wanted to work on something meaningful. I think that's great, but I don't place a lot of weight on solving problems as a hobby or leaving a legacy. I work on something that helps the world during the day and during my off hours I want to program something fun. As much as anyone would want to be lauded by fellow programmers for creating something useful and popular I don't believe there's any deep or lasting satisfaction in fame or applause.

Experimental, fun programming helps me continue learning more than problem-solving programming. The two often intersect but as soon as I stop learning, and enjoying learning, I need to feel free to abandon a project. If I didn't feel that way I never would have moved on from Java to Clojure and then to Erlang. I'd still be stuck with a clumsy concurrency framework, heavy ceremony and not-really-OO.

I've started several muds before and I usually quit once I've worked out the basics. That is, once it stopped being a challenge. This time I'm trying to create a framework that can host a wide variety of MUDs (fantasy, sci-fi, etc) and give the developer freedom from genre-specific constraints. Erlang, with its cheap processes and simple process communication still feels, after more than a year, like a great fit for a MUD. I'm hoping that I can create a couple of small, wildly different MUDs to prove out the flexibility of Erlmud. I'm guessing it will stop being fun by then or I'll move on to a different language, maybe Go.

[Zombunity](https://github.com/cwmaguire/zombunity-mud), written in Clojure  
Zombunity was about dispatching events to event handlers that would register for specific events. This was when I had a little more experience with Clojure and seems like a workable solution. I think I actually got a point where I could walk, look, get and attack.

[Clumsy](https://github.com/cwmaguire/clumsy), written in Clojure  
Clumsy was a very small, early attempt at a MUD in Clojure.

[Flexud](https://github.com/cwmaguire/flexmud), written in Java
Used Java's NIO (non-blocking IO). I don't really even know how this worked anymore.