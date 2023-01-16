# Instructions and Control Structures
A P-code instruction consists of the following:
 * Timeline threshold (optional)
 * Instruction name
 * Instruction argument(s) (optional for some instructions)
 * Comment (optional)

The following control structures are defined:
 * Block

    Starts a new timeline. Instructions inside the block are interpreted and executed until `End block` is called.
 * Macro

    Defines a named collection of instructions that can be called with a single command.
 * Watch

    A Watch is a Block which is executed _once_ when a condition is satisfied.
 * Alarm

    An Alarm is a Block which is executed whenever a condition is satisfied.

# State and Tags
