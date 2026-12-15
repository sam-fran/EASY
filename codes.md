# The "***EASY***" architecture

32-bit fixed width instructions<br>
16-bit math

## Codes

| Section             | Length |
| -                   | -      |
| opcode              | 6b     |
| immediate flags     | 2b     |
| location OUT        | 4b     |
| location A          | 4b     |
| location B          | 4b     |
| execution condition | 4b     |
| immediate space     | 8b     |

A diagram:
```
opcode  imm flags  loc 'o'  loc 'a'  loc 'b'  exe flags  immediate
   │        │         │        │        │         │          │    
   └──────┐ └─────┐   └──┐     └─┐      └┐    ┌───┘ ┌────────┘    
          │       │      │       │       │    │     │             
         ┌┴─────┐┌┴─┐┌─┐┌┴──┐┌─┐┌┴──┐┌─┐┌┴──┐┌┴───┐┌┴───────┐     
         │XXXXXX││AB││M││OOO││M││AAA││M││BBB││4321││IIIIIIII│     
         └6─────┘└2─┘└1┘└3──┘└1┘└3──┘└1┘└3──┘└4───┘└8───────┘ 
```

## Opcode
The opcode defines the operation that the CPU is executing. For a full chart based on the 3-bit mode and 3-bit code, see ***operations.md***

## Immediate Flags
The immediate flags are 2 bits and are very straightforward.

## Locations
Each location code is 4 bits - the last three bits stand for one of the registers while the first bit decides whether to use the value in that register, or in the memory location pointed to by that value. See a chart in ***locations.md***

## Execute conditions
A four bit space is included in the opcodes for ease of conditional execution. Read more about this in ***conditional.md***
