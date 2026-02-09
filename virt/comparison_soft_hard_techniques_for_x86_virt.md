# A Comparison of Software and Hardware Techniques for x86 Virtualization

[Paper](https://pdos.csail.mit.edu/6.828/2018/readings/adams06vmware.pdf)

Authors: Keith Adams (VMware), Ole Agesen (VMware)

APLOS 2006

Virtual machine monitors for x86 such as VMware Workstation have used binary translation of the guest code
before Intel and AMD introduced architectural extensions to support hardware-assisted virtualization.
The authors compare software-based virtual machine monitors (VMM) and VMMs based on hardware extensions for 
virtualization. The authors claim that their hardware-based VMM implementation suffers from lower performance
than the pure software VMM which is based on binary translation.

The main issue that the authors identified was that the hardware extensions for virtualization on Intel
and AMD processors at the time of writing the paper didn't support MMU virtualization.

## Classical virtualization

Popek and Goldberg's 1974 paper establishes 3 essential characteristics defining a virtual machine
monitor (VMM):
1. Fidelity: software on the VMM executes identically to its execution on hardware, except for timing
    effects
2. Performance: a majority of guest instructions are executed in hardware without intervention from the VMM.
3. Safety: the VMM manages all hardware resources.

In Popek and Goldberg's era in 1974; the trap-and-emulate implementation style of virtual machine
monitors was considered the only practical implementation style for VMMs. Over the years, "virtualizability"
was equated with the possibility of trap-and-emulate implementation for a given architecture.

**Classically virtualizable architecture**: an architecture that can be virtualizaed purely with trap
and emulate. In this sense, x86 is not clasically virtualizable. But it is virtualizable in a way that
respect Popek and Goldberg's criteria.

### De-privileging

A classical VMM executes guest operating systems directly at a reduced privilege level.
When a guest OS executes a priviledged instruction, such as for managing interrupts or memory management,
the instruction traps, the execution of the guest OS is immediately interrupted, and the VMM regains
control in such an event to react in an appropriate way. It can be to emulate the execution of
the instruction in a secure way, mindful that hardware resources must be shared securely between the
guests on the machine and the VMM, or terminate the guest OS if the instruction is deemed illegal.

### Primary and shadow structures

The VMM maintain shadow structures for each guest that correspond to the guest view of some
priviledged structures, such as the page table pointer register or the processor status register
from the point of view of each guest OS. The VMM stores such a shadow structure per guest. 
For example, the VMM will maintain one page table pointer register per guest, one processor status
register per guest..etc in its own memory space. In the shadows for the guest OSes, believing that
they really have their own CPU structures.


