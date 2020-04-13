![State Machine of a Character](https://github.com/cpttrvs/NoGodNoGame/blob/master/Assets/Diagrams/FixedStateMachine_Character.jpg)

Description: the states and their transitions for a character
- start state: Idle
- after a fixed period of time, the character will go from Idle to Move
- when Move is complete, the character will go in Idle

Questions:
- define the starting state (colour for example)
- timer is actually part of the behaviour Idle, not the state machine. Instead, use triggers