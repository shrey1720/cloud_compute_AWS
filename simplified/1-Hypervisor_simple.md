# Hypervisors — Simple Study Notes

## 1. Big Picture

A **hypervisor**, also called a Virtual Machine Monitor (VMM), lets several virtual machines (VMs) share one physical computer. It divides and controls the computer's CPU, memory, storage, and network. This file explains how hypervisors work, how guest operating systems are protected, and how virtualization has improved over time.

These notes are the technical basis for understanding cloud servers such as Amazon EC2 and the AWS Nitro System.

## 2. Key Terms (Simple Dictionary)

| Term | Simple meaning | Everyday example |
|---|---|---|
| Hypervisor / VMM | Software or firmware that creates, controls, and separates virtual computers | A building manager assigns rooms and facilities to many tenants |
| Virtual machine (VM) | A software computer that uses virtualized hardware | One laptop may run a Windows VM and a Linux VM |
| Guest OS | The operating system running inside a VM | Ubuntu running inside a VM |
| Host OS | The main operating system or host software on the physical computer | Windows or Linux running the VirtualBox application |
| Abstraction | Hiding hardware details behind a simpler model | A VM sees virtual disk storage instead of the exact physical disk |
| Multiplexing | Sharing one resource among several users | Several VMs share the same physical CPU |
| Popek and Goldberg | Rules that define whether software is a true VMM | A quality checklist for a virtualizer |
| Equivalence / Fidelity | A guest program behaves almost the same as it would on real hardware | A browser works normally inside a VM |
| Resource control / Safety | The guest cannot bypass the hypervisor and control hardware directly | One hotel guest cannot use a master key to enter every room |
| Efficiency | Normal guest instructions run directly on the CPU, not slowly through a simulator | Most work bypasses the security desk, but controlled actions are checked |
| Type-1 hypervisor | Hypervisor that runs directly on physical hardware | VMware ESXi in a data-center server |
| Type-2 hypervisor | Hypervisor that runs as a program on top of a host OS | Oracle VirtualBox on a personal laptop |
| KVM | Linux kernel technology that provides virtualization features | Linux becomes both host and hypervisor |
| QEMU | Software that emulates virtual devices for a guest | A VM is given an emulated disk controller or network card |
| Ring 0 | Highest privilege CPU level used by an operating-system kernel | The building's central manager with full control |
| Ring 3 | Low privilege CPU level used by ordinary programs | A user in an apartment with limited access |
| Sensitive instruction | An instruction that affects or reads privileged state | One that changes page tables or interrupt settings |
| Binary translation | Hypervisor rewrites risky guest instructions while it runs | A translator changes one word in a sentence before execution |
| Translation cache | Saved copies of already translated code blocks | Keeping a frequently used translated menu instead of translating it again |
| Paravirtualization | Guest is modified to cooperate with the hypervisor | A guest uses a special phone line called a hypercall |
| Hypercall | A direct request from a guest to the hypervisor | A syscall-like request for a privileged action |
| VT-x / AMD-V | Intel/AMD hardware features for virtualization | A CPU built-in “guest mode” and “host mode” |
| VMX root mode | CPU mode in which the hypervisor controls hardware | The head office mode |
| VMX non-root mode | CPU mode in which the guest executes | The tenant mode |
| VMCS / VMCB | CPU data structures for an Intel/AMD virtual CPU | A control record containing guest CPU state and exit rules |
| VM Exit | Hardware switch from guest mode to hypervisor mode | A tenant action triggers manager attention |
| VM Entry | Switch from hypervisor mode back to guest mode | The manager finishes checking and lets the tenant continue |
| GVA | Guest virtual address used by a guest program | Apartment number known inside a guest |
| GPA | Guest physical address; the guest thinks it is real hardware memory | The guest's map of available apartments |
| HPA | Host physical address in the real machine | The actual city-wide address |
| Shadow page table | Hypervisor copy that maps GVA directly to HPA | A private, corrected address map maintained by the manager |
| EPT / NPT | Hardware tables that connect guest physical memory to host physical memory | Intel calls it EPT; AMD calls it NPT/RVI |
| TLB | CPU cache that remembers address translations | A fast address book for common destinations |
| Huge page | Large memory page, such as 2 MB or 1 GB | Moving one large box instead of many small boxes |
| Overcommitment | Configuring more virtual resources than physical resources | Selling 100 room-days across 60 physical rooms while assuming not everyone arrives |
| Ballooning | Guest memory manager is told to give pages back | The guest releases unused memory through a balloon driver |
| TPS / KSM | Reusing identical physical memory pages between guests | Several tenants share one identical textbook through copy-on-write |
| Copy-on-write | A shared page is separated only when a guest tries to modify it | Shared document remains shared until someone edits it |
| Hypervisor swapping | Hypervisor writes guest memory pages to disk | The manager stores infrequently used items in an archive |
| vCPU | Virtual CPU assigned to a guest | A logical employee serving a VM |
| pCPU | Physical CPU core in the real host | The real employee that performs work |
| CPU ready time / steal time | Time a runnable vCPU waits for a physical core | Your task is ready but the checkout register is occupied |
| Co-scheduling | Running sibling vCPUs of one VM together | A group project team starts together |
| NUMA | A host layout where memory belongs to a nearby CPU socket | A desk is faster when it is close to the worker's local cabinet |
| SR-IOV | Hardware device shares virtual functions directly with VMs | One network card creates several direct network windows |
| VF | A lightweight virtual function exposed by a physical device | A separate desk window for one VM |
| virtio | A guest-hypervisor communication method using efficient shared-memory rings | A fast shared inbox instead of copying through a fake legacy device |
| VM escape | An attack that breaks a guest out of its isolation boundary | A prisoner opens a door into the guarded outside area |
| Trusted Computing Base (TCB) | All software and hardware that can enforce security | The smallest set of people and systems trusted to keep tenants separated |

