[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 11. Programming autonomous systems. From the game to the real world

<!-- В этом уроке "mode" употребляется несколько раз там, где могло быть употреблено "state", но это всегда в тех случаях, когда в оригинале не "состояние", а "режим" и т. п. -->
In this module we will try to use the state machine language to program a quite real
autonomous system. To do this, we will look at the example of a smart greenhouse that
grows a single crop, for example tomatoes, without constant human involvement.

## Autonomous systems outside the game

A smart greenhouse is run by a controller that, following its program, opens the windows,
switches on the fans, waters the soil. And it does all this depending on the *measured
parameters* of the environment (whether it is day or night, what the temperature and
humidity are, and so on). For this, the controller must be programmed so that it takes into
account how the real world affects our system.

![How a smart greenhouse is built](images/smart-greenhouse.png)

There are a great many objects and processes in the world that we as engineers may or may
not take into account. For example, the Sun gives light, heat, and ultraviolet radiation,
it is linked to magnetic storms, and so on. For our system to work, a single parameter of
the Sun is enough — the light level. We will use this parameter to determine the time of
day, whether it is day or night, and to program the corresponding day and night operation
of the system.

![A real-world phenomenon, the significant parameter, and decision
making](images/phenomenon-parameter-decision.png)

We use a digital control system, so any measured physical quantity must be converted into
a *digital value*: binary (0 or 1), integer, or fractional with a certain precision. "Day or
night" is a *binary* parameter, while the light level is a *continuous* quantity, so the
control system must react when the quantity reaches a given threshold. For example, when
the light level drops to 30 % of the norm, we will consider that it is evening, and the
system must transition to the night mode. Conversely, when the value exceeds the threshold of
30 % of the norm, the system must transition to the day mode. This is how the system developer
*models* reality inside the control program.

To control the smart greenhouse, we took a model with four parameters: the light level,
the air temperature inside the greenhouse, the soil moisture, and the volume of water
available for watering in the tank. The first four graphs show how the readings of the
corresponding sensors change over a day. Below them are the graphs of what the control
system does: the fan mode (on/off), how far the window is open (fully, halfway, closed),
the pump operation, and the state of the indicator that signals that the water in the tank
is running out.

![Graphs of the greenhouse sensors and subsystems over a day](images/greenhouse-sensor-graphs.png)

These graphs show the difference between *continuous* and *discrete* quantities well. The
light level and the temperature are continuous function graphs, while the fan mode takes
only one of two possible values — it is a discrete quantity. The control system takes both
continuous and discrete quantities into account. Digital systems constantly have to
translate continuous notions into discrete ones and back.

![Light threshold: day and night](images/light-threshold.png)

We have already looked at the light level example above: when the *threshold* of 30 % of
the norm is reached, the control system converts the continuous quantity into the value 0
or 1, night or day. Reaching a threshold in the control system can be linked to a
*signal*, which a state machine diagram can represent as an *event*.

![Transition between the "Day" and "Night" states](images/greenhouse-hsm-day-night.png)

In a state machine diagram, such a transition linked to reaching a threshold value can
connect the "`Night`" and "`Day`" states. Note that a timer event is used here: it fires every
30 minutes, and each time the light level is checked and compared with the threshold
value.

A very important point in programming real systems is the link between a continuous
*controlled process* and the *program*, which runs in a digital control device and
therefore always has discrete states. The scheme shows a continuous process of movement on
a plane.

![The movement process, the movement control process, and the state machine](images/movement-control.png)

To change the character of this movement, its trajectory, you need to apply control
actions. The actions are shown as vectors on the trajectory and also on a separate graph
below — the graph of the *movement control process*, which shows the deviations to the right
or left as separate pulses. The control process graph is continuous too, but it takes
certain positive and negative values at the moments of the control actions.

The work of such a control system can be represented as a state machine, which is depicted 
on the right side of the graph. The absence of control actions corresponds to the "`Continue`"
state, from which the machine can go to the states for turning right and left. It turns
out that a state machine is a control process *folded in time*. And vice versa — if you
wish, you can unfold a state machine in time as a control process.

In the same way, we can unfold in time the smart greenhouse state machine shown in the
scheme.

![The smart greenhouse state machine](images/greenhouse-hsm.png)

![Cyclogram of the smart greenhouse](images/greenhouse-cyclogram.png)

The state machine starts in the "`Night::Waiting`" state; you can trace how the states
change over time as the events on the transitions between the states occur. Such a graph
of how the states or operating modes of a system change over time is called a *cyclogram*
(a kind of timing diagram). For example, flight cyclograms are used in the space industry
to describe how a spacecraft is controlled throughout its whole life.

The graph of state changes can also be compared with the graphs of the measured parameters
that we looked at earlier. You can see how the decisions to change states are linked to
reaching the threshold values of light, temperature, or moisture. The graphs that show the
work of the fan and the other greenhouse subsystems are also directly linked to the state
changes, because the diagram gives the corresponding commands for entering and exiting the
states.

![Graphs of the measured greenhouse parameters](images/greenhouse-sensor-graphs.png)

Now that we have sorted out the theory, let us try to solve a problem.

### Problem
> Assuming the weather stays the same, continue the greenhouse operation beyond the first 24 hours.  
What will happen to the greenhouse? Will the water in the tank run out within 60 hours of operation?  
If so, at what time will the red indicator showing that the tank is out of water light up?

This module is the most difficult one in terms of theory: we not only dealt with a
real example of a control system with a state machine but also distinguished continuous and
discrete models and matched them when recreating the greenhouse control process over
time. We hope that studying the smart greenhouse in theory will inspire you to build and
program one in reality.

## Notes for the teacher

This module gives the teacher rich material for studying autonomous systems and how they
are controlled with state machines.

![Infographic: the smart greenhouse (in Russian)](images/greenhouse-infographic.png)

You can use the infographic, which brings together all the schemes discussed in the
module, to study the work of the greenhouse closely or to set various learning problems
based on this material.

Let us look at three different ways of using this material on the smart greenhouse.

1.  We have looked at the "forward problem": reconstructing the greenhouse operation after
    the first 24 hours and answering the question of when the water will run out. This
    option is good for beginners: it lets them immerse themselves in how a state machine
    really works, understand how it functions over time, and match the values of the
    measured parameters with the states of the system.

2.  The second option, the "inverse problem", assumes that the students do not see the
    state machine diagram. In this case, the problem is to recreate the diagram that
    controls the greenhouse from the complete graph of the measured parameters and the work
    of the greenhouse subsystems. Such a problem resembles the final assessment of Module
    10, in which we reconstructed the "Ant" program, and gives a chance to check, on
    different material, whether the students can build a state machine on their own and
    what difficulties they face in doing so.

3.  Finally, the most difficult way to use this material is *modeling* when carrying out
    your own greenhouse project. Before creating any engineering solution, you always need
    to picture it in your mind, and often to calculate it as well. Our greenhouse scheme,
    the state machine, and the description of how the greenhouse works are a good model for
    creating your own greenhouse. The state machine can easily be transferred to a program
    editor such as the [*Cyberiada IDE*](https://method.insitulab.pro/cyberiada) *(content in Russian)*  
    to program and flash a real Arduino controller that will run your smart
    greenhouse. So if you fully understand the model in theory, it will be easier for you
    to bring it to life.

The different levels of difficulty of these options allow the teacher to carry out several
different scenarios with the same example, moving towards programming ever more
complex real systems.
