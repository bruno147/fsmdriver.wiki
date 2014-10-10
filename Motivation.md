# **Finite State Machine Driver (FSMDriver)**

1. **Objective**

This repository aims for the development of an artificial intelligence (henceforth called simply AI) to be implemented in a driver inside the TORCS (The Open Racing Car Simulator) environment.

2. **Introduction**

2.1. _The TORCS environment_

TORCS[1] is a platform focused on the establishment of ground rules towards the comparison of algorithms concerning programming and AI. The purpose is to create pilots to simulate real-life situations of racing competitions, and to do so, the Formula 1 score/awarding system is used as unbiased criteria. <br />
The interface provides with a diversified set of sensors, such as the current position of the car in the track, its acceleration and brake values, and so on. Utilizing this sensors is the method with which the users communicate with their created pilots and the environment, and it is of their responsibility to program the entire behavior of this pilot, in whichever programming language of desire.  <br />
TORCS started some years ago to have its own competitions, where groups of development can submit their pilots in order to compete with others, and the goal of FSMDriver is to be submitted to one of such competitions.

2.2. _The FSMDriver_

The method of choice to submit the pilot to future TORCS competitions is, naturally, a finite state machine. A brief explanation of the behavior of this method will be given in this wiki, for more information[2], finite state machines are widespread over the academic knowledge in books and in the web.   <br />
Finite State Machines (FSM), Finite-State Automaton, or even the simple State Machine, are designations of the same model. They all describe a **mathematical model of computation** used in computer programs, such as this one, and also in sequential logic circuits. FSM has a typical _abstract machine_ behavior, with a limited number of states, and, by definition, can be only and exclusively in one of these states at a time. The state in which the machine is in a present/defined moment will be hereby called the _current state_, as a matter of convenience. The machine changes its current state when triggered by a pre-defined event, also hereby called a _transition_.   <br />
Thus, to sum up, a FSM is a model defined by states, which the _current state_ is changed every time a _transition_ defined by the designated conditions is triggered.   <br />

**ADD**:   <br />
         **[1]** Why FSMDriver was chosen? What are its advantages in relation to state-of-art pilots?   <br />
         **[2]** FSMDriver States' explanations.   <br />
         **[3]** Result obtaining method.   <br />

[...] @todo body of wiki