## 3. Topic-by-Topic Explanation

## 1. Definition and Position in the Stack

**In one line:** The hypervisor is the control layer that creates virtual machines and safely shares real hardware.

**Explanation:** The hypervisor presents virtual CPU, memory, storage, and network resources to each guest. It keeps guests isolated and should make normal guest programs run as if they were on real hardware.

Popek and Goldberg describe three requirements:

1. **Equivalence (Fidelity):** a guest program should work like a program on real hardware, except for small timing effects.
2. **Resource control (Safety):** the hypervisor alone decides who gets hardware access. A guest must not bypass it.
3. **Efficiency (Performance):** most guest instructions should execute directly on the physical CPU. The hypervisor should not translate every instruction.

**Analogy / real-life example:** The hypervisor is an apartment manager. It divides the building into apartments, lets tenants use facilities, and prevents one tenant from taking another tenant's control.

**Remember:** Every virtualization approach tries to satisfy Equivalence, Resource control, and Efficiency.

## 2. Type-1 vs Type-2 Hypervisors

**In one line:** Type-1 runs directly on hardware; Type-2 runs on a normal host operating system.

**Explanation:** A **Type-1 bare-metal hypervisor** is the first privileged software on the server. It owns the physical drivers and schedules virtual machines. It is fast and is common in data centers and clouds. A **Type-2 hosted hypervisor** runs as a process or kernel module under a normal OS. The host OS is an extra layer, so there can be more scheduling and performance overhead.

| Property | Type-1 | Type-2 |
|---|---|---|
| Where it runs | Directly on hardware | Above a normal host OS |
| Examples | Xen, VMware ESXi, Microsoft Hyper-V, KVM | VMware Workstation/Fusion, VirtualBox, Parallels |
| Privilege | Ring 0 or VMX root mode | Process/kernel module under host OS |
| Performance | Higher | Lower |
| Common use | Servers and clouds | Personal computers and developer sandboxes |
| I/O | Owns or delegates device access | Uses host OS device drivers |

**Analogy / real-life example:** A Type-1 hypervisor is the manager in the building itself. A Type-2 hypervisor is an application used in an office building that already has its own manager.

**Remember:** Hosted can be convenient; bare-metal normally gives stronger direct control and less overhead.

### 2.1 KVM — an architecturally hybrid case

**In one line:** KVM turns the Linux kernel into a hypervisor-like core, while QEMU helps emulate devices.

**Explanation:** KVM is a Linux kernel module. It exposes `/dev/kvm` and uses the CPU virtualization extensions. Therefore, it is commonly treated as a Type-1 hypervisor integrated into a general-purpose Linux kernel, not as a normal Type-2 add-on.

- KVM manages CPU and memory virtualization.
- QEMU supplies virtual devices such as BIOS and disk/NIC emulation.
- AWS Nitro took a related approach by moving much device-emulation work into dedicated hardware, leaving KVM mainly with CPU and memory tasks.

**Analogy / real-life example:** Linux is the building and KVM is the resident manager system; QEMU adds optional furniture and equipment as virtual devices.

**Remember:** KVM + QEMU is different from a complete one-piece hypervisor.

## 3. CPU Virtualization

**In one line:** The main CPU problem is that guests want Ring 0 but only the hypervisor may really own it.

**Explanation:** On an x86 system, Ring 0 is the most privileged level and Ring 3 is the least privileged. A normal guest kernel expects Ring 0, but if several guests ran at real Ring 0 they could control the whole machine. The hypervisor must allow guest code to run while stopping dangerous privileged actions.

```mermaid
flowchart LR
    A[Guest OS needs privileged action] --> B{CPU virtualization method}
    B --> C[Full virtualization: detect or translate instruction]
    B --> D[Paravirtualization: guest makes hypercall]
    B --> E[Hardware HVM: CPU traps and VM Exit]
```

### 3.1 The privilege-ring problem

**In one line:** Virtualization needs a way to mediate privileged guest actions.

**Explanation:** Older x86 CPUs were difficult to virtualize with simple trap-and-emulate. Some sensitive instructions behaved differently based on privilege and did not always trap. The original model therefore needed extra software or later hardware support.

**Analogy / real-life example:** A tenant sees a master-control room and thinks they can enter it. The building still needs a mechanism to stop or redirect the action.

**Remember:** Ring 0 conflict is the central historical problem in x86 CPU virtualization.

### 3.2 Full Virtualization via Binary Translation

**In one line:** The hypervisor rewrites unsafe guest instructions at runtime.

