The P-code language consists of instructions, control structures and a set of process values or tags that encapsulate the state of the unit operation under control.

While the P-code syntax and control structures are static the instruction set and tag space are not. Different unit operations serve different purposes and as such they require different instruction sets and provide different process values. The unit operation specifics are defined in a Unit Operation Definition which is loaded when an engine session is initiated, and cannot be changed afterwards.

# Syntax
In abstract terms a P-code instruction consists of the following:
 * Timeline threshold (optional)
 * Instruction name
 * Instruction argument(s) (optional for some instructions)
 * Comment (optional)

# Instructions
Instructions are processed sequentially, in order of appearance, and as soon as possible.



# Control structures
In contrast to the instruction set, the set of control structures is the same for all Unit Operations and cannot be altered.

The following control structures are defined:
 * Block

    Starts a new timeline. Instructions inside the block are interpreted and executed until `End block` is called.
 * Macro

    Defines a named collection of instructions that can be called with a single command.
 * Watch

    A Watch is a Block which is executed _once_ when a condition is satisfied.
 * Alarm

    An Alarm is a Block which is executed whenever a condition is satisfied.

# Tags (Process Values)
P-code instructions act on tags which represent the state of the Unit Operation in question. As such, Open Pectus only defines a small number of generic tags.

# Unit Operation Definition
A Unit Operation Definition contains the following:
 * Process values (tags)
 * Custom tag types (optional)
 * Mapping of process value tags to physical I/O
 * Unit Operation specific instructions