# Buses

There are three main buses: A, B, and OUT (or O)

Buses go through a lot of processing before reaching the ALU, COND, and other chips.

A and B first go through multiplexers that replace them with the immediate if necessary and then the circuit described in ***locations.md*** to either use them as they are or as memory locations. This has the added bonus of being able to use an immediate memory location.

Since some operations don't update memory, there is a signal that deciced if OUT updates the registers.

A diagram (this took a LONG time, I made it by hand):

```
  +--------[r0]--------+
  |+-------[r1]-------+|
  ||+------[r2]------+||
  |||+-----[r3]-----+|||
  ||||+----[r4]----+||||
  |||||+---[r5]---+|||||
  ||||||+--[r6]--+||||||
  |||||||+-[r7]-+|||||||
  ||||||||      ||||||||
  ||||||||      ||||||||
  ---------     --------------------
 | IC to    |  | IC to find the     |
 | find the |  | correct registers  |
 | dest reg |  | to put on each bus |
  ----------    --------------------
  | O          | A   | B
  |            |     |           /---(Mux with immediates)
  |          [MUX] [MUX] -------/
  |            |     |
  |            +-----|---------------------[MUX]------->- BUS A
  |            |     |                       |
  |            |     +--------------------------[MUX]-->- BUS B
  |            |     |                       |    |
  |            +-----+-------------------    |    |
  |           | A1  A2               O1  +---+    |
  |           |                          |        |
  |           |      DUAL LOAD RAM   O2  +--------+
  |           |                          |
  |           |                      WD  |---[DMUX]----<- BUS O 
  |            --------------------------     |   \
  |                                           |    \
  +-------------------------------------------+     \
                                                     (See if the destination is memory or a register)
```