**Explanation:** The guest kernel runs at a lower ring, called ring deprivileging. A guest may execute 17 identified critical instructions, such as `SGDT`, `SIDT`, and `POPF` under certain conditions, that do not always trap in the expected way.

VMware's approach scans guest code blocks and rewrites sensitive or non-trapping instructions into safe sequences that enter the hypervisor. Normal user instructions can run natively. Rewritten code is stored in a translation cache for reuse.

- **Advantage:** It works with unmodified guest operating systems.
- **Disadvantage:** Translation, cache management, and complexity add overhead.

**Analogy / real-life example:** It is like a translator rewriting only the risky words in a speech while letting safe words pass unchanged.

**Remember:** Binary translation preserves guest compatibility but spends work on instruction rewriting.

### 3.3 Paravirtualization

**In one line:** The guest OS is changed so it intentionally asks the hypervisor for privileged work.

**Explanation:** Xen pioneered paravirtualization. The guest kernel replaces sensitive instructions with explicit hypercalls. This avoids binary translation because the guest tells the hypervisor what it needs.

- **Advantage:** It has lower CPU virtualization overhead for these operations.
- **Disadvantage:** The guest kernel must be modified.

Unmodified proprietary operating systems could not easily use this approach. Paravirtualization is still used for drivers, but hardware-assisted CPU virtualization now dominates.

**Analogy / real-life example:** Instead of trying to enter a restricted room and being stopped, the guest uses an official request desk.

**Remember:** Paravirtualization is cooperative; binary translation is more transparent.

### 3.4 Hardware-Assisted Virtualization

**In one line:** Intel VT-x and AMD-V give the CPU separate host and guest modes.

**Explanation:** Intel names the modes VMX root and VMX non-root. The hypervisor uses root mode. The guest runs in non-root mode and may believe it is in Ring 0. If the guest executes a sensitive instruction or hardware event needs attention, the CPU performs a VM Exit to hypervisor code.

- **VMCS**: Intel control structure for a virtual CPU.
- **VMCB**: AMD control block for a virtual CPU.
- **VM Entry**: switch from hypervisor to guest.
- **VM Exit**: switch from guest to hypervisor.

The hardware traps sensitive instructions, so a guest OS does not need to be modified. Modern hypervisors, including KVM, Xen HVM mode, VMware ESXi, Hyper-V, and Nitro-based systems, use VT-x or AMD-V.

**Analogy / real-life example:** The CPU itself has a locked guest door and a manager door, and it switches between them automatically.

**Remember:** Hardware-assisted virtualization is the modern default because it combines compatibility and efficiency.

### 3.5 Comparative summary

| Technique | Guest modification? | Main mechanism | Main overhead | Today |
|---|---|---|---|---|
| Full virtualization with binary translation | No | Rewrite sensitive instructions | Translation and code cache | Mostly deprecated |
| Paravirtualization | Yes | Guest makes hypercalls | Hypercall dispatch | Used partly through paravirtualized drivers |
| Hardware-assisted HVM | No | VM Exit/Entry through VT-x or AMD-V | State switches | Dominant |

## 4. Memory Virtualization

**In one line:** Guest virtual addresses must pass through guest and hypervisor memory maps before reaching real host memory.

**Explanation:** A guest program uses a Guest Virtual Address (GVA). The guest page table changes GVA to Guest Physical Address (GPA). The hypervisor's mapping changes GPA to Host Physical Address (HPA).

```mermaid
flowchart LR
    GVA[Guest Virtual Address] -->|Guest page table| GPA[Guest Physical Address]
    GPA -->|Hypervisor or hardware mapping| HPA[Host Physical Address]
```

### 4.1 Shadow Page Tables

**In one line:** In the software approach, the hypervisor keeps a direct GVA-to-HPA map.

**Explanation:** The hypervisor maintains one shadow page table for a guest process. It keeps the guest's real page table read-only or trapped. When the guest changes page-table data, the change traps into the hypervisor. The hypervisor updates the shadow table.

**Analogy / real-life example:** The guest has a map of names to apartment numbers, and the hypervisor keeps a private manager map of names to real building addresses.

**Remember:** Shadowing avoids a second memory walk but creates overhead on guest page-table writes and TLB misses.

### 4.2 Hardware-Assisted Memory Virtualization

**In one line:** EPT and NPT let the CPU walk guest and hypervisor page tables in hardware.

**Explanation:** Intel EPT and AMD NPT/RVI add a second page-table level:

- Guest table: GVA → GPA
- Hypervisor table: GPA → HPA

The CPU MMU handles both. The guest can update its page tables without every update causing a VM Exit.

For a 4-level guest table and a 4-level hypervisor table, a worst-case TLB miss can require 24 memory accesses: each guest-table level may require corresponding hypervisor-table work. Native single-level paging can require about 4 accesses.

Large TLBs, 2 MB huge pages, 1 GB huge pages, and dedicated EPT/NPT caching reduce this cost.

**Analogy / real-life example:** Instead of asking a manager after every address correction, the postal system follows two maps automatically.

**Remember:** Hardware nested paging removes many hypervisor traps but makes TLB misses more expensive.

### 4.3 Memory Overcommitment Techniques

**In one line:** A hypervisor can assign more configured guest memory than physical RAM, assuming guests do not all use every page.

