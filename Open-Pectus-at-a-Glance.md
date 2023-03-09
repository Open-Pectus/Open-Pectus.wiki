# 1. Introduction
Open Pectus (OP) is a process control system for Unit Operations such as filtration, chromatography, precipitation, solubilization and refolding etc. Open Pectus implements a machine language called P-code which is used to write methods and control components on the Unit Operation.

OP distinguishes itself as a process control system by giving the user access to and control of the machine code that is executed.
The user is free to write P-code by hand but the intention is also that P-code can be generated with high-level wizards. P-codes are executed "live" and even a running method can be changed and extended.

On a high level, Open Pectus consists of three separate parts: 

 - The Pectus Engine which executes commands and methods and interacts with the Unit Operation I/O for a single Unit Operation. The engine makes an API available for the Web server. 

 - Web server which can interact with the Pectus Engines. 

 - Web based user interface.

The architecture is sketched in Figure 1.

```mermaid
graph LR
    A[Web frontend] 
    X[End user 1] -->|WebSockets| A
    Y[End user 2] -->|WebSockets| A
    Z[End user i] -->|WebSockets| A
    subgraph vm[<b>Virtual machine</b><br />Aggregates multiple Engines]
    A<-->|Web Frontend API| B
        B[Web server]
    end
    subgraph uo3[<b>Computer on CORP at site B</b>]
        B <--> |WebSockets Engine API| E[Engine i]
        E <--> |OPC-UA| H[Unit Operation i]
    end
    subgraph uo1[<b>Computer on CORP at site A</b>]
        B <-->|WebSockets Engine API| C[Engine 1]
        C <--> |OPC-UA| F[Unit Operation 1]
        B <-->|WebSockets Engine API| D[Engine 2]
        D <--> |OPC-UA| G[Unit Operation 2]
    end
```
<div align="center">Figure 1. Open Pectus architecture.</div>

## 1.1 User
The (end) user is someone who executes processes on the Unit Operation. The user accesses Open Pectus through a web browser such as Microsoft Edge.

## 1.2 Web Frontend
The web interface gives an overview of all of the available engines and their status. The user can enter into a specific engine, running or not, create and edit methods, issue machine instructions directly, start and stop execution of a method etc. A live plot shows data from the current method execution in context and a panel of tags shows current process values.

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
The P-code language is a collection of instructions, some of which are specific to individual Unit Operations, and a few control structures which help keep track of timelines. Instructions are executed in the order of appearance.

In P-code, instructions are executed on a timeline. This is relevant for instructions that should run after a defined period of time, for instance.

#### Example
Consider a process in which two different substances are pumped into a vessel through a mass flow meter which can register the volume. Upon addition of the second substance, heat is generated and it is desired to stop addition when a certain temperature is reached or when a certain maximum volume has been dosed. See Figure 3 for a Piping and Instrumentation Diagram of such a machine.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54531016/212709405-ddc94325-42c3-4ad2-bdb3-99d2a6a33542.jpg">
</p>

<div align="center">Figure 3. Pump and Instrumentation Diagram.</div>

The P-code method might read as follows:
```P-code
Base: L # Configure timeline to be in unit volume

Block: Add substance 1
    Inlet: VA01 # Open shut-off valve for substance 1
    PU01: 10 % # Run at reduced speed for accurate dosage
    1.0 End block

Block: Add substance 2
    Inlet: VA02 # Open shut off-valve for substance 2
    Watch: TT01 > 50 degC
        Mark: Addition stopped.
        End block
    1.5 End block

PU01: 0 %

Stop
```
`Base: L` is an instruction to configure the timeline to be in unit volume. It is inferred that this volume refers to the accumulated dosage measured by the flowmeter, as this is not explicitly stated in the P-code.

`Block: Add substance 1` invokes the Block structure which starts a new timeline. Instructions nested inside refer back to this timeline.
However, neither `Inlet: VA01` nor `PU01: 10 %` make use of this timeline - the absence of a threshold means that these commands run immediately when the block is entered. The `1.0` in the following statement, `1.0 End block` means that this instruction is not executed until the accumulated volume has reached the 1.0 L mark. Until this time, the machine state does not change.

Once 1.0 L of substance 1 has been added the block ends due to the `End block` instruction and the execution picks up from the following line which is blank and thus is skipped.

Then, `Block: Add substance 2` is invoked followed immediately by `Inlet: VA02`. In this block, contrary to the previous one, the pump is not actuated. This is because it is still running at 10 % speed. Afterwards a Watch structure is invoked. The commands nested inside will execute once the criterion has been satisfied, in this case, when the temperature TT01 reads greater than 50 degrees centigrade. Until that is the case however, the instructions are skipped. The next valid instruction is `1.5 End block` which ensures that no more than 1.5 L of substance 2 is dosed no matter how hot the mixture gets. If the `Watch` condition has not been met once `End block` is invoked then it will stop monitoring for that condition.

The next lines are blank, then the pump is stopped by `PU01: 0 %` followed by the `Stop` instruction which terminates the sequence and brings the machine to the safe state: PU01 at 0 % and both valves VA01 and VA02 closed.

Figure 4 shows a diagram of how the temperature profile and totalizer might look if this Method were executed.

<p align="center">
  <img src="https://user-images.githubusercontent.com/54531016/212718140-2bc15cb1-34e9-4509-b68f-7a1a2e9ed158.PNG">
</p>

<div align="center">Figure 4. Diagram of execution of example Method.</div>


For more examples and further details, please see [[P-code]].