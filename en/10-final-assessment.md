[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 10. Final assessment

This module is the last one on programming in the game "Berloga: Apiary Defence". In the
previous modules we learned the basics of the extended hierarchical state machine
programming language and gained experience of programming in "Apiary Defence" and beyond
it. Now you can move on by yourself: play the game up to the "Endless" level and further,
use the "Training Arena" to explore what the drone modules can do, solve complex tasks, and participate 
in tournaments and challenges.

Let us check how well you have mastered event-driven programming and state machine
diagrams. In this module we offer you the final task: *explore the behavior of an enemy
drone (for example, the "Ant") and describe its logic as a state machine diagram.*

![The "Ant" on the "Training Arena"](images/apiary-ant.jpg)

You need to draw the state machine diagram that controls the enemy drone. We suggest using
the same modules that you use when programming your own drones. After all, [Pasha Burov
created the cyber-insects](https://vk.ru/album-222900451_299486021) *(content in Russian)* from standard components.

Previously, we tried to reconstruct the logic of a program from the observed behavior 
of an agent only during our very first introduction to "Apiary Defence" ([Module 3](03-apiary-defence.md)). 
This activity is called *reverse engineering*, and it is widely used
in many fields. We will have to take the position of a research engineer, because we have
to gain knowledge about the system and how it is built.

To solve the task, you will need to carry out a number of observations and experiments on
the "Training Arena": what the basic logic of the "Ant" is, and how it behaves when it
detects enemies (which are now your drones). Once you have developed a prototype program,
you can even simulate the behavior of the enemy drone with your own drone by loading the
corresponding program into it.

## Solution walkthrough

![The reconstructed "Ant" program](images/ant-diagram.png)

Let us look in more detail at the stages we go through in reverse engineering, when we
reconstruct the logic of a state machine from the external behavior of an autonomous agent.

At the first stage, it is important to pick out from the observed behavior of the agent
some connections, regularities, and meaningful repeating blocks of behavior, behind which
there must be a certain logic of a program or a state machine. Here you can rely on a
number of research questions about the actions of the "Ant", for example:

- How does the "Ant" behave on an empty "Training Arena" (with none of our drones)?
- At what distance does it detect drones?
- How does it react to an enemy — does it really go for the nearest one? Does its behavior
  differ when it meets drones of different types?

To get answers to these questions, you will probably need to carry out experiments on the
"Training Arena".

Once we have recorded the regularities in the behavior of the "Ant" drone, we can move on
the second stage: picking out the key entities and relations of the state
machine that defines its work. First of all, this means formulating the states, or
operating modes, that define large blocks of the drone's behavior. For example, moving to
the base can be one such state. Another example is chasing a target and attacking it. 
You can already see the first hints of a hierarchy of nested states emerging.

State changes are related to occuring events. The analysis of the behavior of
the "Ant" can be turned into obvious triggers that cause a change of state, for
example, detecting an enemy or destroying it.

Finally, the third stage is expressing the resulting mental picture in a scheme — a state
machine diagram. All the proposed states, the external and internal transitions with their
triggers, and the related actions can now be described according to the rules of HSM: by
naming the states and using the modules — commands and events — of "Apiary Defence".

![The "Ant" diagram](images/ant-handmade-diagram.jpg)

You can also use the "Training Arena" to simulate the "Ant" state machine loaded into an
"Autoborder" and thus verify how accurate the proposed solution is.

Having figured out the "Ant", you can answer the question of how the state machine diagram
of the basic enemy drone differs from the diagrams of other drones with more sophisticated
tactics that you met on the hard levels of the game. Different kinds of drones (the
"Bombardier Beetle", the "Wasp", or the "Rhino") and their special tactics (the
"destroyer", the "hunter", the "ram") can also be chosen on the "Training Arena". You can
try to reconstruct their state machines too, to understand exactly how they differ.

## Notes for the teacher

The most interesting part of any assessment is interpreting its results. Let us see how
the teacher can run the assessment properly and interpret its results.

There are two ways to run the assessment.

- *Assessment on paper*. The participants are asked to draw a state machine diagram on a
  sheet of paper, a flip chart, or a board. Pro: wide possibilities, the imagination is not
  limited by the interface. Con: there is no way to test the program in action, only to
  discuss the diagrams.
- *Assessment on the "Training Arena"*. The participants use the "Training Arena" not only to study
  the enemy drones but also to simulate their behavior. Pro: you can check whether the
  hypotheses are correct. Con: the participants' answers will be more predictable, because
  they will be tempted to take the default program as a basis, the default name "`State`" may
  be used instead of meaningful state names, and so on.

The interpretation of the assessment aims to understand how well a participant has
mastered the language of state machines and can express the work of a complex autonomous
system in this programming language using the event-driven approach. The assessment
results can be interpreted in two stages.

1.  Examine the *elements of the diagram* proposed by the participant:

    - How the *states* are represented in the diagram: presence of names, relation of the names  
to the internal logic of the states, and appropriateness of state nesting.
    - Which *events* are used: correspondence of triggers on the transitions to the states,  
correctness of guard conditions, absence of conflicts between transitions triggered  
by the same events, and introduction of new events not present in the program  
(if the diagram is drawn on paper).
    - Correctness of the *actions* in the diagram (in the entry or exit behavior of the states  
or on the transitions, in line with the module structure of the drone) and their semantic fit with the states.

2.  Analyze the *diagram as a whole*:

    - Preservation of the logic of event-driven programming: actions and changes happen  
when events occur, not one after another as in a flowchart.
    - Use of the state hierarchy to single out the general actions of the drone in the program.
    - Completeness of the diagram in terms of starting the work and reaching the result.
    - Correct connectivity of the diagram, with no unreachable states or "dead ends".

Each of these points is backed by the content of our course. For example, if the
participants of the assessment have a poor command of states or events, you can go back to
the corresponding module of the course.

But a truly full command of the language of state machines comes when you go beyond the
game, which we will talk about in the next modules.