| Technique | How it works | Advantage or cost |
|---|---|---|
| Ballooning | Guest balloon driver allocates memory, so guest OS reclaims and hypervisor reclaims backing pages | Uses guest information; needs guest cooperation |
| TPS / KSM | Finds identical guest pages and shares one copy-on-write page | Saves memory for duplicate operating-system files and pages |
| Hypervisor swapping | Hypervisor writes guest pages to disk | Works without guest cooperation but is slowest |

**Analogy / real-life example:** A hotel does not need enough beds for every room to be fully occupied every moment. It may also move low-priority luggage to storage.

**Remember:** Ballooning helps the guest decide; swapping is a heavier last resort.

## 5. I/O Virtualization

**In one line:** I/O virtualization has moved from slow software emulation toward direct hardware offload.

**Explanation:** I/O is a major virtualization cost because storage and network operations happen frequently. There are four common approaches:

| Approach | Mechanism | Performance | Guest awareness |
|---|---|---|---|
| Full device emulation | QEMU presents fake legacy hardware; guest operations trap and are emulated | Lowest | None |
| Paravirtualized I/O / virtio | Shared-memory ring buffers connect guest and hypervisor | Medium-high | Virtio drivers |
| SR-IOV | Physical PCIe device exposes Virtual Functions directly to guests | Near-native | VF driver |
| Hardware offload | Dedicated cards and ASICs handle I/O outside host CPU | Near-native; little or no host CPU tax | ENA/NVMe and similar drivers |

```mermaid
flowchart LR
    E[Full device emulation] --> V[virtio paravirtualized I/O]
    V --> S[SR-IOV virtual functions]
    S --> H[Nitro-style dedicated hardware offload]
```

**Analogy / real-life example:** Emulation is a careful interpreter translating every request. Virtio is a fast shared inbox. SR-IOV gives a guest a direct service window. Dedicated hardware is a purpose-built I/O department.

**Remember:** As work moves out of the hypervisor CPU and into a guest-aware or hardware component, overhead falls.

## 6. Scheduling in the Hypervisor

**In one line:** The hypervisor scheduler chooses which vCPU runs on which physical core.

**Explanation:** A normal OS schedules threads. A hypervisor schedules vCPUs. If it assigns more vCPUs than physical cores, guests compete for execution time.

**Key ideas:**

- **vCPU overcommit:** total configured vCPUs divided by physical cores.
- **CPU ready time / steal time:** time a vCPU is ready but waiting for a core.
- `%steal`: Linux guest's visible indication of CPU time taken by overcommitment or host contention.
- **Co-scheduling:** sibling vCPUs of a multi-vCPU VM should be synchronized enough that the guest OS and spinlocks do not stall.
- **NUMA-aware scheduling:** the hypervisor keeps VM memory and vCPUs near the same NUMA node because remote memory access is slower.

**Analogy / real-life example:** A lunch counter has fewer registers than customers. CPU ready time is the line even after your order is ready to process.

**Remember:** High steal time is a warning sign that scheduling pressure is likely.

## 7. Live Migration

**In one line:** Live migration moves a running VM to another host with a short interruption.

```mermaid
flowchart LR
    A[VM on source host] --> B[Copy memory and state]
    B --> C{Migration method}
    C --> D[Pre-copy: copy repeatedly, then stop briefly]
    C --> E[Post-copy: move state first, fetch memory later]
```

### 7.1 Pre-copy live migration

**In one line:** The VM keeps running while the hypervisor repeatedly copies changed memory.

**Explanation:**

1. The VM continues on the source.
2. The hypervisor copies its entire memory image.
3. It tracks changed pages with a dirty page bitmap.
4. It repeatedly copies only dirtied pages.
5. When the dirty set is small or the iteration limit is reached, the VM pauses briefly.
6. The hypervisor copies the final small change set and CPU/device state.
7. Execution resumes on the destination.

**Convergence condition:** Dirty Page Rate `<` Network Transfer Rate.

If pages change faster than they can be sent, migration may not converge. The hypervisor may force a longer stop-and-copy or abort.

**Analogy / real-life example:** A moving truck sends most boxes first. Workers keep carrying away newly dirty or changed items. At the end, everyone pauses briefly to move the final few items.

**Remember:** Pre-copy is usually safer because the source keeps a valid copy until the final step.

### 7.2 Post-copy live migration

**In one line:** The VM resumes first and requests memory pages later.

**Explanation:** The source pauses briefly and sends CPU/device state and an empty memory map to the destination. The VM resumes. As it touches pages, page faults trigger network requests for pages still on the source. Remaining pages may also be pushed in the background.

- It uses less total data in some cases.
- It has a shorter initial pause.
- A page fault can wait for network access.
- If the network fails, VM state is split across both hosts and may be incomplete.

**Analogy / real-life example:** Move into a new house first, then ask for one piece of furniture whenever you need it.

**Remember:** Faster initial resume comes with higher page-fault latency and more correctness risk.

## 8. Hypervisor Security

**In one line:** Isolation is the central security promise of virtualization.

```mermaid
flowchart TD
    A[Guest VM] -->|Normal access| B[Virtual devices and hypervisor]
    B --> C[Physical hardware]
    D[Malicious guest] -. Attempted escape .-> B
    B -. Isolation policy .-> E[Other guest VMs]
```

