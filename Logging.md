July 18, 2015

     I can only pick one class per tag. How can I hide any group
     of log lines by either stage, module or event?
          - use multiple spans, which are inline, each with a class

July 16, 2015

    I'd like to try out some logging ideas:

          - HTML, CSS, JavaScript
              - show/hide based on message type
              - colour code based on message type, arguments
              - indent different messages
                   - have a column for times
                   - have a column for message count
                   - have a column for various other counts or states (e.g. num of processes)
              - basically just lots of formatting options

          - Register all objects using a generated name
          - Look up processes at log time and log their registered name

          - I could log a ton of extra stuff, basically everything, if I could
            hide it in the log page:
              - object properties
              - times
              - counts

    - Basically, I want to create a view of the system at any given time.
          - Record the world and play it back.
              - object graphs would be cool: show objects blinking in and out of existence,
                show their properties changing.

              - I could store the properties of _EVERY_ object when something is logged
                that way I have a snapshot of the entire graph at each moment.

                   - I could show which objects are currently sending which messages.

     What do I need to debug this?
          I need to know _everything_, but I need to be able to
          limit it.

     Lines will be divs
     Columns will be spans .. nah, won’t line up
          Oh, they will if I set their “left” property manually

     Each stage (attempt, succeed, fail), action and perhaps pid
     will have it’s own colour. e.g. attempt is blue, succeed is green,
     fail is red. Maybe some combination of shading and border.

     Eventually I could add icons if it would help: a stickman for a
     character, a sword for a sword, arrow for movement, etc.

     Line 1:
          Count, Millis, FromPid, FromName, ToPid, ToName, Stage, Action
     Line 2:
          Params (names looked up from index)
     Line 3:
          Props (names looked up from index)
     Line 4:
          Room from #procs (name looked up from index)
     Line 5:
          Next (names looked up from index)
     Line 6:
          Done (names looked up from index)
     Line 7:
          Subs (names looked up from index)

          A show/hide checkbox will allow hiding of every column in line 1
          as well as each line individually.

          A show/hide checkbox will allow hiding or showing messages
          from or to each pid.

          A show/hide checkbox will allow hiding each stage: attempt, succeed, fail

          A show/hide checkbox will allow hiding messages from each log level
          individually. This is for events that are within a module and don’t involve
          sending a message:
               [ ] debug
               [x] info
               [ ] warning
               [x] critical
          Each log level will have it’s own coloured and outlined box

     Example: (not in lines, just example values)

          45     // count
          574   // millis
          <0.30.0>,
          character_pete_<0.30.0>,
          <0.53.0>,
          room_<0.53.0>,
          [{item, sword_<0.30.0>}, {body_part, hand_of_pete}, …]
          attempt,
          move,
          character_pete_<0.30.0>, room_<0.64.0>, e    // pids looked up, other params raw
          room_<0.53.0>,     // room in #procs
          [item_sword_<0.30.0>, body_part_head_<0.32.0>, exit_n_s_<0.45.0>]  // done
          […] // next
          […] // subs

     Gut check: what problem am I trying to solve?

          When I’m reading through the logs I’m usually looking for a particular
          flow. e.g. what were all the messages to object X or what attempts
          were there. This will allow me to narrow the vast amount of data down.
          I can also format things so I can quickly find what I’m looking for.
