June 25, 2015

    I'm using stale data when I check if an item can be added to a container.

    I forgot that I added the ability to synchronously call and object to get it's
    properties.

    Also, I could add transactions: "lock" all processes in PID order so that
    they can't update their properties, make a change, then unlock them.

          Fuzzy idea: have all the locked nodes synchronously call out to the
          locking process so that they can't answer any messages until they
          get a response.

          i.e. PID 1: "Everyone lock on me!"
                Connected PIDs call "tell_me_when_to_unlock" on PID 1
               PID one waits for ... oh, their calls.
               PID 1 would have to cast, then connected PIDs would have to cast back,
                   then PID 1 would have to cast again.
              This would make the objects FSMs: locked state or unlocked state
              Hmmm.

          If something pushes someone out of a room while they are trying to leave in an
          opposite direction they could think they have owner X while they actually are owned by
          Y.

    I could have a janitor / inspector process that checks if items are linked.
    OR, I could have linking processes like room exits.

    User <-- ParentChildLink --> Item

          Then we could just update the OwnershipLink to have a different Parent or Child