### 8.1 Isolation guarantee and VM escape

**In one line:** A compromised VM must not control the hypervisor, host, or another VM.

**Explanation:** VM escape occurs when a guest break-out reaches hypervisor or host privilege. Emulated devices have been a common source because they contain complex software that parses untrusted guest input.

**Analogy / real-life example:** A tenant should never be able to turn an apartment door into a master key for the entire building.

**Remember:** Device emulation is risky because it gives untrusted data to privileged code.

### 8.2 Side-channel attacks across co-resident tenants

**In one line:** Attackers may infer secrets by watching shared hardware timing, even without direct access.

| Attack class | Shared resource |
|---|---|
| Cache timing: Prime+Probe, Flush+Reload | L2/L3 CPU cache |
| Spectre / Meltdown family | Speculative execution and branch prediction across privilege boundaries |
| Rowhammer-style | DRAM row buffers |

Mitigations include CPU microcode, scheduling VMs away from mutually distrusting workloads or sibling hyperthreads, and dedicated physical hosts. AWS Dedicated Hosts provide dedicated-host protection for this threat model.

**Analogy / real-life example:** Even when two rooms are locked, an attacker outside might measure how often a shared water pipe makes noise and learn a tenant's habits.

**Remember:** Isolation must include software, timing, and microarchitectural resources.

### 8.3 Reducing the Trusted Computing Base

**In one line:** Security improves when less privileged code can violate isolation.

**Explanation:** A monolithic hypervisor plus large device-emulation code has a large TCB. Modern designs reduce it with disaggregated driver domains, microkernel-style components, and fixed-function hardware. Dedicated ASIC or card logic performs a fixed I/O task and does not expose general-purpose instruction execution like software.

**Analogy / real-life example:** A building with fewer master keys is safer than a building where every department has full master-key access.

**Remember:** Smaller TCB means fewer privileged components and generally a smaller attack surface.

## 9. Suggested Numerical / Formula-Based Problem Bank

These are exercises suggested by the original. No numerical values or solved sums are given.

1. **vCPU overcommit:** Use the vCPU ratio. If `steal` is high, discuss whether scheduling pressure exists.
2. **Memory overcommit:** Given host RAM and guest memory sizes, calculate the ratio and see how many extra guests fit under a target ratio.
3. **EPT/NPT page walk cost:** Compare native and nested page walks.
4. **Live migration convergence:** Compare dirty page rate with transfer rate.
5. **I/O overhead:** Convert operations per second and microseconds per operation into CPU seconds and remaining CPU capacity.

### 9.1 Similar practice questions

**Practice 1 — Memory overcommit**

Host RAM is 64 GB. Four guests are configured with 20 GB each.  
**Answer:** Ratio = `(4 × 20) / 64 = 80 / 64 = 1.25`. The host is overcommitted by 25%.

**Practice 2 — vCPU overcommit**

A host has 8 physical cores. Guests request 12 vCPUs in total.  
**Answer:** Ratio = `12 / 8 = 1.5`. This is a 1.5:1 vCPU overcommit.

**Practice 3 — Live migration**

If a workload dirties 500 pages/second and the network transfers 800 pages/second, migration can make progress. Since `500 < 800`, pre-copy can converge in theory.

## 4. Formulas, Rules & Theorems

### Popek and Goldberg VMM properties

- Equivalence / Fidelity
- Resource control / Safety
- Efficiency / Performance

**Exact meaning:** The source gives no single equation for these properties.  
**Use:** Check whether a virtualization system behaves like real hardware, prevents guest bypass, and mostly runs guest code directly.

**Small example:** A VM executes an ordinary loop directly on the CPU. That supports efficiency. Hardware traps only the guest's restricted operation. That supports safety.

### Memory Overcommit Ratio

**Original formula:**
$$\text{Memory Overcommit Ratio} = \frac{\sum \text{Configured Guest Memory}}{\text{Physical Host RAM}}$$

- `Configured Guest Memory`: sum of the memory amounts promised or assigned to all guests.
- `Physical Host RAM`: real memory available in the host.
- Ratio `> 1`: configured memory is larger than physical RAM.
- Sustained high use at ratio `> 1`: ballooning or swapping may hurt performance.

**Worked example:** Host RAM = 64 GB; guest configurations = 24 GB + 24 GB + 24 GB.

1. Add guest memory: `24 + 24 + 24 = 72 GB`.
2. Divide by host RAM: `72 / 64`.
3. The result is `1.125`.
4. **Final answer:** The host has a 1.125:1 memory overcommit ratio, or 12.5% overcommit.

### vCPU Overcommit Ratio

**Formula stated in the source:**
$$\text{vCPU Overcommit Ratio} = \frac{\sum \text{Configured vCPUs}}{\text{Physical Cores}}$$

- Configured vCPUs are the virtual CPU counts promised to guests.
- Physical cores are real CPU cores.
- A large ratio can increase ready/steal time.

**Worked example:** Host = 8 cores; one guest = 6 vCPUs and a second = 6 vCPUs.

1. Total vCPUs = `6 + 6 = 12`.
2. Divide: `12 / 8 = 1.5`.
3. **Final answer:** The host has a 1.5:1 vCPU overcommit ratio.

