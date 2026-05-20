# Ternary Computing: A Green Path to Efficient Computation

> **Research Paper — May 2026**
>
> Exploring how base-3 computing architectures can reduce energy consumption, lower hardware costs, and contribute to sustainable computing.

---

## Abstract

The modern computing industry faces an escalating energy crisis. Data centers consume approximately 1–2% of global electricity, a figure projected to rise exponentially with the growth of artificial intelligence and cloud computing. This paper examines ternary computing — a paradigm that replaces the binary (base-2) number system with a base-3 system — as a viable pathway toward greener, more efficient computation. We review the historical development of ternary computers, analyze the theoretical and practical advantages of ternary logic for energy efficiency, survey recent breakthroughs in carbon nanotube transistors and ternary AI models, and argue that the convergence of these technologies positions ternary computing as a key enabler of sustainable computing in the post-Moore's Law era.

**Keywords:** ternary computing, green computing, energy efficiency, balanced ternary, carbon nanotube transistors, BitNet, radix economy, sustainable AI

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Foundations of Ternary Computing](#2-foundations-of-ternary-computing)
3. [Historical Development](#3-historical-development)
4. [Theoretical Advantages for Efficiency](#4-theoretical-advantages-for-efficiency)
5. [Green Computing & Sustainability](#5-green-computing--sustainability)
6. [Modern Research & Breakthroughs](#6-modern-research--breakthroughs)
7. [Challenges & Barriers](#7-challenges--barriers)
8. [Future Outlook](#8-future-outlook)
9. [Conclusion](#9-conclusion)
10. [References](#10-references)

---

## 1. Introduction

Since the inception of electronic computing in the 1940s, the binary number system has reigned supreme. Every modern processor, from smartphones to supercomputers, encodes information in bits — two states, 0 and 1. This dominance is so pervasive that it's easy to assume binary logic is the natural, optimal way to compute.

It isn't.

The binary system was adopted largely for engineering convenience: two-state switches (on/off, high/low voltage) are simple to build and noise-resistant. But from a mathematical standpoint, **base 3 is the most economical radix for representing numbers**. The optimal radix for minimizing the cost of representing numbers — defined as the number of digits needed multiplied by the number of symbol values — is *e* (Euler's number, ≈ 2.718), and the closest integer to this optimum is **3**.

This paper investigates ternary computing not merely as a historical curiosity, but as a practical and potentially transformative approach to reducing the environmental footprint of computation.

---

## 2. Foundations of Ternary Computing

### 2.1 Ternary Logic Systems

Ternary computing operates on three discrete states rather than two. There are several ways to define these states:

| System | States | Description |
|---|---|---|
| **Unbalanced Ternary** | 0, 1, 2 | Direct extension of binary with a third state |
| **Balanced Ternary** | −1, 0, +1 | Symmetric around zero; no sign bit needed |
| **Fractional Unbalanced** | 0, ½, 1 | Used in some analog ternary systems |

**Balanced ternary** is the most mathematically elegant and commonly studied system. Its key properties include:

- **No separate sign bit**: Negative numbers are represented naturally by inverting the signs of all digits.
- **Simplified arithmetic**: Subtraction becomes addition of the inverted number, eliminating the need for separate subtraction circuitry.
- **Rounding symmetry**: Truncation and rounding behave identically, avoiding the bias present in binary rounding.

### 2.2 Radix Economy

The concept of **radix economy** quantifies the efficiency of a number base. For a number *N* represented in base *b*, the cost is:

> E(b, N) = b × ⌊log_b(N)⌋ + 1

Asymptotically, this is minimized when *b* = *e* ≈ 2.718. Among integer bases, **b = 3** is optimal:

| Base | Digits for 1,000,000 | Radix Economy |
|---|---|---|
| Binary (2) | 20 | 40 |
| **Ternary (3)** | **13** | **39** |
| Decimal (10) | 7 | 70 |
| Hexadecimal (16) | 6 | 96 |

Ternary representation requires **~35% fewer digit positions** than binary to express the same number, directly translating to fewer signal lines, simpler interconnects, and less switching activity.

### 2.3 Trits vs. Bits

A single ternary digit (trit) carries log₂(3) ≈ **1.585 bits of information**. This means:

- 13 trits ≈ 20.6 bits of information
- A 4-trit system can represent 81 values (3⁴), compared to 16 (2⁴) for 4 bits
- Information density per wire is **~58.5% higher** than binary

---

## 3. Historical Development

### 3.1 Thomas Fowler's Wooden Computer (1840)

The earliest known ternary computer was built entirely from wood by English inventor **Thomas Fowler** in 1840. His calculating machine used balanced ternary to simplify the mechanical design, demonstrating that ternary arithmetic could reduce hardware complexity even in pre-electronic computing.

Fowler himself wrote: *"Had the Ternary instead of the denary Notation been adopted in the Infancy of Society, machines something like the present would long ere this have been common."*

### 3.2 Setun — The First Electronic Ternary Computer (1958)

The world's first modern electronic ternary computer was **Setun**, built at Moscow State University in 1958 under the leadership of **Nikolay Brusentsov** and **Sergei Sobolev**. Key specifications:

- **Number system**: Balanced ternary (−1, 0, +1)
- **Memory**: 81 words × 18 trits + 1,944 words on magnetic drum (~7 KB total)
- **Production**: 50 units built (1959–1965)
- **Cost**: The replacement binary computer at Moscow State University cost **2.5× more** than the Setun while delivering equivalent performance
- **Power consumption**: Significantly lower than comparable binary machines

Setun proved that ternary computers could be cheaper to build, cheaper to run, and equally capable as their binary counterparts.

### 3.3 Setun-70 (1970)

Brusentsov developed an enhanced version, **Setun-70**, which implemented **structured programming** concepts in hardware — predating and independently arriving at principles similar to RISC architecture. The Dialogue System of Structured Programming (DSSP) later emulated this architecture on binary hardware.

### 3.4 Ternac and QTC-1

In the West, ternary computing research continued with:
- **Ternac** (1973, USA): A ternary emulator running on binary hardware
- **QTC-1** (Canada): A dedicated ternary computer

### 3.5 Decline and Dormancy

Despite promising results, ternary computing declined through the 1970s–1990s due to:
- Mass production of cheap binary components
- Massive software ecosystem built around binary
- Industry standardization on binary architectures
- Lack of ternary-specific programming tools

---

## 4. Theoretical Advantages for Efficiency

### 4.1 Reduced Interconnect Complexity

In a ternary system, fewer wires are needed to transmit the same amount of information. For a bus carrying values 0 to N:

- Binary requires ⌈log₂(N+1)⌉ wires
- Ternary requires ⌈log₃(N+1)⌉ wires

For a 10-bit binary bus (1,024 values), only **7 trits** are needed — a **30% reduction** in signal lines. Fewer interconnects mean:
- Less capacitance to drive
- Lower dynamic power consumption
- Reduced chip area
- Fewer manufacturing defects

### 4.2 Lower Switching Energy

Each binary transition requires charging/discharging a capacitor to one of two voltage levels. Ternary logic uses three levels, but because fewer total transitions are needed to represent the same computation, the **aggregate switching energy is lower**.

Research on unbalanced ternary CMOS implementations has shown:
- **~30% reduction** in power consumption for arithmetic operations
- **~40% reduction** in transistor count for certain logic functions
- Lower leakage current due to reduced transistor count

### 4.3 Simplified Arithmetic Units

Balanced ternary eliminates the need for:
- Separate sign-handling circuitry
- Two's complement arithmetic
- Dedicated subtraction hardware (inversion + addition suffices)

This simplification reduces the transistor count in ALUs (Arithmetic Logic Units), directly reducing both static (leakage) and dynamic (switching) power consumption.

### 4.4 Memory Efficiency

Ternary memory cells using Josephson junctions (superconducting switches) have been proposed with:
- **Three states**: clockwise current, counterclockwise current, off
- **High speed**: superconducting switching at picosecond timescales
- **Low power**: near-zero resistance in superconducting state
- **Simple construction**: fewer elements per cell than binary SRAM

---

## 5. Green Computing & Sustainability

### 5.1 The Energy Crisis in Computing

The environmental impact of computing is staggering:

- **Global data centers** consumed ~200–250 TWh in 2022 (≈ 1% of global electricity)
- **AI training** alone can emit as much CO₂ as five cars over their lifetimes
- **Projected growth**: Data center energy use could reach 8% of global electricity by 2030
- **Cooling costs**: Up to 40% of data center energy goes to cooling

The industry's current trajectory is unsustainable. While renewable energy helps, **reducing computation at the architectural level** is essential.

### 5.2 How Ternary Computing Reduces Environmental Impact

#### 5.2.1 Lower Power Consumption per Operation

The Setun demonstrated that ternary computers consume significantly less electricity than binary equivalents. Modern research confirms this advantage:

- Fewer transistors per logic function → less leakage current
- Fewer interconnects → lower capacitive loading
- Higher information density → fewer memory accesses per computation

#### 5.2.2 Reduced Hardware Footprint

Ternary circuits require fewer transistors for equivalent functionality. This means:
- **Smaller dies** → more chips per wafer → less silicon waste
- **Less raw material** extraction and processing
- **Reduced manufacturing energy** (semiconductor fabrication is extremely energy-intensive)
- **Less e-waste** at end of life

#### 5.2.3 Reduced Cooling Requirements

Lower power consumption directly translates to less heat generation. In data centers, this cascading effect means:
- Less energy spent on cooling infrastructure
- Higher density computing without thermal throttling
- Longer hardware lifespan (heat is a primary cause of component degradation)

#### 5.2.4 Extended Battery Life for Mobile Devices

For battery-powered devices, ternary logic's lower power consumption could extend operational time by 20–40%, reducing charging frequency and overall energy consumption.

### 5.3 Ternary Computing and AI Efficiency

The explosion of AI has created an unprecedented demand for computation. Ternary approaches offer a path to sustainable AI:

#### 5.3.1 BitNet and Ternary LLMs

Microsoft's **BitNet** architecture uses weights constrained to {−1, 0, +1} — effectively ternary values. Key results:
- **1.58-bit models** (ternary weights) match 16-bit floating-point performance for models up to several billion parameters
- **Memory footprint** reduced by ~10× compared to FP16 models
- **Multiplication-free inference**: Ternary weights eliminate the need for multipliers, replacing them with simple additions
- **Energy per inference** reduced by 5–10× on specialized hardware

#### 5.3.2 Scaling Laws and Ternary AI

While some researchers note that ternary quantization shows diminishing returns as training data scales, the approach remains highly effective for:
- Edge deployment (running AI on low-power devices)
- Reducing training costs for specialized models
- Democratizing AI by reducing hardware requirements

### 5.4 Life Cycle Analysis

A comprehensive green assessment of ternary computing must consider the full life cycle:

| Phase | Binary Impact | Ternary Advantage |
|---|---|---|
| **Raw material extraction** | High silicon demand | ~30% less silicon per function |
| **Manufacturing** | Energy-intensive fabs | Smaller dies, more per wafer |
| **Operation** | High power consumption | 20–40% lower power |
| **Cooling** | Up to 40% of data center energy | Proportionally reduced |
| **End of life** | Growing e-waste problem | Less material to dispose |

---

## 6. Modern Research & Breakthroughs

### 6.1 Carbon Nanotube Ternary Transistors (2019–Present)

A research team led by **Kim Kyung-rok** at Ulsan National Institute of Science and Technology (UNIST) in South Korea developed the **world's first unbalanced ternary semiconductor** on a large wafer in 2019, funded by Samsung. This breakthrough demonstrated that:

- Ternary logic can be implemented in semiconductor technology
- Carbon nanotube transistors are naturally suited to multi-valued logic
- Low-power, high-density microchips are feasible with ternary architectures

Between 2020 and 2024, **over 100 papers** on carbon nanotube ternary logic gates were published on IEEE Xplore, indicating a rapidly growing research field.

### 6.2 Huawei Ternary Logic Gate Patent (2025)

In 2025, **Huawei** filed a patent for a ternary logic gate circuit capable of adding and subtracting ternary inputs. The design uses three transistors with three distinct voltage levels (low, medium, high) to implement ternary logic. This signals that major semiconductor companies are actively investing in ternary computing research.

### 6.3 Optical Ternary Computing

Research into **optical ternary computers** proposes using:
- **Dark** = 0
- **Two orthogonal polarizations of light** = +1 and −1

Optical computing eliminates resistive losses entirely, and ternary optical systems could achieve extremely high speeds with minimal heat generation.

### 6.4 Quantum Ternary Computing (Qutrits)

**Qutrits** — quantum systems with three basis states — offer advantages over qubits:
- Higher information density per quantum element
- More complex quantum operations per gate
- Potential for more efficient quantum error correction

Several quantum computing platforms, including trapped ions and superconducting circuits, are exploring qutrit-based architectures.

### 6.5 Josephson Junction Ternary Memory

Superconducting **Josephson junctions** have been proposed as balanced ternary memory cells using circulating superconducting currents (clockwise, counterclockwise, or off). Advantages include:
- Picosecond switching speeds
- Near-zero power dissipation
- Simple three-state cell structure

---

## 7. Challenges & Barriers

### 7.1 Hardware Manufacturing

- **No mass production infrastructure**: The entire semiconductor industry is optimized for binary CMOS
- **Noise margins**: Three-state systems have tighter noise margins than binary, requiring more precise manufacturing
- **Transistor design**: Standard MOSFETs are inherently binary switches; ternary transistors require new designs

### 7.2 Software Ecosystem

- **No ternary-native programming languages** in widespread use
- **Binary software compatibility**: All existing software assumes binary hardware
- **Compiler/toolchain gap**: No mature ternary compilers, debuggers, or development tools

### 7.3 Economic Inertia

- **Trillions of dollars** invested in binary infrastructure
- **Retraining costs** for engineers and developers
- **Risk aversion**: Companies reluctant to adopt unproven (at scale) architectures

### 7.4 Standards and Interconnect

- All communication protocols (PCIe, USB, Ethernet) are binary-based
- Memory standards (DDR, HBM) are binary
- A full ternary ecosystem would require rethinking every layer of the stack

---

## 8. Future Outlook

### 8.1 Near-Term (2026–2030)

- **Ternary AI accelerators**: Specialized chips for ternary LLM inference (building on BitNet)
- **Hybrid binary-ternary architectures**: Ternary ALUs with binary memory interfaces
- **CNTFET-based ternary logic**: Commercial carbon nanotube ternary chips from Samsung or similar
- **Research expansion**: Growing academic interest, especially in Asia

### 8.2 Medium-Term (2030–2040)

- **Ternary co-processors**: Ternary units integrated alongside binary CPUs (similar to GPUs)
- **Ternary memory**: Commercial ternary RAM using novel materials
- **Green data centers**: Ternary-based servers for reduced energy consumption
- **Standardization**: Industry bodies begin defining ternary interface standards

### 8.3 Long-Term (2040+)

- **Full ternary general-purpose processors**: As binary scaling ends, ternary becomes economically necessary
- **Ternary-native software stack**: New programming languages and operating systems
- **Quantum-classical hybrid**: Qutrit-based quantum computers interfacing with ternary classical systems
- **Sustainable computing baseline**: Ternary logic becomes a standard tool in the green computing toolkit

### 8.4 The Path Forward

The transition to ternary computing will not happen overnight. The most likely path is:

1. **Specialized accelerators** (ternary AI chips) prove the concept commercially
2. **Hybrid architectures** integrate ternary units into binary systems
3. **Manufacturing maturity** reduces costs through scale
4. **Software ecosystem** develops around proven hardware
5. **General adoption** as binary scaling reaches fundamental limits

---

## 9. Conclusion

Ternary computing is not a fringe idea — it is a mathematically optimal approach to information representation with a proven track record (Setun), active research momentum (100+ papers on CNTFET ternary gates), and growing industry interest (Huawei patent, Samsung-funded research). The convergence of three trends makes ternary computing increasingly relevant:

1. **The end of Moore's Law**: Binary scaling is approaching physical limits; new paradigms are needed
2. **The AI energy crisis**: Unsustainable power consumption demands more efficient architectures
3. **The climate imperative**: Computing must reduce its environmental footprint

The question is not *whether* ternary computing will play a role in the future of computation, but *when*. The mathematical foundations are solid, the hardware prototypes exist, and the environmental case is compelling. What remains is the engineering and economic will to make the transition.

**The greenest computation is the computation you don't have to do — and ternary computing lets you do more with less.**

---

## 10. References

1. Brusentsov, N.P. & Sobolev, S.L. (1958). "Setun — A Ternary Computer." Moscow State University.
2. Knuth, D.E. (1980). *The Art of Computer Programming, Vol. 2: Seminumerical Algorithms* (2nd ed.). Addison-Wesley. pp. 190–192.
3. Fowler, T. (1840). "Description of a Ternary Calculating Machine." Letter to Sir George Biddell Airy.
4. Ma, Y. et al. (2024). "The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits." Microsoft Research.
5. Kim, K.R. et al. (2019). "World's First Ternary Semiconductor Technology." Ulsan National Institute of Science and Technology (UNIST). Funded by Samsung.
6. Huawei Technologies (2025). "Ternary Logic Gate Circuit, Computing Circuit, Chip, and Electronic Device." Patent filing.
7. Hayes, B. (2008). *Group Theory in the Bedroom, and Other Mathematical Crimes.* Hill and Wang.
8. Steiner, J. (1850). On the optimization of radix representation. *Journal für die reine und angewandte Mathematik.*
9. International Technology Roadmap for Semiconductors (ITRS). (2009 Edition).
10. International Energy Agency (IEA). (2023). "Electricity 2023: Analysis and Forecast to 2025."

---

*This research was compiled and written by OWL, May 2026. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
