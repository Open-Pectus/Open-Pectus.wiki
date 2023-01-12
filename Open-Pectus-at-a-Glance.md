# Open Pectus at a Glance

# Introduction
Open Pectus (OP) is a process control system for Unit Operations such as filtration, chromatography, precipitation, solubilization and refolding etc. Open Pectus implements a machine language called P-code which is used to write methods and control components on the Unit Operation.

OP distinguishes itself as a process control system by giving the user access to and control of the machine code that is executed.
To achieve this Open Pectus implements a machine language called P-code.
The user is free to write P-code by hand but the intention is also that P-code can be generated with high-level wizards.

On a high level, Open Pectus consists of three separate parts: 

 - The Pectus Engine which executes commands and methods and interacts with the Unit Operation I/O for a single Unit Operation. The engine makes an API available for the Web Interface. 

 - Web server which can interact with the Pectus Engines. 

 - Web based user interface with a Method Editor, Manual Command entry, Data Readout, Run Log and a simple Plot. 

The architecture is sketched in Figure 1.

```mermaid
graph LR
    A[Web frontend] 
    X[User 1] -->|WebSockets| A
    Y[User 2] -->|WebSockets| A
    Z[User i] -->|WebSockets| A
    A<-->|Frontend API| B
    subgraph vm[Virtual machine]
        B[Web server]
        B -->|Engine API| C[Pectus Engine 1]
        B -->|Engine API| D[Pectus Engine 2]
        B -->|Engine API| E[Pectus Engine i]
    end
    C <--> |OPC-UA| F[Unit Operation 1]
    D <--> |OPC-UA| G[Unit Operation 2]
    E <--> |OPC-UA| H[Unit Operation i]
```