### Pre-copy Migration Convergence

**Original informal condition:**
$$\text{Migration converges if } \text{Dirty Page Rate} < \text{Network Transfer Rate}$$

- Dirty page rate: pages changed per second.
- Network transfer rate: pages or bytes the network can copy per second.
- If dirtying is slower than transfer, the VM's dirty set can shrink.
- If dirtying is faster, pre-copy may not converge and may stop or abort.

**Worked example:** Dirty pages = 300 per second; network transfer = 500 per second.

1. Compare `300` and `500`.
2. `300 < 500`.
3. **Final answer:** The migration can converge in theory.

### Memory Address Chain

**Original concept:**
$$\text{GVA} \xrightarrow{\text{guest page tables}} \text{GPA} \xrightarrow{\text{hypervisor mapping}} \text{HPA}$$

- GVA: address seen by guest program.
- GPA: guest's physical address.
- HPA: real host physical address.

**Worked example:** A guest program asks for GVA `1000`. Its page table maps it to GPA `5000`. EPT/NPT maps GPA `5000` to HPA `8000`. The CPU reads real memory address `8000`.

### EPT/NPT Worst-Case TLB Miss

**Rule from the source:** A 4-level guest table plus a 4-level hypervisor table can require up to 24 memory accesses for a single TLB miss. Native 4-level paging requires up to 4.

**Worked example:** Nested paging = `24 accesses`; native paging = `4 accesses`.

1. Subtract: `24 - 4 = 20`.
2. The nested worst case is 6 times native if only these counts are compared: `24 / 4 = 6`.
3. **Final answer:** This is a worst-case cost illustration, not the result of every real workload.

## 5. Diagrams & Figures

### Figure 1: Virtualization Stack

```mermaid
flowchart TD
    G1[Guest VM 1] --> H[Hypervisor / VMM]
    G2[Guest VM 2] --> H
    G3[Guest VM 3] --> H
    H --> P[Physical CPU, memory, storage, network]
```

**How to read it:** Start at a guest VM. Follow the resource request to the hypervisor. The hypervisor controls and shares the physical hardware.

### Figure 2: CPU Virtualization Choices

```mermaid
flowchart LR
    T[x86 privilege problem] --> BT[Binary translation]
    T --> PV[Paravirtualization]
    T --> HW[VT-x / AMD-V]
    BT --> BT1[Unmodified guest, rewrite sensitive instructions]
    PV --> PV1[Modified guest, hypercalls]
    HW --> HW1[VMX root and non-root modes]
```

**How to read it:** The same privilege problem has three branches. Compare guest modification, mechanism, and overhead.

### Figure 3: Memory Address Translation

```mermaid
flowchart LR
    GVA[Guest Virtual Address] --> GPA[Guest Physical Address]
    GPA --> HPA[Host Physical Address]
```

**How to read it:** Follow from left to right. Guest page tables perform the first map. The hypervisor or nested-paging hardware performs the second map.

### Figure 4: I/O Evolution

```mermaid
flowchart LR
    E[Full emulation] -->|Add shared-memory rings| V[virtio]
    V -->|Direct virtual functions| S[SR-IOV]
    S -->|Dedicated offload| N[Nitro-style hardware]
```

**How to read it:** Follow from slower software emulation to faster guest-aware and hardware approaches.

### Figure 5: Live Migration

```mermaid
stateDiagram-v2
    [*] --> RunningOnSource
    RunningOnSource --> IterativeCopy: Pre-copy
    IterativeCopy --> IterativeCopy: Re-copy dirty pages
    IterativeCopy --> StopAndCopy: Dirty set converged
    StopAndCopy --> RunningOnDestination
    RunningOnSource --> PostCopyPause: Post-copy
    PostCopyPause --> RunningOnDestination
    RunningOnDestination --> [*]
```

**How to read it:** Pre-copy repeats memory copies and pauses at the end. Post-copy pauses briefly, resumes at the destination, and fetches missing memory as needed.

### Figure 6: Isolation and Threat Boundaries

```mermaid
flowchart TD
    T[Trusted host and hypervisor] --> G1[Guest 1]
    T --> G2[Guest 2]
    G1 -. Possible VM escape .-> T
    G1 -. Side-channel attempt .-> G2
```

**How to read it:** The hypervisor is the trusted middle layer. Isolation should prevent either direct escape or information leakage to another guest.

## 6. Solved Examples & Sums

The original file contains no complete solved numerical examples. It does contain formula-based problem-bank suggestions and convergence rules. Worked examples for each formula are provided in Section 4, and the following examples cover the original problem themes.

### Solved Example 1: Memory overcommit and admission

**Original question type:** Given physical RAM and guest memory sizes, compute the ratio.

**Data:** Host RAM = 128 GB. Guest memory = 40 GB + 50 GB + 45 GB.

1. Add guest memory: `40 + 50 + 45 = 135 GB`.
2. Divide configured memory by host RAM: `135 / 128`.
3. **Final answer:** Ratio = `1.0546875`, or about `1.055:1`. The host is about 5.5% overcommitted.

**Similar practice question:** Host RAM = 96 GB; two 60 GB guests. **Answer:** Ratio = `120 / 96 = 1.25`.

