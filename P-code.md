# Instructions
In abstract terms a P-code instruction consists of the following:
 * Timeline threshold (optional)
 * Instruction name
 * Instruction argument(s) (optional for some instructions)
 * Comment (optional)

P-code has an open instruction set meaning that different unit operations may implement specific instructions that match the purpose that they serve. Open Pectus defines a number of built in instructions which do not interact with I/O on the unit operation and these are common across all unit operations. The Unit Specific Instructions are defined in the Unit Operation Definition (UOD).

Consequently, methods are also specific to the Unit Operation they are written for because there might be differences in the instruction sets.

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

# Unit Operation Definition
A Unit Operation Definition contains the following:
 * Process values (tags)
 * Custom tag types (optional)
 * Mapping of process value tags to physical I/O
 * Unit Operation specific instructions
