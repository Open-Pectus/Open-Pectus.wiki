# 1. Introduction
Open Pectus (OP) is a process control system for Unit Operations such as filtration, chromatography, precipitation, solubilization and refolding etc. Open Pectus implements a machine language called P-code which is used to write methods and control components on the Unit Operation.

OP distinguishes itself as a process control system by giving the user access to and control of the machine code that is executed.
To achieve this Open Pectus implements a machine language called P-code.
The user is free to write P-code by hand but the intention is also that P-code can be generated with high-level wizards.

On a high level, Open Pectus consists of three separate parts: 

 - The Pectus Engine which executes commands and methods and interacts with the Unit Operation I/O for a single Unit Operation. The engine makes an API available for the Web Interface. 

 - Web server which can interact with the Pectus Engines. 

 - Web based user interface.

The architecture is sketched in Figure 1.

```mermaid
graph LR
    A[Web frontend] 
    X[End user 1] -->|WebSockets| A
    Y[End user2] -->|WebSockets| A
    Z[End useri] -->|WebSockets| A
    A<-->|Web Frontend API| B
    subgraph vm[Virtual machine]
        B[Web server]
        B -->|Engine API| C[Engine 1]
        B -->|Engine API| D[Engine 2]
        B -->|Engine API| E[Engine i]
    end
    C <--> |OPC-UA| F[Unit Operation 1]
    D <--> |OPC-UA| G[Unit Operation 2]
    E <--> |OPC-UA| H[Unit Operation i]
```
<div align="center">Figure 1. Open Pectus architecture.</div>

## 1.1 User
The (end) user is someone who executes processes on the Unit Operation. The user accesses Open Pectus through a web browser such as Microsoft Edge.

## 1.2 Web Frontend
The web interface gives an overview of all of the available engines and their status. The user can enter into a specific engine, running or not, create and edit methods, issue commands (machine instructions) directly, start and stop etc. A live plot shows data from the current method execution in context and a panel of tags shows current process values.

Visually, the frontend is inspired by [Infors Eve](https://www.infors-ht.com/en/blog/the-different-levels-of-bioprocess-software-how-they-address-specific-user-requirements-and-finding-the-right-one-for-you/).

The end user may be identified (not authenticated) through a SSO such as Azure so that user preferences wrt. plot setup and tag panels can be retained.

Data is transferred between the Web Frontend and the sever through a WebSockets API.

## 1.3 Engine
The engine interacts with user input through the Web Frontend as well as the Unit Operation. It is further elaborated in [[Engine]].

## 1.4 P-code machine language
The P-code language is a derivative of the [G-code language](https://en.wikipedia.org/wiki/G-code) adapted to the needs in the process industry.

### 1.5 G-code concepts
The G-code language is a collection of instructions to execute certain commands and macros (collections of operations) on CNC machines such as laser cutters, mills, lathes and 3D printers. Instructions consist of an identifier and possibly arguments and a plain text. An example of a [G-code to move a tool along a circular path](https://diymachining.com/g-code-example/) is given below:
```RS-274x
G17 G20 G90 G94 G54
G0 Z0.25
X-0.5 Y0.
Z0.1
G01 Z0. F5.
G02 X0. Y0.5 I0.5 J0. F2.5
X0.5 Y0. I0. J-0.5
X0. Y-0.5 I-0.5 J0.
X-0.5 Y0. I0. J0.5
G01 Z0.1 F5.
G00 X0. Y0. Z0.25
```
Users of CNC machines do not typically write G-code by hand, which is reasonable considering the readability of the code above.
Instead, users generate G-code using a tool chain involving a CAD tool, a CAM tool and a post processor.

The CAD tool is used to make a 3D drawing of the desired part. This drawing is transferred into a CAM tool which has a 3D model of the starting material (a block of steel perhaps). The user would also specify the tools which are at the CNC machines' disposal in the CAM tool. Based on 1) the desired part, 2) the raw material and 3) the tools the CAM tool can generate paths that the tool must travel to make the necessary cuts. Finally, a post processor translates this representation of the paths into G-code which can be executed on the CNC machine. This tool chain is depicted in Figure 2.

```mermaid
graph LR
    A[Part geometry] --> B[/CAD/] --> C[3D model] --> F
    E[Raw Material geometry] --> F[/CAM/]
    G[Tools] --> F
    F --> H[Tool paths] --> I[/Post Processor/] --> J[G-code] --> K[/CNC machine/] --> L[Final part]
```
<div align="center">Figure 2. Sketch of CNC machining process.</div>

P-code adopts the concept of machine codes in text format which can be modified, even when running, as well as the idea of synthesizing these machine codes with a tool chain.

### P-code
The P-code language is a collection of instructions, some of which are specific to individual Unit Operations, and a few structures which help keep track of timelines. Instructions are executed in the order of appearance.

In P-code, instructions are executed on a timeline. This is relevant for instructions that should run after a defined period of time, for instance.

An individual instruction consists of the following:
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

    A Watch is a Block which is executed once when a condition is satisfied.
 * Alarm

    An Alarm is a Block which is executed whenever a condition is satisfied.

An example of an instruction could be the following:
<div class="highlight highlight-source-python notranslate position-relative overflow-auto">
<pre>
<span style="color:blue;">PU01</span>: 30 % # Command pump to run at 30% speed.
</pre>
</div>