[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 4. States

In this module, we move on to studying the state machine programming language. The very
first element we will study is the *state*. A state machine is essentially a set of
possible states and the rules of transition between them.

## What states are

A **state** is a mode of a system's operation in which certain actions are performed. In
"Apiary Defence", a drone can be in one of several states: searching for an enemy,
attacking it, etc. We also meet states in the devices around us: a washing machine has
operating modes, and a laptop can go into sleep mode.

At any moment, a program can be in only one state at each level of the hierarchy. States
can change depending on the situation the drone or the laptop is in. Like an automaton, a
state machine transitions between states when certain *events* occur. This approach to
programming is called *event-driven*.

![The program of the retreating "Stapler"](images/stepler-program-retreat.png)

In the previous module, we created a program with a retreating "Stapler" in "Apiary
Defence". Let us look at the states a drone programmed this way can be in. In a state
machine diagram, a state is drawn as a rectangle with rounded or cut corners. Each state
has a header with its *name*. This program has four such rectangles — "`Scan`", "`Combat`",
"`Approach`", and "`Attack`" — which are its four possible states. The initial state is marked by
the *initial pseudostate*, a dot with an arrow, which the game shows as the entry marker: 
this program starts by entering the "`Scan`" state.

Inside each of these states, you can describe the possible *events* and *commands* that
work only in this state. For example, in the "`Scan`" state the drone searches for the enemy
nearest to it. If an enemy is found, the drone goes to the "`Approach`" state and starts
moving toward the enemy. As soon as the enemy enters the range of the weapon, the drone
goes to the "`Attack`" state and starts attacking the enemy while retreating at the same
time, since we added this function to the original program.

![State machine diagram of a microwave with a grill](diagrams/4/microwave.svg)

Let us look at another example, not from "Apiary Defence", the program of a microwave with
a grill. This program also has four states: "`Heating`", "`Grilling`", "`Baking`", and
"`Door open`". In this diagram, the initial state is "`Heating`"; right after entering it, the
state machine goes to the "`Grilling`" state. If the door is opened and the corresponding
trigger ("`OPEN_DOOR`") occurs, the heater is switched off for safety. Note that the
"`Grilling`" and "`Baking`" states are inside the "`Heating`" state; this is called a *state
hierarchy*. It means that "`Heating`" is a parent (*composite*) state, and "`Grilling`" and
"`Baking`" are its child states. When a state machine is in a child state, it is also in its
parent states at the same time.

## State hierarchy

![Hierarchical state machine of a smart greenhouse](images/greenhouse-hsm-text.png)

Let us look at one more example of a hierarchical state machine: the program of a smart
greenhouse. The diagram describes two parent (composite) states: "`Day`" and "`Night`". These
states contain child states. Thus, the "`Day`" state contains the "`Moderate`" and "`Hot`"
states. In the "`Day`" state, the greenhouse controller monitors the temperature and,
depending on the thermometer readings, transitions between the child states, each with its own
commands: in the "`Moderate`" state, the window must be opened halfway and the fan turned
off, and in the "`Hot`" state, the window must be opened fully and the fan turned on. In the
same way, the greenhouse controller changes the child states at night, based on the
moisture level readings.

Recall that while the state machine is in a *child* state, it also remains in the *parent* state.
Therefore, the sequence of the greenhouse controller's states may look something like this:

> "`Day::Moderate`" → "`Day::Hot`" → "`Day::Moderate`" → "`Day::Hot`" → "`Day::Moderate`" →
> "`Night::Waiting`" → "`Night::Watering`" → "`Night::Waiting`" → "`Day::Moderate`" → …

## Debugging

When programming state machines, it is important to understand which state the system is
in at every moment. In "Apiary Defence", you can use an indicator for this — the "`LED`" module.

### Problem
> Change the drone's default program so that a green indicator (LED) turns on while the
> drone is in the "`Scan`" state, and a red one when it transitions to the "`Attack`" state.

### Solution walkthrough
To do this, on entering the state, run the "`TurnOn()`" command of the "`LED`"
module, choosing the desired color as its parameter. And on exiting the state, run the
"`TurnOff()`" command of the "`LED`" module. Do not forget to turn the LED off,
so that the program works correctly! The figure shows how tracking a drone's state with
LEDs of special colors can look in the game.

![The "Autoborder" program with an LED indicator](images/autobortnik-led-program.jpg)
![Debugging drone states with LEDs](images/apiary-led-debugging.jpg)

This approach is often used in programming and is called *debugging*. Debugging a program
means tracking what exactly the program does to make sure that it works the way the
programmer intended. In fact, this is how we bring our ideal ideas of how the program works
into line with its real execution. We suggest that you use this in your work in the next
parts of the course and when solving more complex problems.

## State names

In the programs we have looked at, all states had **names**. In state machines, this is a
mandatory requirement, since names let us tell states apart by their meaning. Names can be
given in all advanced programming languages — to functions, variables, objects. This is one
of the most fundamental relations in programming — between "what it is" and "how it
works" — which E. Dijkstra, one of the founders of computer science, called *"an oscillation
between 'representation' and 'what it stands for'"*. The name of a variable or of a state
in a state machine, together with the meaning behind it, is the simplest *model* of the
reality that the programmer hides behind this name. Thus, the state name "`Scan`" or "`Day`"
implies a certain behavior of a virtual or real system while it is in this state.

In a state machine, names must be *unique* at each level of the hierarchy. This is not just
a requirement of the standard; it is a way to keep the program clear, to be able to
understand the logic of its work at a glance. That is why in "Apiary Defence" we strongly
recommend renaming newly created states from the default "State" to the name
that best describes the drone's work in the new state.

## Notes for the teacher

Let us highlight the points that are most important for the teacher. The module was devoted
to the basic concept of state machines — the *state*. On the one hand, a state is a part of
a diagram that has a digital (a graph vertex) or a material (a rectangle on paper)
embodiment. But what matters for us is that a state is an *ideal representation*
describing some work, a stage of controlling the system.

![The connection between the state machine diagram and the drone's working
process](images/state-and-drone-process.png)

Controlling drones is connected with their actions in the game. A programmer needs to see
and keep this connection between the ideal representation of a state and its embodiment in
the drone's actions in the game.

How does an ideal representation emerge? In programming languages, the simplest way of
*modeling* reality is choosing the name of a variable or a function. It establishes a
relation between an element of the program and the expected actions of the program with
respect to the real world that the program affects. Thus, a variable holds ideal
representations of the world, which will be embodied when the program is used. We do the
same when we name the states in a state machine.

To give a state a name, you need to imagine the whole work of the drone, its "life cycle"
in the real or virtual world, the *process of controlling* the drone, and then to single
out some meaningful part of it. This part will become a named state. Different bases can
be used for singling out states, for example:

- a state is an internal quality of the drone (`"hit"`, `"repaired"`, etc.);
- a state is the current actions of the drone (`"scan"`, `"combat"`);
- a state is the drone's orientation toward something in the future (`"waiting"`, `"ready"`);
- and others.

Whatever approach is chosen, we, as programmers, must be sure that when the drone's state
machine is in a particular state, the drone is in this *mode of operation* and does exactly
what is expected of it at that moment. The game "Berloga: Apiary Defence" lets you
regularly switch between the virtual world with the acting drones and the program, thus
seeing this connection or creating it — in fact, going many times through the cycle we
talked about in [the first module](01-game-to-cps.md): control → modeling → programming →
control → …

How can we help students reach this kind of work with ideal representations?
This requires separating three modes of joint work of a group of students (individually or in teams):

1.  Programming and control — creating programs and verifying them in the virtual world
    (working at the computer, in the game);
2.  Schematization — thinking things over and internal discussions in the case of teamwork,
    recording the results in drawn schemes (working with drawings and schemes);
3.  Discussing versions — comparing the schemes of different participants, finding the
    differences, and generalizing (joint work with a common board and communication space).

The teacher must maintain each of these modes of work. In programming, the teacher needs to
create focus on the content and the way of creating programs and to consult the
participants individually on difficult points. In schematization — to help them hold and
express their own thoughts and choose a way to denote them. In discussing versions — to
create a shared space not of criticism but of understanding and holding complexity,
including through special questions about the variants of schemes proposed by the
participants.

This means that, along with programming itself, in this course we will learn ways of
formulating ideas and modeling, expressing thoughts, drawing schemes, and discussing
different views on the system and its control. This is what builds the genuine abilities
and culture of a future programmer.
