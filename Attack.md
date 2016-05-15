July 5, 2015

     Maybe have the behaviour that kicks off counterattacks track what
     attacks are already in progress.

July 4, 2015

     Counterattack - someone attacks a zombie and the zombie
     attacks back. What if the zombie is already attacking something?
     We could have the zombie decide who to attack but for now I think
     the zombie should just keep attacking whatever it’s already attacking.

     How do we know if the zombie is already attacking something?
     We can send out {attack, self(), Target} but how do we tell if that's
     a counterattack or a spontaneous attack?

     I can probably come up with something where a particular combo
     of source and target values means “counterattack” but that seems
     goofy.

     Maybe an attack manager?

June 19, 2015

    We attempt a hit and it succeeds
    Then we attempt to calculate damage and that succeeds
    Now what?
          Attempt to apply damage?

          Attack: "Hey everyone, did the attack with the sword hit?"
          Everyone: "Yup"
          Attack: "Great, how much damage did we get?"
          Everyone: "Three points!"
          Attack: "Terrific, can we apply that damage?"
          Everyone: "Yes"
          Target: "Ouch."

June 18, 2015

    Attack as process

    Fight?

    e.g. p1 -> p1f -> f <- m1f <- m1

          where p = player,
                     m = mob
                     f = fight

    or
         p  ->  pf
           \        \
           mf <- m

          Where player has "player fight" attacking mob and mob has "mob fighter" attacking player

              "fighter" processes would need to make sure they checked range
              before succeeding.

              Maybe "packets" should have a TTL so they can go beyond 1 room?

     An attack must be self sufficient:
          - chance to hit
          - damage calculation
          -

     Attack story
          - I approach the venomous snake with my sword drawn
          - The snake darts and me and I dodge to the side countering
            with a sword stroke
               - why does the snake strike
               - how often does it strike
               - what are the factors that determine if it bites me
          - The snake lunges at me and manages to bite my arm but it
            doesn’t pierce my armor
               - how would the snake know that I have armor?

     Testing
          How would I test this?
          What needs to happen?
               An attack process needs to start
               The attack needs to send out a message to attack something

     The attack could send out base values and each process that heard
     the message could modify the values.
          The attack process could just send a message to the player telling
          the player to attack.
               “hey player, attack!"
          How would the attack know when to stop?
               If the player moved or the target moved then the attack
               would hear about it.

     Multiple parallel attacks:
          e.g. two swords, punching & kicking

          When the player or AI attacks they start an attack for each
          “wielded” weapon. The player/AI can choose which “weapons"
          are wielded at any time.

          I’m thinking of a {wielded, [Sword, Fist, SpikedBoot]} type
          property for weapons. Each will have an attack speed and the
          user could even prioritize them with ratios.

               e.g. {wielded, [{Sword, 3}, {LeftFist, 1}]}
               For every three Sword attacks there would be 1 attack with the
               left fist.

               Not sure if I would just have a sequence run by one attack
               process, or have multiple attack processes with some complicated
               timing.

               In the limited “swords and fists” situation we probably wouldn’t have
               parellel attacks but as soon as you get into ships, robots, spells,
               familiars, etc. then you could quite easily have a hundred different
               things attacking.

               The problem with calculating … well, we could just … no, we don't
               know how long each thing will take to attack until it’s finished it’s attack
               (I don’t think). We could adjust the timing as we go: the LeftFist
               doesn’t attack until the Sword has had three times as many attacks.
               Yeah, that seems reasonable.