### Solved Example 2: vCPU scheduling pressure

**Original question type:** Compute vCPU overcommit and discuss observed steal time.

**Data:** 16 physical cores; three guests with 8, 7, and 5 vCPUs; observed steal time = 15%.

1. Total vCPUs = `8 + 7 + 5 = 20`.
2. Divide by cores: `20 / 16 = 1.25`.
3. A 15% steal value means the guest waited for CPU time for 15% of some measured period.
4. **Final answer:** The ratio is 1.25:1 and 15% steal suggests noticeable scheduling pressure.

**Similar practice question:** 4 cores and 10 vCPUs with 2% steal. **Answer:** 2.5:1 overcommit; low steal suggests pressure is not severe currently.

### Solved Example 3: Page-table walk cost

**Original question type:** Compare worst-case nested and native page-table access counts.

**Data:** Nested 4-level guest table + 4-level hypervisor table. Native 4-level table.

1. Nested worst case = 24 memory accesses.
2. Native worst case = 4 memory accesses.
3. Compare difference: `24 - 4 = 20` additional accesses.
4. Multiply factor: `24 / 4 = 6`.
5. **Final answer:** Nested paging can cost up to 6 times as many memory accesses in this worst-case count, but TLBs and huge pages reduce real misses.

**Similar practice question:** If nested paging averages 12 accesses and native averages 4, calculate the ratio. **Answer:** `12 / 4 = 3`, so nested paging is 3 times native in that scenario.

### Solved Example 4: I/O CPU use

**Original question type:** Compare I/O CPU overhead.

**Data:** 100,000 operations per second. Full emulation costs 8 microseconds per operation. A 16-core host has 16 CPU-seconds available per second.

1. Convert 8 microseconds to seconds: `8 / 1,000,000 = 0.000008` seconds.
2. CPU seconds used: `100,000 × 0.000008 = 0.8`.
3. Remaining host CPU: `16 - 0.8 = 15.2` CPU-seconds.
4. **Final answer:** Full-emulated I/O consumes 0.8 core-seconds per wall-clock second, leaving 15.2 core-seconds.

**Similar practice question:** 50,000 operations/second at 2 microseconds each on 8 cores. **Answer:** CPU used = `50,000 × 0.000002 = 0.1` core-second; remaining = `7.9`.

## 7. Quick Revision Sheet

- Hypervisor: abstraction, multiplexing, and isolation layer for VMs.
- Popek and Goldberg: Equivalence, Resource control, and Efficiency.
- Type-1: runs directly on hardware. Type-2: runs on a host OS.
- KVM: Linux kernel integrated hypervisor core; QEMU: emulated devices.
- Ring 0 problem: guest kernels and hypervisor compete for privilege.
- Binary translation: rewrite sensitive guest instructions.
- Paravirtualization: modify the guest and use hypercalls.
- VT-x/AMD-V: hardware VM modes and VM Exit/Entry.
- VMCS on Intel and VMCB on AMD store virtual CPU state and controls.
- Memory chain: GVA → GPA → HPA.
- Shadow tables: software GVA→HPA shadows; guest page-table writes can trap.
- EPT/NPT: hardware nested page tables reduce trapping.
- TLB misses with nested paging can be more costly; huge pages help.
- Memory overcommit formula: configured guest memory / host RAM.
- Ballooning: cooperate with guest memory manager.
- TPS/KSM: share identical copy-on-write pages.
- Hypervisor swap: last-resort disk storage for guest pages.
- vCPU overcommit formula: configured vCPUs / physical cores.
- Ready/steal time: waiting vCPU time; `%steal` signals pressure.
- NUMA: keep memory and vCPUs near each other.
- I/O evolution: emulation → virtio → SR-IOV → dedicated offload.
- Pre-copy: copy, track dirty pages, repeat, pause, final copy.
- Pre-copy converges if dirty page rate is below network transfer rate.
- Post-copy: resume first, fetch memory pages later.
- VM escape: guest crosses isolation.
- Side channels: shared cache, speculation, or memory effects leak information.
- TCB minimization: less privileged code means fewer opportunities for escape.

## 8. Self-Test Questions

1. **Easy:** What is a hypervisor?  
   **Answer:** A control layer that creates and manages virtual machines.

2. **Easy:** Name Popek and Goldberg's three VMM properties.  
   **Answer:** Equivalence, resource control, and efficiency.

3. **Easy:** Which hypervisor type runs directly on physical hardware?  
   **Answer:** Type-1.

4. **Easy:** What role does QEMU play with KVM?  
   **Answer:** It provides device and BIOS emulation while KVM handles CPU/memory virtualization.

5. **Medium:** Why can ordinary x86 trap-and-emulate fail?  
   **Answer:** Some sensitive instructions do not reliably trap from lower privilege levels.

6. **Medium:** Compare binary translation and paravirtualization.  
   **Answer:** Binary translation rewrites unmodified guest code; paravirtualization modifies the guest to use hypercalls.

7. **Medium:** What are GVA, GPA, and HPA?  
   **Answer:** Guest virtual address, guest physical address, and host physical address.

8. **Medium:** Why can hardware nested paging be slower on a TLB miss?  
   **Answer:** The CPU must walk two sets of page tables.

