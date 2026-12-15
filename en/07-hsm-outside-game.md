[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 7. HSM outside of "Apiary Defence"

In the previous modules we have already shown examples of state machine diagrams that do not
come from "Apiary Defence": the programs of a microwave with a grill, a smart greenhouse,
and others. In this module we will work in more detail with examples of state machines for
autonomous systems, without using a computer at all. We will use infographics that contain
not only state machine diagrams but also the context in which they are executed.

## Problem 1

First, let us recall the key elements of state machine diagrams that we have studied:

- A **state** is a mode of operation of a system in which certain specific actions are
  performed. On a state machine diagram, states are drawn as rectangles with rounded or cut
  corners. States have names and can contain other states.
- An **event** (a trigger) is a change in the system or in the context around it that matters to the
  control program. On a diagram, triggers are written on the arrows of the transitions between
  states (external transitions) or inside states, next to the entry actions (internal
  transitions). Only the events that relate to the current state or to its parent states
  take effect.
- **Guard conditions** are additional conditions for a transition to fire. A trigger that
  has occurred leads to a transition or to actions only when the condition is true. In
  "Apiary Defence" guard conditions can only be placed on the transitions between states,
  while the HSM standard also allows guard conditions on internal transitions.
- **Actions** are the operations performed by the system under the program’s control.  
Actions are written inside states, linked to entering or leaving the state, and also on internal and external
  transitions. In "Apiary Defence" actions are commands that are called in the drone's
  modules according to its object model.

Let us look at the first infographic, which is about an autonomous planetary rover.

![Infographic: the rover (in Russian)](images/rover-infographic.png)

A pioneer bear from the planet Berloga asks you to help figure out a rover that is searching
for crystals on a distant desert planet. The planet's terrain affects the visibility of the
crystals: the rover can detect crystals only within 2 km in direct line of sight. You need
to answer the question: what message will the rover transmit to orbit after it has run its
program?

![State machine diagram of the rover](images/rover-hsm.png)

The rover is controlled by the state machine diagram shown in the figure. This diagram
shows actions as icons on the same principle as in "Apiary Defence", and it also keeps the
notation for events (yellow frames) and parameters (gray frames). The rover's modules are
similar to the drone's modules — target scanning, timer setting, and navigation — and work in
the same way. Note the *initial pseudostate* marked on the left and the *final state* — the
double circle in the lower right corner of the diagram: reaching it means that the program
has finished.

To answer the question of the problem, first of all you need to find out which message the
rover will send to orbit and under what condition. After that, run the program step by
step, moving the rover on the map at the same time.

## Problem 2

Like the first problem, the second one is also about the movement of an autonomous vehicle, 
but it is much more difficult.

![Infographic: the bathyscaphe (in Russian)](images/bathyscaphe-infographic.png)

This time you are going to analyze the program of an underwater bathyscaphe that moves along
the ocean floor in search of ancient treasures. The bathyscaphe has to explore as large an
area as possible, so it moves along in complex circular and straight patterns, following the
signals of hydroacoustic buoys. The buoys let the bathyscaphe find its way and decide on its
next target point. Our map shows the part of the route that the bathyscaphe has already
covered. The current position of the bathyscaphe is shown on the map as point S, and the
state machine diagram shows the state it is in at this moment:
"`Underwater search::Moving to bearing`". You need to continue the bathyscaphe's movement and
answer the question: what message will the bathyscaphe transmit to the surface?

![State machine diagram of the bathyscaphe](images/bathyscaphe-hsm.png)

This diagram is much more complex than any we have looked at so far. But the general
principles of showing actions and the structure of the bathyscaphe's modules stay similar.
We advise you to pay attention to the more complex logic of memory organization: there is no
counter of the kind we know here, but the program stores the value of a flag variable
![setting a flag](images/icon-flag-set.png), and it also adds new elements to the array of
buoy identifiers ![adding to an array](images/icon-array-add.png), so that it can later check
whether a signal received from a buoy is a new one.

When solving the problem, we advise you first to find out under what conditions the
bathyscaphe's mission ends and how they can be met, and then to follow the bathyscaphe's
known route step by step through the state machine diagram to understand the logic of the
program.

## Solution walkthrough for Problem 2

To solve the problem, it is important to reconstruct the logic of how the state machine
diagram is executed, following the path given in the problem, and then to continue its
execution from point S.

Let us look at one of the subtleties of executing the diagram, which can lead to a wrong
interpretation and a wrong answer.

![The bathyscaphe's path until it detects buoy No. 30](images/submarine-1.png)

At this moment the bathyscaphe is in the "`Underwater search::Circular search::Circling`"
state. At this point the bathyscaphe can detect buoy No. 30, because the distance between
them becomes less than or equal to 250 and buoy No. 30 has not been detected before. This
leads to the actions linked to the "`Source detected`" trigger: remembering the buoy's number
and its coordinates.

One might think that the bathyscaphe will then move as shown in the next figure:

![A false solution](images/submarine-false.png)

That is, the bathyscaphe will complete the full circle and go to the
"`Underwater search::Moving to bearing`" state. Following its further movement, one might
expect the bathyscaphe to find treasure "V". However, this is the *wrong answer*.

Having detected buoy No. 30, the bathyscaphe goes on moving in a circle, because it has to
complete the full circle. During this movement it detects buoy No. 5, as shown in the next
figure:

![Detecting buoy No. 5](images/submarine-2.png)

And since buoy No. 5 is now at a distance of less than 250 and has not been detected before
either, the internal transition with the guard condition fires again, and this time the
coordinates of this buoy are stored as the target.

As a result, the bathyscaphe completes the circle, starts a new one and, on receiving the
signal from buoy No. 5 again, goes to "`Underwater search::Moving to bearing`", which leads it
to treasure "G" — this is the *correct answer*.

![The final path of the bathyscaphe](images/submarine-final.png)

## Notes for the teacher

When one learns, it is important for both the student and the teacher to understand the goal
of learning: what we want to learn or to teach. It is not enough to learn what a state
machine diagram consists of or what the drone modules in "Apiary Defence" are called. One
has to master *generalized ways of acting*: to be able to write universal programs that use
all the capabilities of state machines and to create programs for different situations and
systems, with different sets of actions. Gaining the necessary experience, learning ways of
thinking, communicating, and acting, and developing abilities are the concern of
*thought-activity pedagogy* (*мыследеятельностная педагогика*, a Russian school of
pedagogy), whose elements you have already met in this course.

When learning something new, it is important to solve problems and to act on different
material. This does more than broaden your horizons. By the end of the seventh module we
can already see that state machines can describe very different systems (invented and
real) in a common language that allows variations. In the first modules we had to compare
the experience gained in the game "Apiary Defence" with drawing schemes and discussing the
resulting versions together, in order to reconstruct the overall picture of how a
programmer and a control engineer think. In this module we tried to apply the ways of
acting already mastered in the game to new, though similar, material, and in practice we
faced the transfer of a way of acting from familiar material to new material.

Students can use these infographics for self-assessment, and a teacher can use them to
assess the level of HSM proficiency. Can you "read" a diagram and interpret it? Can you work
out on your own the meaning of modules that are not fully described? Can you relate the
operation of an autonomous system to its program?

The state machines in "Apiary Defence" and in the infographics we have looked at are built
on *rigid* models that are set by the authors and cannot be changed. The Programmer in
"Apiary Defence" can look "under the hood" of a drone, understand how it works, and change
its algorithm, but cannot change the system of modules itself or define new events in the
system. The same is true of these infographics. This is a limitation of a learning tool designed 
for the very first steps in mastering state machine programming, but we must be aware of it and understand it.

A danger in learning programming languages, and HSM is no exception, is operating with the
signs of a program (icons or text) without understanding their internal logic and 
relation to the execution of the program. In "Apiary Defence" you can achieve a simple effect
without a deep understanding of the internal logic of state machines: it is enough to add
command icons to the existing default programs by trial and error. To avoid this and to
really learn state machine programming, reconstruct the model being used and the meanings
behind the signs used in the program.
