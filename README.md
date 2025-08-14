# FinFET Circuit Design and Characterization

## [Device Models to 7nm Circuits](https://www.vlsisystemdesign.com/7nm/)

### Scaling Beyond CMOS: FinFET Devices and Innovations

#### 0 - Path To Zetta Scale Computing

<b>History:</b>

 - Bombe: An electromechanical device developed by Alan Turing and others during WWII to decipher messages encrypted by the German Enigma machine. [wikipedia](https://en.wikipedia.org/wiki/Bombe)

 - ENIAC: The Electronic Numerical Integrator and Computer, a massive, vacuum-tube-based machine from 1945 that was the first programmable, electronic, general-purpose digital computer. [wikipedia](https://en.wikipedia.org/wiki/ENIAC)

 - EDVAC: The Electronic Discrete Variable Automatic Computer, a successor to the ENIAC that introduced the crucial concept of a stored-program architecture, where both instructions and data are stored in memory. [wikipedia](https://en.wikipedia.org/wiki/EDVAC)

 - CMOS Implementation of ENIAC: A modern project that recreated the ENIAC's functionality on a single microchip using Complementary Metal–Oxide–Semiconductor (CMOS) technology to demonstrate the vast improvements in computing technology over the past several decades. [Project Website](https://www.seas.upenn.edu/~jan/eniacproj.html)

<b>Need of Lower node and high scale computing technologies:</b>

 - To solve next gen problems like weather modeling and forecasting, health and precision, virtual particle accelerators, earthquake modeling, earth water cycle, next gen semiconductors and much more, we need to build lower node and high scale computing products.

 - In the context of computing performance, a FLOP refers to a Floating-point OPeration. It signifies a single arithmetic calculation performed on numbers with a decimal point (floating-point numbers), such as addition, subtraction, multiplication, or division.

 - ZettaFLOPS, which stands for Zetta Floating-point Operations Per Second. This represents an enormous number of floating-point operations – one sextillion (1021) – that a computer system can perform in a single second. ZettaFLOPS require 50-100MW power.
 
 - Therefore, in "zettaflops", the "flop" part is an abbreviation for "floating-point operation", and the "s" at the end of "FLOPS" represents "per second". It's crucial to distinguish between FLOP (the operation itself) and FLOPS (operations per second) when discussing computing performance.

#### 1 - CMOS Evolution And Next-Gen Candidates

The short course "Energy Efficient CMOS Scaling 1 nm and Beyond" from Daewon Ha at IEDM 2022 would have outlined the path from today's Planner/FinFETs to next-generation technologies. The focus is on overcoming the physical and electrical limits of silicon by innovating in every aspect of the transistor, from materials to architecture.

**Patterning**
As device features shrink, the limits of conventional photolithography are a major bottleneck. There was need to shift to **Extreme Ultraviolet (EUV) lithography** for single-patterning fine features and in future even to High NA EUV. Beyond this, techniques like **self-aligned double and quadruple patterning** are essential for creating the extremely precise and dense patterns required for sub-2 nm nodes.

**Channel Material**
The heart of the transistor is its channel, and silicon's performance is reaching its limit. New materials are needed to improve carrier mobility and reduce power consumption. **Silicon-Germanium (SiGe):** Used in FinFETs and nanosheets to enhance hole mobility for p-type transistors. **2D Materials:** Materials like molybdenum disulfide ($MoS_2$) and tungsten disulfide ($WS_2$) are being explored for their excellent electrostatic control and potential for ultra-thin body devices.

**Interconnection Material**
As transistors shrink, the wires connecting them become thinner, increasing their resistance and the time it takes for signals to travel. This is known as the "RC delay" problem. **Copper (Cu):** The current standard, but its resistance increases significantly at small scales. **Alternative Metals:** use of new metals and alloys (Ru), as well as the use of **air gaps** or advanced dielectrics with lower permittivity (low-k materials) to reduce capacitance and speed up signals.

**Gate Stack Material**
The gate stack, which controls the channel, needs to prevent leakage while maintaining strong electrostatic control. **High-k/Metal Gate (HKMG):** The current industry standard uses a high-permittivity (high-k) dielectric like hafnium oxide ($HfO_2$) with a metal gate to reduce gate leakage current, a technology that will continue to be refined. **Ferroelectric Materials:** A potential future gate stack material for devices with a "steep subthreshold slope" which allows the transistor to switch on and off much more efficiently, reducing power consumption.

**Device Structure**
The physical structure of the transistor itself is undergoing a radical evolution. **FinFET:** The dominant architecture at 10-5 nm nodes, offering improved gate control over the channel.**Gate-All-Around (GAA) Nanosheet FETs:** The successor to FinFETs, where the gate completely surrounds the channel, providing even better electrostatic control and reducing short-channel effects.**Complementary FETs (CFETs):** A next-gen structure where n-type and p-type transistors are stacked vertically, doubling the density and paving the way for further scaling.

**Co-Optimization**.
**Design-Technology Co-Optimization (DTCO):** This is the synergy between the design of the circuit and the underlying manufacturing technology. DTCO uses advanced modeling and simulation to optimize a circuit's layout to fit within the physical constraints of the manufacturing process, improving performance, power, and area (PPA). For example, DTCO is critical for designing the complex patterns required for EUV lithography. **System-Technology Co-Optimization (STCO):** This takes co-optimization a step further, considering the entire system, including chiplets, packaging, and the power delivery network. STCO is essential for technologies like **backside power delivery networks (BSPDN)**, which move power lines to the back of the wafer to free up space on the front for more signal wires and logic, dramatically improving both performance and power efficiency.

![Image](/Images/Image1.png)

#### 2 - Intoduction to FinFET

As planar FETs were scaled down to lower nodes, they encountered significant problems, including **band-to-band tunneling** and **sub-channel leakage**. The short channel lengths caused the drain's electric field to penetrate deep into the channel, leading to a strong field at the drain-channel junction that enabled electrons to tunnel from the valence to the conduction band. This, along with **drain-induced barrier lowering (DIBL)**, increased the off-state leakage current, severely compromising power efficiency. This limitation prompted the shift to the **FinFET architecture**, which stacked the channel vertically into a "fin." 

![Image2](/Images/Image2.png)
![Image3](/Images/Image3.png)

This new structure provided better electrostatic control over the channel with a gate on three sides, significantly reducing both band-to-band tunneling and sub-channel leakage. FinFETs were also faster than planar FETs due to their larger effective channel width per footprint, which increased the drive current. Their unique design provided greater channel capacitance for a given footprint, resulting in a stronger drive current and less drain-to-channel capacitance, which lowered off-state leakage and improved overall performance.

![Image4](/Images/Image4.png)