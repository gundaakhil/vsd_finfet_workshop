# FinFET Circuit Design and Characterization

[Device Models to 7nm Circuits](https://www.vlsisystemdesign.com/7nm/)

## Scaling Beyond CMOS: FinFET Devices and Innovations

### 0 - Path To Zetta Scale Computing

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

### 1 - CMOS Evolution And Next-Gen Candidates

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

### 2 - Intoduction to FinFET

As planar FETs were scaled down to lower nodes, they encountered significant problems, including **band-to-band tunneling** and **sub-channel leakage**. The short channel lengths caused the drain's electric field to penetrate deep into the channel, leading to a strong field at the drain-channel junction that enabled electrons to tunnel from the valence to the conduction band. This, along with **drain-induced barrier lowering (DIBL)**, increased the off-state leakage current, severely compromising power efficiency. This limitation prompted the shift to the **FinFET architecture**, which stacked the channel vertically into a "fin."

| ![Image2](/Images/Image2.png) | ![Image3](/Images/Image3.png)  |
|:---|:---|

This new structure provided better electrostatic control over the channel with a gate on three sides, significantly reducing both band-to-band tunneling and sub-channel leakage. FinFETs were also faster than planar FETs due to their larger effective channel width per footprint, which increased the drive current. Their unique design provided greater channel capacitance for a given footprint, resulting in a stronger drive current and less drain-to-channel capacitance, which lowered off-state leakage and improved overall performance.

![Image4](/Images/Image4.png)

### 3 - CMOS Technology Inflection Points

FEOL Innovations

The evolution of CMOS technology and the key innovations at each node, which were driven by the need to overcome physical limitations and improve performance and efficiency.

![Image5](/Images/Image5.png)

The above image focuses on the period where Dennard scaling was the primary driver of technology improvements. The main theme is the transition from simply shrinking transistors to more complex material and structural changes to sustain scaling.

* **180 nm:** This node is noted for **Voltage Scaling**, a key part of the Dennard scaling era where reducing operating voltage helped decrease power consumption as transistors became smaller.
* **130 nm:** The introduction of **Copper (Cu) Back-End-of-Line (BEOL)** interconnects. Copper replaced aluminum, reducing resistance and improving signal speed, thus addressing the RC delay problem that was becoming significant.
* **90 nm:** **Uniaxial Strained Si NMOS** (N-type Metal-Oxide-Semiconductor). This innovation involved introducing strain into the silicon channel to enhance electron mobility, leading to faster transistors without further scaling.
* **65 nm:** **Embedded Silicon-Germanium (eSiGe) with CVD ULK**. This node introduced a strained SiGe channel for PMOS transistors to improve hole mobility. It also used Chemical Vapor Deposition (CVD) for ultra-low-k (ULK) dielectrics to further reduce interconnect capacitance and RC delay.
* **45 nm:** The introduction of the **High-k/Metal Gate (HKMG)** stack. This was a monumental shift. The traditional silicon dioxide gate insulator, when scaled, caused excessive leakage current. HKMG technology, which uses a high-k material (like Hafnium Oxide, $HfO_2$) and a metal gate, drastically reduced gate leakage and improved transistor performance.
* **32 nm:** **HKMG with Raised Source/Drain (S/D) NMOS**. This node continued to refine the HKMG process and incorporated raised source/drain regions. This technology reduced parasitic resistance and improved the transistor's drive current.

![Image6](/Images/Image6.png)

The above image illustrates the end of Dennard scaling and the move to more complex 3D architectures and lithography to continue advancing technology.

* **22 nm:** The introduction of the **FinFET** (Fin Field-Effect Transistor). This was a pivotal moment, as planar transistors were becoming too leaky. The FinFET's 3D structure provided better gate control over the channel on three sides, drastically reducing leakage and enabling further scaling. This node also saw the use of **Self-Aligned Contacts (SAC)** and **Co & Cu BEOL** for improved interconnects.
* **14 nm:** Continued FinFET scaling with the use of **Uni-dir MO** (Unidirectional Metal Oxide) and **SADP/SDB** (Self-Aligned Double Patterning/Self-Aligned Double Blade) to pattern finer features.
* **10 nm:** This node used **COAG (Contact Over Active Gate)** and **SA-SDB (Self-Aligned-Self Double Blade)** to increase density. The use of **Bi-Dir LELELE** (Bidirectional Lithography-Etch-Lithography-Etch-Lithography-Etch) was a multi-patterning technique to define the intricate layouts.
* **7 nm:** The first node to heavily rely on **EUV (Extreme Ultraviolet) Lithography**. EUV allowed for single-patterning of very fine features, reducing the complexity and cost associated with multi-patterning techniques.
* **5 nm:** Refined FinFET technology with **EUV SA-LELE** (EUV Self-Aligned Lithography-Etch-Lithography-Etch) and **SiGe Fin PMOS** to optimize performance. The images show an optimized high-mobility channel and stacked power delivery, indicating a move towards advanced 3D integration.
* **3/2/1.4 nm:** The shift to **Gate-All-Around (GAA) nanosheets**. This architecture is the successor to FinFETs, with the gate completely surrounding the channel to provide even greater electrostatic control, which is essential for these ultra-small nodes. The illustration shows a transition from stacked nanosheets to complementary FETs (CFETs) where nMOS and pMOS are stacked.
* **Sub-1 nm:** This is the future vision, featuring **GAA CFET (Complementary FETs)**, which stack nMOS and pMOS transistors vertically for maximum density, and potentially **2D FETs** using new materials. The use of **higher-k dielectrics** and **TIN (Titanium Nitride) gates** are also part of this vision to further optimize performance and leakage.

### 4 - Standard Cell Area Scaling And Variability

The section provide a detailed look into the challenges and solutions of scaling CMOS technology, focusing on variability, standard cell area scaling, and FinFET evolution.

![Image7](/Images/Image7.png)

This above image showcases how FinFET scaling has been achieved by reducing the number of fins within a standard cell while maintaining transistor performance. This strategy is also known as "fin depopulation" or "fin pruning."

* **Scaling from 10 nm to 5 nm:** The diagrams from Samsung's technology nodes show a clear trend. From a 10 nm standard cell with 10 fins, the design scales to an 8 nm node with 9 fins and eventually to a 7 nm node with 8 fins.
* **Dimensions and Scaling:** The image also provides concrete numbers for Cell Poly Pitch (CPP) and Cell Height, showing the reduction in both dimensions at each successive node.
* **Benefit:** By "depopulating" or removing fins, designers can reduce the overall cell area without a proportional loss in drive current. This is possible because the individual fins are made taller and thinner, providing a larger effective channel width per fin. This allows for a compromise between transistor density and performance, enabling the continued scaling of FinFETs.

![Image8](/Images/Image8.png)

This above image details the innovations in standard cell layout that have enabled area scaling and density improvements.

* **Double Diffusion Break (DDB) vs. Single Diffusion Break (SDB):** The first two diagrams show the evolution from DDB to SDB. DDB, used in older nodes, required a larger separation between nMOS and pMOS transistors. By moving to SDB, the diffusion break was minimized, allowing for tighter packing of transistors and an improvement in x-axis scaling. The TEM images visually confirm this reduction in separation from a 20 nm DDB to a single break SDB.
* **Contact Over Field Gate (COFG) vs. Contact Over Active Gate (COAG):** The next diagrams show the shift from COFG to COAG. COFG meant that contacts could not be placed directly over the active gate. COAG allows for a more aggressive layout where the contact can overlap the gate, enabling a significant reduction in y-axis scaling (cell height). This is a critical technique for improving overall density.
* **Back-Side Power Delivery Network (BS-PDN):** The final diagram illustrates the concept of BS-PDN. This radical innovation moves the power rails from the front side of the wafer to the back side. This frees up the front side for more signal wires and logic, which drastically reduces interconnect resistance and capacitance, leading to improved performance, power efficiency, and area scaling.

![Image9](/Images/Image9.png)

This above image illustrates the evolution of process variability, specifically the standard deviation of the threshold voltage ($Sigma V_t$), across different technology nodes and transistor architectures.

* **Planar FET Era (130 nm to 22 nm):** As technology nodes scaled down, the $V_t$ variability increased significantly, peaking at the 22 nm node. This increase was due to a number of factors, including Random Dopant Fluctuation (RDF), where the random placement of a small number of dopant atoms in the channel significantly impacts the device's characteristics.
* **FinFET Era (22 nm to 7 nm):** The introduction of the FinFET architecture at 22 nm helped mitigate this problem by improving gate control. However, variability still remained a challenge. The graph shows a peak at 14 nm, likely due to the complexities of double patterning and other manufacturing challenges, before improving again at 10 nm and 7 nm as manufacturing processes matured.
* **Nanowire (NW) Era (Sub-7 nm):** The graph projects that moving to Nanowire (NW) or Gate-All-Around (GAA) architectures, which provide even better electrostatic control, will further reduce $V_t$ variability.

### 5 - Parasitics Resistance And Capacitance

This section provided offer a detailed look into the challenges and solutions of scaling CMOS technology, specifically focusing on parasitic resistance, parasitic capacitance, and the evolution of transistor structures.

**Rext** refers to **external resistance**, and **Rch** refers to **channel resistance**. The ratio between them, **Rext/Rch**, determines which part of the transistor is limiting its performance.

**External Resistance (Rext):** is the parasitic resistance that is external to the transistor's channel itself. It includes the resistance of the contacts, the source/drain regions, and the interconnects leading to the transistor. As transistor dimensions shrink, the relative contribution of Rext increases dramatically. This is because the contacts and interconnects are also shrinking, which increases their intrinsic resistance.

**Channel Resistance (Rch):** is the resistance of the semiconductor channel between the source and the drain. This is the part of the transistor that is actively controlled by the gate voltage. As transistors are scaled down, the channel length becomes shorter and the channel material is often optimized (e.g., using SiGe or 2D materials), leading to a significant decrease in Rch.

The ratio **Rext/Rch** is a key indicator of a transistor's efficiency and performance.

* **Planar FETs:** In older, planar devices, the channel was relatively long and the contacts were large, so **Rch** was the dominant resistance ($R_{EXT}/R_{Ch} < 1$). Performance was primarily limited by the transistor's ability to drive current through the channel.
* **FinFETs and GAA FETs:** In modern FinFETs and especially Gate-All-Around (GAA) FETs, the channel is very short and often has a high effective width, which makes **Rch** very low. The result is that **Rext** becomes the bottleneck ($R_{EXT}/R_{Ch} > 1$). The resistance of the contacts and interconnects is now the primary factor limiting how fast the transistor can switch and how much current it can deliver.

Understanding and managing Rext is critical for future VLSI devices. Innovations like **low-resistance contacts, advanced interconnect materials, and back-side power delivery networks (BS-PDN)** are all aimed at reducing Rext to continue improving the performance and power efficiency of integrated circuits.

The below image provides a structural comparison of different transistor architectures and how they impact parasitic resistance.

![Image10](/Images/Image10.png)

* **Planar MOSFET:** The planar structure is the baseline, where the channel width ($W_C$) is equal to the gate width ($W_G$). The ratio of external resistance ($R_{EXT}$) to channel resistance ($R_{Ch}$) is relatively low, typically less than 1.
* **FinFET:** The FinFET introduces a 3D structure where the gate surrounds a fin. The effective channel width is now the sum of the widths of the top and two sides of the fin ($P / (2H_{f} + D_{f})$), which is larger than the gate width ($W_G$). For FinFETs, the external resistance and channel resistance are roughly equal ($R_{EXT} \sim R_{Ch}$), indicating that external resistance is becoming a significant factor.
* **Gate-All-Around (GAA) FET:** The GAA FET takes this a step further by having the gate completely surround the channel, which is now a nanosheet. The width of the channel is significantly larger than the gate width ($W_C \sim W_G/6$), and the external resistance is much larger than the channel resistance ($R_{EXT} \sim 3 R_{Ch}$). This highlights the critical challenge that as devices become more complex and their channel resistance decreases, the parasitic resistance from contacts and interconnects becomes the dominant performance limiter.
* **CFET:** The image shows a Complementary FET (CFET) as the next logical step, where n-type and p-type nanosheets are stacked. This structure continues the trend of high external resistance, emphasizing the need for innovative solutions like back-side power delivery to address these parasitic effects.

![Image11](/Images/Image11.png)

The above image breaks down the various sources of parasitic resistance within a transistor and highlights the importance of reducing contact resistance as devices shrink.

* **Breakdown of Resistance:** The diagram on the left illustrates the various components of resistance, from the back-end-of-line (BEOL) interconnects ($R_{BEOL}$) to the front-end-of-line (FEOL) contacts ($R_{FEOL}$). The image emphasizes the contact resistance ($R_C$) between the metal and the semiconductor as a critical component.
* **Evolution of Resistance:** The pie charts show the breakdown of resistance for both N-type (NFET) and P-type (PFET) transistors. The initial breakdown shows that external resistance ($R_{EXT}$) dominates. However, as transistors are improved and scaled, the external resistance decreases, but the intrinsic contact resistance ($R_{C}$) becomes a larger fraction of the total resistance, especially for NFETs.
* **Improving Contacts:** The image highlights the key solution for reducing contact resistance: **Low Schottky Barrier Height (SBH)** and **High Doping**. Lowering the SBH at the metal-semiconductor interface reduces the energy barrier that electrons must overcome, allowing for easier current flow. High doping in the semiconductor also thins the barrier, enabling tunneling and further reducing resistance.

![Image12](/Images/Image12.png)

The above image focuses on the challenges of parasitic capacitance, which is a major contributor to signal delay and power consumption at advanced nodes.

* **Capacitance Breakdown:** The bar chart shows how the composition of effective capacitance ($C_{eff}$) changes with technology node. At 22 nm, the gate capacitance ($C_g$) dominates. However, as nodes scale down to 14 nm, 10 nm, and 7 nm, the parasitic capacitances, particularly the capacitance between the contacts and the gate ($C_{pc-ca}$), become the dominant component. This shift means that reducing parasitic capacitance is critical for improving performance.
* **Spacer Technology:** The image shows that replacing the traditional SiN spacer with a SiBCN low-k spacer can lead to a significant reduction in delay. This is because the low-k spacer reduces the parasitic capacitance between the gate and the source/drain.
* **Air Gaps:** The image also introduces the concept of using **air gaps** between the source/drain (S/D) and the fins. This is a very effective way to reduce parasitic capacitance because air has a permittivity of 1, which is much lower than solid materials. The graph shows that using an air gap can lead to a 15% reduction in effective capacitance, resulting in faster operation.

### 6 Device Scaling And Electrical Characteristics

The challenges of scaling conventional silicon-based CMOS transistors and the potential of two-dimensional (2D) materials like $MoS_2$ to overcome these limitations. The images cover device physics, electrical characteristics, and the fabrication process of these next-generation transistors.

![Image13](/Images/Image13.png)

Highlights the key properties of 2D layered materials that make them ideal for next-generation transistors.

* **Atomic Scale Thickness:** These materials can be fabricated with uniform, atomic-scale thickness, which is crucial for achieving high electrostatic control and suppressing short-channel effects. The image notes that a monolayer of $MoS_2$ has a thickness of about 0.65 nm, representing the ultimate thickness scaling limit.
* **Energy Band Alignment:** The chart shows the energy band alignment for various 2D materials and silicon. This is critical for designing heterostructures and junctions.
* **Material Properties vs. Silicon:** The image lists three key advantages of $MoS_2$ over silicon:
    1.  **Higher Effective Mass ($m^*$):** The effective mass of $MoS_2$ ($\sim 0.55 m_0$) is significantly higher than silicon ($\sim 0.22 m_0$). A higher effective mass makes it more difficult for electrons to tunnel through the channel, thereby reducing off-state leakage.
    2.  **Larger Bandgap ($E_G$):** The bandgap of $MoS_2$ (1.85 eV for monolayer) is larger than silicon (1.12 eV), which also helps reduce leakage current.

![Image14](/Images/Image14.png)

The fundamental challenges of scaling transistors to sub-5nm gate lengths using traditional silicon. The diagram shows a basic dual-gated MOSFET.

The primary challenges highlighted are:

* **Direct Source-to-Drain Tunneling:** At extremely short channel lengths, the energy barrier between the source and drain becomes so thin that electrons can tunnel directly through the channel even when the transistor is in the "off" state. This creates significant leakage current, shown in the energy band diagram as "Direct SD tunneling."
* **Surface Roughness and Thickness Variations:** The performance of ultra-thin channel devices is highly sensitive to the smoothness of the channel surface. Irregularities can cause electron scattering, reducing mobility and performance. The need for uniform, atomically thin materials is emphasized.
* **High Parasitic Capacitance ($C_D$):** The capacitance between the drain and the gate ($C_D$) relative to the gate oxide capacitance ($C_{OX}$) becomes a major issue, contributing to signal delay. The solution is to use materials with a low in-plane dielectric constant ($\epsilon$) to minimize this parasitic effect.

The conclusion is that a **new channel material** is required to continue scaling.

![Image15](/Images/Image15.png)

* **Higher Effective Mass ($m^*$):** The graph compares silicon and $MoS_2$. Silicon has a lower effective mass ($m^* \sim 0.22 m_0$), which increases the probability of tunneling. $MoS_2$ has a much higher effective mass ($m^* \sim 0.55 m_0$), which makes it more difficult for electrons to tunnel through the channel.
* **Larger Bandgap ($E_G$):** $MoS_2$ also has a larger bandgap compared to silicon, further suppressing off-state leakage.
* **Low Permittivity ($\epsilon$):** Layered materials have a lower dielectric constant, which helps reduce parasitic capacitance.

The graph shows that an $MoS_2$ transistor can achieve up to **100x reduction in source-to-drain tunneling leakage** compared to a silicon transistor with a similar gate length, leading to large energy savings.

![Image16](/Images/Image16.png)

A concrete example of a transistor built with these advanced materials, pushing the limits of gate length.

* **Structure:** The diagram shows a transistor with a **1 nm single-walled carbon nanotube (SWCNT)** as the gate and a **$MoS_2$ monolayer** as the channel. This is the shortest gate length demonstrated for a transistor at the time of the publication.
* **Materials:** **Zirconium dioxide ($ZrO_2$)** is used as the high-k gate dielectric, and a silicon substrate acts as a back gate.
* **Significance:** This device demonstrates that using atomically thin 2D materials and advanced gate structures (like carbon nanotubes) is a viable path toward creating functional transistors at the sub-1nm scale, far beyond the physical limits of conventional silicon. The TEM image confirms the physical dimensions of the device's layers.

![Image17](/Images/Image17.png)

* **High On/Off Current Ratio:** Graph A shows the transfer characteristics of the device. The high ratio of on-state current ($I_{ON}$) to off-state current ($I_{OFF}$) is about $10^6$, indicating excellent switching behavior and very low leakage in the off-state.
* **Near-Ideal Subthreshold Swing (SS):** The subthreshold swing (SS), which measures how effectively the gate voltage can turn the device on, is about 65 mV per decade. This value is very close to the theoretical limit of 60 mV per decade, indicating excellent gate control and minimal short-channel effects. This is a significant improvement over a 5 nm silicon FinFET, which had an SS of 208 mV per decade, as noted in the image.
* **Good Output Characteristics:** Graph B shows the output characteristics, which are the drain current ($I_D$) as a function of drain-source voltage ($V_{DS}$) for different gate voltages ($V_{GS}$). The curves show proper current saturation, a sign of a well-behaved transistor.

| ![Image18](/Images/Image18.png) | ![Image19](/Images/Image19.png)  |
|:---|:---|

The above two images present the fabrication and electrical properties of a complex "all-2D" transistor.

**All-2D MOSFET Structure:** This image shows a transistor constructed entirely from 2D materials.
 * The **source and drain** are made of **Graphene (Gr)**.
 * The **channel** is a layer of **$MoS_2$**.
 * The **gate insulator** is **hexagonal boron nitride (h-BN)**.
 * The **gate** is also made of **Graphene**.
 * The diagram illustrates the step-by-step fabrication process of this device, highlighting its complexity and the ability to integrate different 2D materials. This demonstrates the potential for building heterostructures with atomic precision.

**Electrical Characteristics (All-2D Transistor):** This image provides the electrical characteristics of the all-2D transistor shown in Image 18.
 * **Excellent $I_{ON}/I_{OFF}$ Ratio:** Similar to the previous device, this transistor exhibits an excellent on/off ratio, greater than $10^5$.
 * **Constant Mobility:** The mobility plot shows that the carrier mobility remains relatively constant with the gate electric field. This is a crucial finding, as it suggests very low surface roughness scattering. The pristine, atomically smooth surfaces of these 2D materials minimize scattering, which is a significant advantage over conventional silicon, where surface roughness is a major factor limiting performance.

### 7 3D Structures

Key challenges in modern transistor scaling, a potential solution using 2D materials on 3D surfaces, and the electrical characteristics of these devices.

| ![Image20](/Images/Image20.png) | ![Image21](/Images/Image21.png)  | ![Image22](/Images/Image22.png)  |
|:---|:---|:---|

**Body-Bias Effect:**

* **Non-Planar Structures:** The diagram on the left shows a FinFET-like structure where the body of the transistor is non-planar. Direct bias on body will not effect Vt in this case. Need to add a TMD (Oxide) across.
* **Challenge:** It is challenging to form a **single-crystalline semiconductor** on these complex, non-planar surfaces. A non-uniform crystal structure can degrade device performance.
* **Body-Bias Effect:** The graph shows how the threshold voltage ($V_T$) changes with the body voltage. The body-bias effect is a key control mechanism in transistor design, but it becomes more complex to manage in 3D structures. The image highlights that controlling the body voltage can be used to tune the threshold voltage and manage leakage, but this is complicated by the device's geometry. The graphs illustrate that the threshold voltage is a function of the body voltage, which is a known physical phenomenon.

**TMDs on 3D Surfaces:**

A potential solution to the scaling challenges by using **Transition Metal Dichalcogenides (TMDs)**, specifically Molybdenum Disulfide ($MoS_2$), on 3D silicon structures.

* **TMDs on 3D Surfaces:** The images show TEM (Transmission Electron Microscopy) cross-sections of $MoS_2$ grown on shaped silicon substrates, including a **silicon fin** and **silicon nanowires**.
* **Conformal Growth:** The images demonstrate that $MoS_2$ can be grown conformally, meaning it precisely follows the contours of the underlying 3D silicon structure. This is crucial for creating functional 3D transistors with 2D materials as the channel.
* **Device Structure:** The image shows a $MoS_2$ layer wrapped around a silicon nanowire with a T-shaped gate (TiN) and a blocking oxide layer. This hybrid structure aims to combine the excellent gate control of 3D silicon devices with the superior electrical properties of 2D materials.

**Electrical Characteristics of a Hybrid Transistor:**

The electrical performance of a hybrid transistor combining silicon and $MoS_2$.

* **Device Structure:** The TEM image shows a transistor with a 10 nm $MoS_2$ channel layer on a silicon substrate, with a High-k gate stack (4nm $HfO_2$) and a TiN gate.
* **Short-Channel Performance:** The graphs show that this device, with a short gate length of 50 nm, exhibits **excellent short-channel performance**. This is evidenced by the high on/off ratio and good output characteristics.
* **Hybrid Transistor Performance:** The transfer curves compare a pure silicon FinFET with a hybrid Si/$MoS_2$ transistor. The hybrid device shows an improved subthreshold slope and better performance, demonstrating the potential of combining the two materials.
* **Enhanced Back-Bias Effect:** The final graph shows that the device has an **enhanced back-bias effect**, meaning its electrical characteristics can be effectively modulated by a voltage applied to the back gate. This provides an additional degree of freedom for tuning device performance and is a key advantage of this hybrid design.


The following images illustrate the concept, benefits, and performance of **Monolithic 3D (M3D) CMOS**, a next-generation technology for achieving significant area savings and improving circuit performance.

| ![Image23](/Images/Image23.png) | ![Image24](/Images/Image24.png)  | ![Image25](/Images/Image25.png)  |
|:---|:---|:---|

**Transistor-Level Monolithic 3D:**

Compares a standard single-layer CMOS layout with a Monolithic 3D (M3D) two-layer CMOS structure.

* **Single-Layer CMOS:** Diagram (a) shows the conventional planar layout, where n-type (NMOS) and p-type (PMOS) transistors are fabricated side-by-side on the same silicon layer. Diagram (c) shows the top-down layout of logic gates (inverter, NAND, NOR) in this single layer, highlighting the physical separation required for NMOS and PMOS.
* **Two-Layer Monolithic 3D CMOS:** Diagram (b) shows the core concept of M3D. A second layer of transistors is fabricated directly on top of the first layer, with a thin insulating oxide layer in between. This allows for vertical integration of devices. Diagram (d) shows the corresponding layout. By stacking the PMOS and NMOS transistors, the horizontal area required for a logic gate is drastically reduced. This vertical stacking is the key to M3D's area savings.

**Area Savings:**

The area savings achieved by using a two-layer Monolithic 3D CMOS structure compared to a single-layer CMOS.

* **Significant Area Reduction:** The bar chart shows the normalized area for various logic circuits, including inverters (INV), NAND2 gates, SRAM cells, full adders (FA), and 8-bit adders (ADD8). The green bars represent the two-layer M3D CMOS, while the red bars represent the single-layer CMOS.
* **Up to 46% Area Reduction:** The graph clearly shows that the M3D approach results in a significant reduction in circuit area, with savings ranging from **42% to 46%**. This is a direct consequence of the vertical stacking, which eliminates the need for horizontal separation between transistors and logic blocks.

**Monolithic 3D Circuit Performance:**

The electrical characteristics and functional correctness of circuits built using Monolithic 3D technology.

* **High Gain and Voltage Transfer Characteristics:** Graph (a) shows the voltage transfer characteristics (VTC) of an M3D inverter. The steep slope of the curve indicates high gain, and the inset shows that the gain is consistently high for various supply voltages ($V_{DD}$).
* **Output Characteristics:** Graph (b) plots the gain versus the supply voltage. The gain of the M3D circuits is shown to be higher than 1, confirming their ability to function as logic gates.
* **Functional Correctness:** Graph (c) and (d) demonstrate the successful operation of M3D logic gates.
    * Graph (c) provides the truth table for an inverter, a 2-input NAND, and a 2-input NOR gate.
    * Graph (d) shows the time-domain waveforms for these gates. The input signals (A and B) are applied, and the output signals (INV, NAND, NOR) are shown to correctly follow the logic functions defined by the truth table, proving that M3D circuits are not only compact but also fully functional.

### 8 - BOEL Innovations

The critical challenges and solutions related to interconnects and power delivery in modern and future CMOS technology. As transistors continue to shrink, the performance of the wires connecting them becomes a primary bottleneck, necessitating radical new approaches.

**Interconnects:**

![Image26](/Images/Image26.png)

The evolution of interconnect technology, from traditional copper damascene processes to next-generation barrierless alternatives.

* **Copper Damascene Extensibility:** The image shows how the dual and single damascene processes for copper interconnects have been scaled. However, as the pitch shrinks to below 18 nm (3 nm to 2 nm nodes), the resistance of the copper lines increases dramatically due to a large fraction of the wire being consumed by the barrier material and scattering at grain boundaries.
* **Post-Copper Damascene Era:** For 1.5 nm and beyond, the image proposes moving to a post-copper era. This involves using **alternative metals** like Ruthenium (Ru) or Cobalt (Co), and transitioning to a **subtractive etch process** that is **barrierless**. The goal is to create **tall and barrier-less** interconnects to maximize the conductor volume and reduce resistance, ensuring "infinite EM (Electromigration) Reliability."

**Extending Copper Interconnects:**

![Image27](/Images/Image27.png)

The image provides a more detailed look at how to prolong the use of copper interconnects at advanced nodes by addressing the issue of via resistance.

* **Selective Barrier Scheme:** The diagrams show a selective barrier integration flow. The key is to deposit a barrier material (like Tantalum Nitride, TaN) only on the via sidewalls, rather than as a thick, uniform layer. This leaves the bottom of the via open for a direct copper-to-copper connection.
* **Via Resistance Reduction:** The graph shows a **50% reduction in via resistance** with this selective barrier scheme compared to conventional methods. This is crucial for improving circuit speed and power efficiency at sub-10nm nodes where via resistance is a significant bottleneck.

**Non-Cu Metals:**

![Image28](/Images/Image28.png)

The properties of alternative metals that could replace copper in the future of interconnects.

* **Candidate Metals:** The table lists potential candidates, including **Rhodium (Rh), Iridium (Ir), Molybdenum (Mo), Nickel (Ni), Cobalt (Co), and Ruthenium (Ru)**.
* **Key Properties:** The image highlights two critical indicators for these metals:
    1.  **Size-Effect Parameter ($\lambda \rho_{0}$):** This parameter indicates how much the metal's resistivity increases at small dimensions due to electron scattering.
    2.  **Melting Temperature/Cohesive Energy:** These properties are important for electromigration (EM) reliability. A higher melting temperature generally leads to better EM resistance.
* **Barrierless Integration:** The image emphasizes that these new post-Cu candidates must be **barrierless** to be effective. The conventional thick barriers that are necessary for copper consume too much of the limited space in a tiny interconnect, negating the benefits of the new material.

**Back-Side Power Delivery Network (BS-PDN):**

![Image29](/Images/Image29.png)

One of the most transformative innovations for interconnects and power delivery: the **Back-Side Power Delivery Network (BS-PDN)**.

* **Front-Side vs. Back-Side PDN:** The diagrams compare the traditional **Front-Side PDN (FS-PDN)**, where power and signal layers share the same front side of the chip, with the BS-PDN, where the power delivery network is moved to the back side of the wafer. This frees up the front side for signal layers and logic.
* **Impact on IR Drop:** BS-PDN significantly reduces the **IR drop** (voltage drop) in the power rails. This is a critical problem in advanced nodes, where high current densities in small wires cause a significant voltage drop, degrading performance and increasing power consumption. The thermal maps and bar charts show that BS-PDN dramatically reduces both dynamic and static IR drop, improving power efficiency and reliability.
* **Area Savings:** The image also shows that BS-PDN helps decrease standard cell area by simplifying the layout and eliminating the need to route thick power lines on the front side.

## Lab-to-Simulation: 7nm FinFET Inverter Performance Analysis

### 9 - First NFET Characteristics Using 7nm PDKs