9. **Hard:** How does ballooning differ from hypervisor swapping?  
   **Answer:** Ballooning works with the guest memory manager to reclaim guest pages. Hypervisor swapping decides and writes guest pages without guest help.

10. **Hard:** Compare pre-copy and post-copy live migration.  
    **Answer:** Pre-copy repeats memory copies and pauses only for the final delta, keeping a source copy. Post-copy resumes quickly and fetches pages later, with network-failure and latency risks.

11. **Hard:** Why can a hypervisor with excellent software isolation still face side-channel risk?  
    **Answer:** Guests can share cache, branch, or memory hardware and observe timing differences.

12. **Hard:** What is the trusted computing base and why should it be minimized?  
    **Answer:** It is all code and hardware trusted to enforce security. Less of it reduces the chance of a flaw causing VM escape.

## 9. Coverage Checklist

| Original heading / topic | Covered in section | ✅ |
|---|---|---|
| Hypervisor definition and position in stack | Big Picture; Section 1; Key Terms | ✅ |
| Popek and Goldberg Equivalence, Resource control, Efficiency | Section 1; Formula Rules | ✅ |
| Type-1 vs Type-2 hypervisors | Section 2 | ✅ |
| Type-1 and Type-2 property table | Section 2 table | ✅ |
| KVM hybrid case | Section 2.1 | ✅ |
| QEMU device emulation and Nitro relationship | Section 2.1 | ✅ |
| CPU privilege-ring problem | Section 3.1 | ✅ |
| Ring 0 to Ring 3 explanation | Section 3.1; Key Terms | ✅ |
| Binary translation / ring deprivileging | Section 3.2 | ✅ |
| Critical instruction examples: SGDT, SIDT, POPF | Section 3.2 | ✅ |
| Binary translation advantage and disadvantage | Section 3.2 | ✅ |
| Paravirtualization / Xen / hypercalls | Section 3.3 | ✅ |
| Paravirtualization advantage and disadvantage | Section 3.3 | ✅ |
| VT-x / AMD-V hardware-assisted virtualization | Section 3.4 | ✅ |
| VMX root/non-root, VMCS/VMCB, VM Entry/Exit | Section 3.4 | ✅ |
| CPU virtualization comparative table | Section 3.5 | ✅ |
| Memory GVA → GPA → HPA chain | Section 4; Formula Rules | ✅ |
| Shadow page tables | Section 4.1 | ✅ |
| EPT / AMD NPT/RVI | Section 4.2 | ✅ |
| Two-dimensional page walk and worst-case 24 accesses | Section 4.2; Formula Rules | ✅ |
| TLB miss mitigation and huge pages | Section 4.2 | ✅ |
| Memory overcommit ratio formula | Section 4.3; Formula Rules | ✅ |
| Ballooning | Section 4.3; Summary; Self-Test | ✅ |
| Transparent Page Sharing / KSM | Section 4.3; Summary | ✅ |
| Hypervisor swapping | Section 4.3; Summary | ✅ |
| I/O virtualization four approaches | Section 5; Diagram 4 | ✅ |
| Full emulation example: e1000, IDE | Section 5 | ✅ |
| virtio / shared-memory ring | Section 5 | ✅ |
| SR-IOV and Virtual Functions | Section 5 | ✅ |
| Nitro Cards hardware I/O offload | Section 5 | ✅ |
| I/O approach table | Section 5 table | ✅ |
| Hypervisor CPU scheduling | Section 6 | ✅ |
| vCPU overcommit formula | Section 6; Formula Rules | ✅ |
| CPU ready time / `%steal` | Section 6; Summary | ✅ |
| Co-scheduling | Section 6 | ✅ |
| NUMA-aware scheduling | Section 6 | ✅ |
| Pre-copy live migration steps | Section 7.1 | ✅ |
| Dirty page bitmap and dirty page rate | Section 7.1 | ✅ |
| Stop-and-copy | Section 7.1 | ✅ |
| Pre-copy convergence condition | Section 7.1; Formula Rules | ✅ |
| Post-copy live migration | Section 7.2 | ✅ |
| Post-copy tradeoffs and network-failure risk | Section 7.2 | ✅ |
| VM isolation and VM escape | Section 8.1 | ✅ |
| Emulated-device escape origin | Section 8.1 | ✅ |
| Cache timing Prime+Probe / Flush+Reload | Section 8.2 | ✅ |
| Spectre / Meltdown and Rowhammer | Section 8.2 | ✅ |
| Side-channel mitigations, microcode, scheduling, Dedicated Hosts | Section 8.2 | ✅ |
| Trusted Computing Base and TCB minimization | Section 8.3 | ✅ |
| Xen disaggregation and microkernel/Nitro themes | Section 8.3 | ✅ |
| Numerical problem bank: vCPU | Section 9; Solved Examples | ✅ |
| Numerical problem bank: memory | Section 9; Solved Examples | ✅ |
| Numerical problem bank: EPT/NPT cost | Section 9; Solved Examples | ✅ |
| Numerical problem bank: migration convergence | Section 9; Solved Examples | ✅ |
| Numerical problem bank: I/O overhead | Section 9; Solved Examples | ✅ |
| Summary concept map | Quick Revision Sheet | ✅ |
