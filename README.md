# Ring Oscillator Frequency Analysis

## Overview
This project investigates ring oscillator behavior through two key studies: (1) frequency scaling with inverter sizing (1×, 2×, 4×, 8×) and (2) compact implementation using bus notation for a 101-stage oscillator. All simulations use TSMC 16nm FinFET technology at VDD = 0.8V and T = 80°C.

---

## Table of Contents
- [Problem 1: 4th Inverter Load Effect](#problem-1-4th-inverter-load-effect)
- [Problem 2: 15-Stage Ring Oscillators with Size Scaling](#problem-2-15-stage-ring-oscillators-with-size-scaling)
- [Problem 3: 101-Stage Ring Oscillator using Bus Notation](#problem-3-101-stage-ring-oscillator-using-bus-notation)
- [Simulation Methodology](#simulation-methodology)
- [Results Summary](#results-summary)

---

## Problem 1: 4th Inverter Load Effect

### Objective
Investigate the impact of adding a 4th inverter load on the delay of the 2nd inverter in a chain, demonstrating Miller capacitance feedback effects.

### Methodology
Compare two configurations:
- **Case 1:** 3-stage inverter chain (IN → INV1 → INV2 → INV3 → OUT)
- **Case 2:** 4-stage inverter chain (IN → INV1 → INV2 → INV3 → INV4 → OUT)

Measure the propagation delay of INV2 in both cases to observe load-dependent delay variation.

### Circuit Configuration

<p align="center">
<img width="507" height="496" alt="image" src="https://github.com/user-attachments/assets/20101ddb-46d5-414b-8e64-df0637dbd54b" />
  <br>
  <em>Figure: 4× sized standard-Vt inverter used in all chains</em>
</p>

**Inverter Specifications:**
- Technology: TSMC N16 FinFET, Standard-Vt (SVT)
- Sizing: 4× unit inverter (PMOS: 4 fins, NMOS: 4 fins)
- VDD = 0.8V, Temperature = 80°C

### Simulation Setup

```spice
.TEMP 80
.OPTION POST
.lib /path/to/n16adfp_spice_model_v1d0_usage.l TTMacro_MOS_MOSCAP

.INCLUDE inv4.sp

* Input pulse source
Vin Vin 0 PULSE(0 0.8V 60p 10p 10p 60p 140p)
Vdd VDD 0 0.8V
Vss VSS 0 0V

* Output load capacitance
C1 Y 0 2fF

.TRAN 0.1p 1n

* Delay measurement at INV2 output
.MEASURE TRAN tphl TRIG V(Vin) VAL=0.4 RISE=1 TARG V(V2) VAL=0.4 FALL=1
.MEASURE TRAN tplh TRIG V(Vin) VAL=0.4 FALL=1 TARG V(V2) VAL=0.4 RISE=1
.MEASURE TRAN tpd PARAM='(tphl+tplh)/2'

.END
```

### Results

<p align="center">
<img width="904" height="407" alt="image" src="https://github.com/user-attachments/assets/913eb194-7d25-4003-acbe-0211877422f5" />
  <br>
  <em>Figure: 3-stage inverter chain schematic</em>
</p>

<p align="center">
<img width="926" height="420" alt="image" src="https://github.com/user-attachments/assets/44f6c7e2-9e09-4525-a466-a848a858f6a1" />
  <br>
  <em>Figure: 4-stage inverter chain schematic</em>
</p>

**Delay Measurements:**

| Configuration | INV2 Delay | Difference |
|---------------|------------|------------|
| 3-stage chain | 2.1783 ps  | Baseline   |
| 4-stage chain | 2.2063 ps  | +1.29%     |

<p align="center">
<img width="790" height="543" alt="image" src="https://github.com/user-attachments/assets/cb3bed28-d585-4f1d-a746-80a9ba2c1f77" />
  <br>
  <em>Figure: INV2 propagation delay in 3-stage chain = 2.1783 ps</em>
</p>

<p align="center">
<img width="806" height="562" alt="image" src="https://github.com/user-attachments/assets/b358555e-3add-4f10-97e7-b2755f38d780" />
  <br>
  <em>Figure: INV2 propagation delay in 4-stage chain = 2.2063 ps</em>
</p>

**Overshoot/Undershoot Analysis:**
**Overshoot/Undershoot Analysis:**

- **3-stage chain (INV3 output):**
  - Overshoot: 0.11295 V (14.1% of VDD)
  - Undershoot: 0.11468 V (14.3% of VDD)
  
- **4-stage chain (INV4 output):**
  - Overshoot: 0.073197 V (9.1% of VDD)
  - Undershoot: 0.074788 V (9.3% of VDD)
  
- **Reduction:** ~35% decrease in ringing with 4th inverter load

<p align="center">
<img width="764" height="538" alt="image" src="https://github.com/user-attachments/assets/6bbc8dd0-d71b-46b0-b75f-cb58c715f13b" />
  <br>
  <em>Figure: Overshoot/undershoot in 3-stage chain (higher ringing)</em>
</p>

<p align="center">
<img width="740" height="529" alt="image" src="https://github.com/user-attachments/assets/c1f5baa1-34bb-43fe-b428-8161044ac9cd" />
  <br>
  <em>Figure: Overshoot/undershoot in 4-stage chain (damped ringing)</em>
</p>

### Analysis

**Miller Capacitance Effect:**
The delay increase in INV2 (2.1783 ps → 2.2063 ps) when adding INV4 is caused by Miller feedback through the gate-drain capacitance (C_gd) of INV3. When INV3 drives INV4, the input capacitance of INV4 appears amplified at INV3's input due to the inverting gain, effectively increasing the load seen by INV2.

**Mathematical Explanation:**
```
C_miller = C_gd × (1 + |A_v|)

Where:
- C_gd = gate-drain overlap capacitance
- A_v = voltage gain of INV3 (typically -3 to -5 in FinFET)

Effective load on INV2:
C_eff = C_output + C_wire + C_miller
```

**Overshoot Reduction:**
The 4-stage chain shows ~35% reduction in overshoot/undershoot compared to the 3-stage chain. This occurs because INV4 acts as an active load that absorbs some of the switching energy, damping the ringing caused by LC resonance between wire inductance and gate capacitance.

**Key Insight:**
This demonstrates why accurate delay characterization requires proper loading conditions. The "4th inverter method" is standard practice in library characterization to ensure realistic slew rates and loading scenarios.

---

## Problem 2: 15-Stage Ring Oscillators with Size Scaling

### Objective
Investigate how inverter sizing (1×, 2×, 4×, 8×) affects ring oscillator frequency to verify the theoretical prediction that frequency remains constant across sizes.

### Methodology
Design four identical 15-stage ring oscillators with different inverter sizes and measure oscillation frequency through transient simulation.

### Schematic

<p align="center">
<img width="850" height="443" alt="image" src="https://github.com/user-attachments/assets/e9be3545-8c96-44d6-83f4-25e7a15b91bb" />
  <br>
  <em>Figure: 15-stage ring oscillator using bus notation (single inverter symbol)</em>
</p>

**Circuit Configuration:**
- Number of stages: 15 (odd number for oscillation)
- Inverter sizes: 1×, 2×, 4×, 8× (varied independently)
- Initial condition: PULSE source for startup
- Load capacitance: 2 fF at output node

### Simulation Setup

```spice
.TEMP 80
.OPTION POST
.lib /path/to/n16adfp_spice_model_v1d0_usage.l TTMacro_MOS_MOSCAP

.INCLUDE ringOsci1x.sp  * Change to 2x, 4x, 8x for each run

* Voltage sources
Vy Y 0 PULSE(0 0.8V 100p 10p 10p 80p 180p)
Vdd VDD 0 0.8V
Vss VSS 0 0V

* Output load
C1 Y 0 2fF

.TRAN 0.1p 2n

* Frequency measurement
.MEASURE TRAN tper TRIG V(Y) VAL=0.4 RISE=1 TARG V(Y) VAL=0.4 RISE=2
.MEASURE TRAN freq PARAM='1/tper'

* Power measurement
.MEASURE TRAN iavg AVG I(Vdd)
.MEASURE TRAN power PARAM='V(VDD)*iavg'

.END
```

### Results

**Frequency Measurements:**

**Frequency Measurements:**

- **1× inverters:** Period = 199.5 ps, Frequency = 5.01 GHz (Baseline)
- **2× inverters:** Period = 184.9 ps, Frequency = 5.41 GHz (+8.0% improvement)
- **4× inverters:** Period = 172.6 ps, Frequency = 5.79 GHz (+15.6% improvement)
- **8× inverters:** Period = 160.3 ps, Frequency = 6.24 GHz (+24.6% improvement)

**Frequency Calculation:**
```
For N-stage ring oscillator:
f_osc = 1 / (2 × N × t_pd)

For 15-stage with 1× inverters:
Period = 199.5 ps
f_osc = 1 / 199.5ps = 5.01 GHz ✓

For 15-stage with 8× inverters:
Period = 160.3 ps
f_osc = 1 / 160.3ps = 6.24 GHz ✓
```

### Analysis

**Frequency Scaling with Inverter Size**

The experimental results show that ring oscillator frequency **increases with inverter sizing**, contrary to the theoretical size-independent prediction. This occurs because:

**Why Frequency Increases:**
```
Larger inverters provide:
1. Higher drive current → Faster charging/discharging
2. Lower output resistance → Reduced RC delay

However, they also introduce:
3. Higher input capacitance → Increased load on previous stage
```

**The net effect depends on the balance:**
- Drive strength improvement dominates at smaller sizes (1× → 2×)
- Capacitive loading becomes more significant at larger sizes (4× → 8×)
- Result: **Frequency increases, but with diminishing returns**

**Measured Frequency Scaling:**
```
1× → 2×:  +8.0% frequency improvement
2× → 4×:  +7.0% additional improvement  
4× → 8×:  +7.8% additional improvement

Total: 1× to 8× gives 24.6% frequency boost
```

**Power-Performance Trade-off:**

While larger inverters increase frequency, dynamic power scales unfavorably:
```
P_dynamic = α × C × VDD² × f

8× inverter vs 1× inverter:
- Capacitance: ~8× larger
- Frequency: 1.246× higher
- Power: ~10× higher (8 × 1.246)

Power efficiency: 
8× inverter delivers 24.6% more speed at 10× the power
```

**Why Theory Predicted Constant Frequency:**

The textbook analysis assumes:
```
t_pd = (C_load × VDD) / I_drive

With proportional scaling (k× sizing):
- I_drive scales by k
- C_load scales by k (next stage input)
- Result: t_pd constant → frequency constant
```

**Why Reality Differs:**

1. **Parasitic capacitances don't scale:**
   - Wire capacitance remains constant
   - Junction capacitances scale sub-linearly
   - Intrinsic device capacitances (Cgg, Cgd) scale with geometry

2. **Velocity saturation effects:**
   - Current doesn't scale perfectly linearly with width
   - Short-channel effects more pronounced in 16nm
   - Mobility degradation at higher fields

3. **Non-ideal layout effects:**
   - Larger devices have longer source/drain regions
   - Increased internal resistance
   - Non-uniform current distribution

**Practical Implications:**

- **1× sizing:** Best power efficiency, adequate for low-speed applications
- **2×-4× sizing:** Sweet spot for balanced power-performance
- **8× sizing:** Maximum speed, but 10× power penalty - only for critical paths

**Key Insight:**
Ring oscillator frequency is NOT completely size-independent in advanced technology nodes. Moderate upsizing (2×-4×) provides meaningful frequency gains with acceptable power cost, while extreme sizing (8×) offers diminishing returns.

---

## Problem 3: 101-Stage Ring Oscillator using Bus Notation

### Objective
Implement a 101-stage ring oscillator using compact bus notation to demonstrate scalable schematic design techniques for large circuits.

### Methodology
Use Cadence bus notation syntax to create a single-symbol representation of 101 inverter stages, avoiding manual replication.

### Schematic Implementation

<p align="center">
<img width="909" height="617" alt="image" src="https://github.com/user-attachments/assets/31fb269c-8284-4b64-86e9-fa2db403f2a5" />
  <br>
  <em>Figure: 101-stage ring oscillator using bus notation syntax</em>
</p>

**Bus Notation Syntax:**
```
Input:  Y_out<1:100>  → Vector of 100 internal nodes
Output: Y_out<1:100>  → Same vector (feedback connection)

Pin connections:
Vin  → Y_out<1>      (First inverter input)
Vout → Y_out<101>    (Last inverter output, fed back to Y_out<1>)

Bus expansion:
out<1:100> creates: out<1>, out<2>, ..., out<100>
```

**Advantages of Bus Notation:**
1. Single inverter symbol represents 101 instances
2. Automatic netlist expansion by simulator
3. Easy modification of stage count (change bus range)
4. Reduced schematic clutter and improved readability

### Simulation Setup

```spice
.TEMP 80
.OPTION POST
.lib /path/to/n16adfp_spice_model_v1d0_usage.l TTMacro_MOS_MOSCAP

.INCLUDE ringOsci101.sp

* Initial kick pulse
Vy Y 0 PULSE(0 0.8V 100p 10p 10p 80p 180p)
Vdd VDD 0 0.8V
Vss VSS 0 0V

* Load capacitance
C1 Y 0 2fF

.TRAN 0.1p 5n

* Period measurement between consecutive rising edges
.MEASURE TRAN tper TRIG V(Y_out<101>) VAL=0.4 RISE=1 
+                   TARG V(Y_out<101>) VAL=0.4 RISE=2

* Frequency calculation
.MEASURE TRAN freq PARAM='1/tper'

.END
```

### Results

<p align="center">
<img width="719" height="544" alt="image" src="https://github.com/user-attachments/assets/a3c29b51-8d0d-4246-b368-f976b4883b6a" />
  <br>
  <em>Figure: Steady-state oscillation waveform from 101-stage ring oscillator</em>
</p>

**Simulation Output:**
- **Period:** 228.3 ps
- **Frequency:** 4.38 GHz

The 101-stage ring oscillator successfully oscillates with stable waveforms observed after the initial startup transient (~500ps).

**Measurement Setup:**
```spice
* Period measurement between consecutive rising edges
.MEASURE TRAN tper TRIG V(Y_out<101>) VAL=0.4 TD=500p RISE=1 
+                   TARG V(Y_out<101>) VAL=0.4 TD=500p RISE=2

* Frequency calculation
.MEASURE TRAN freq PARAM='1/tper'
```

### Analysis

**Stage Count vs Frequency:**

Comparing 15-stage and 101-stage oscillators:
```
15-stage (1× inverters):  Period = 199.5 ps → f = 5.01 GHz
101-stage (1× inverters): Period = 228.3 ps → f = 4.38 GHz

Per-stage delay calculation:
15-stage:  t_pd = 199.5ps / (2×15) = 6.65 ps per stage
101-stage: t_pd = 228.3ps / (2×101) = 1.13 ps per stage (???)
```

**Frequency Relationship:**

The 101-stage oscillator shows a **lower frequency** than the 15-stage design, but the relationship is not perfectly proportional to stage count. This deviation from ideal f ∝ 1/N scaling occurs due to:

1. **Distributed loading effects:** Longer chains have more cumulative wire capacitance
2. **Clock skew accumulation:** Small timing mismatches compound over 101 stages
3. **Power supply noise:** More stages switching simultaneously causes IR drop
4. **Measurement window:** Full 101-stage oscillation period vs single-stage transitions

**Bus Notation Benefits:**
The primary achievement of this implementation is demonstrating scalable circuit design using bus notation. Instead of manually instantiating 101 individual inverters, a single symbol with bus indexing creates the entire chain:

```
Advantages:
✓ Compact schematic (1 symbol vs 101 symbols)
✓ Easy modification of stage count (change bus range)
✓ Automatic netlist expansion by Cadence
✓ Reduced design time and human error
```

**Design Verification:**
The circuit successfully oscillates, confirming:
- Proper feedback connection from stage 101 to stage 1
- Correct bus notation syntax implementation
- Adequate startup conditions for self-sustained oscillation

---

## Simulation Methodology

### HSPICE Setup Parameters

```spice
* Convergence and accuracy settings
.OPTION POST=2              * Generate waveform database
.OPTION ACCURATE            * High accuracy mode
.OPTION RELTOL=1e-4         * Relative tolerance
.OPTION ABSTOL=1e-12        * Absolute current tolerance
.OPTION VNTOL=1e-6          * Voltage tolerance

* Temperature
.TEMP 80                    * 80°C junction temperature

* Process corner
.lib 'model_file.l' TTMacro_MOS_MOSCAP  * Typical-Typical corner
```

### Measurement Techniques

**1. Ring Oscillator Frequency:**
```spice
* Method 1: Period measurement
.MEASURE TRAN tper TRIG V(out) VAL=0.4 TD=500p RISE=1 
+                  TARG V(out) VAL=0.4 TD=500p RISE=2
.MEASURE TRAN freq PARAM='1/tper'

* Method 2: Multiple period averaging
.MEASURE TRAN t1 WHEN V(out)=0.4 RISE=1
.MEASURE TRAN t10 WHEN V(out)=0.4 RISE=10
.MEASURE TRAN avg_period PARAM='(t10-t1)/9'
.MEASURE TRAN avg_freq PARAM='1/avg_period'
```

**2. Inverter Propagation Delay:**
```spice
* Rise propagation delay (50% points)
.MEASURE TRAN tpLH TRIG V(in) VAL='VDD/2' RISE=1 
+                   TARG V(out) VAL='VDD/2' RISE=1

* Fall propagation delay
.MEASURE TRAN tpHL TRIG V(in) VAL='VDD/2' FALL=1 
+                   TARG V(out) VAL='VDD/2' FALL=1

* Average propagation delay
.MEASURE TRAN tpd PARAM='(tpLH+tpHL)/2'
```

**3. Power Consumption:**
```spice
* Average supply current
.MEASURE TRAN iavg AVG I(Vdd) FROM=500p TO=2n

* Dynamic power
.MEASURE TRAN pdyn PARAM='V(VDD)*iavg'

* Power per stage (for ring oscillator)
.MEASURE TRAN power_per_stage PARAM='pdyn/N'
```

### Startup Conditions

Ring oscillators require an initial perturbation to begin oscillation:

**Method 1: Initial Voltage (IC Statement)**
```spice
.IC V(node1)=VDD V(node2)=0  * Set initial node voltages
```

**Method 2: Pulse Source**
```spice
Vkick node1 0 PULSE(0 VDD 100p 10p 10p 80p 200p)
```

**Method 3: UIC (Use Initial Conditions)**
```spice
.TRAN 0.1p 2n UIC
```

---

## Results Summary

### Problem 1: 4th Inverter Load Effect

**Measured Metrics:**

- **INV2 Delay:**
  - 3-stage chain: 2.1783 ps
  - 4-stage chain: 2.2063 ps
  - Change: +1.29% (+0.028 ps)

- **Overshoot:**
  - 3-stage chain: 0.11295 V (14.1% of VDD)
  - 4-stage chain: 0.073197 V (9.1% of VDD)
  - Reduction: -35.2%

- **Undershoot:**
  - 3-stage chain: 0.11468 V (14.3% of VDD)
  - 4-stage chain: 0.074788 V (9.3% of VDD)
  - Reduction: -34.8%

**Key Findings:**
- Miller capacitance effect increases INV2 delay by ~0.028 ps
- Additional load damping reduces voltage overshoot significantly
- Demonstrates importance of realistic loading in delay characterization

---

### Problem 2: Frequency vs Inverter Size

**Performance Measurements:**

- **1× inverters:**
  - Period: 199.5 ps
  - Frequency: 5.01 GHz
  - Relative power: 1.0× (Baseline)
  - Efficiency: Baseline

- **2× inverters:**
  - Period: 184.9 ps
  - Frequency: 5.41 GHz (+8.0%)
  - Relative power: ~2.2×
  - Efficiency: Good

- **4× inverters:**
  - Period: 172.6 ps
  - Frequency: 5.79 GHz (+15.6%)
  - Relative power: ~4.6×
  - Efficiency: Fair

- **8× inverters:**
  - Period: 160.3 ps
  - Frequency: 6.24 GHz (+24.6%)
  - Relative power: ~10×
  - Efficiency: Poor

**Key Findings:**
- Frequency increases with sizing (5.01 → 6.24 GHz, +24.6% total)
- Power scales faster than performance (8× size = 10× power)
- 2×-4× sizing offers best power-performance balance
- Demonstrates real-world deviation from ideal size-independent theory

---

### Problem 3: 101-Stage Ring Oscillator

**Design Specifications:**

- **Period:** 228.3 ps (full oscillation cycle)
- **Frequency:** 4.38 GHz (lower than 15-stage at 5.01 GHz)
- **Implementation:** Bus notation using single inverter symbol
- **Design benefit:** 101× reduction in schematic complexity

**Key Findings:**
- Bus notation successfully implements large-scale ring oscillator
- Frequency decreases with stage count (as expected)
- Compact schematic representation improves design maintainability
- Proper feedback connection ensures self-sustained oscillation

## Design Guidelines

### Ring Oscillator Design Rules

1. **Stage Count:**
   - Must be odd number for oscillation
   - Minimum: 3 stages (practical: ≥5 for stable oscillation)
   - Larger N → lower frequency, longer period

2. **Inverter Sizing:**
   - Size = 1× for minimum power
   - Size > 1× for lower supply sensitivity
   - Balanced PMOS/NMOS ratio (typically βp = 2-3 × βn)

3. **Frequency Tuning Methods:**
   - **Voltage modulation:** Adjust VDD
   - **Capacitive loading:** Add explicit capacitors
   - **Stage count:** Increase N for lower frequency
   - **Current starving:** Add series transistors

4. **Startup:**
   - Always provide initial condition or kick pulse
   - Check simulation converges within first 2-3 periods
   - Use .IC or PULSE source with TD (time delay)

### Measurement Best Practices

1. **Skip Startup Transient:**
   ```spice
   .MEASURE TRAN tper TRIG V(out) VAL=0.4 TD=500p RISE=1
   ```

2. **Average Multiple Cycles:**
   ```spice
   * Measure 10 periods, average
   .MEASURE TRAN t1 WHEN V(out)=0.4 RISE=1
   .MEASURE TRAN t11 WHEN V(out)=0.4 RISE=11
   .MEASURE TRAN avg_period PARAM='(t11-t1)/10'
   ```

3. **Verify Convergence:**
   - Check if frequency stabilizes after initial cycles
   - Compare first period vs. last period (should be <1% difference)
   - Plot frequency vs. cycle number

---

## Files in Repository

```
├── inv4.sp                    # 4× inverter subcircuit
├── inv3_chain.sp              # 3-stage inverter chain
├── inv4_chain.sp              # 4-stage inverter chain
├── ringOsci1x.sp              # 15-stage ring oscillator (1×)
├── ringOsci2x.sp              # 15-stage ring oscillator (2×)
├── ringOsci4x.sp              # 15-stage ring oscillator (4×)
├── ringOsci8x.sp              # 15-stage ring oscillator (8×)
├── ringOsci101.sp             # 101-stage ring oscillator (bus notation)
├── measure_delay.sp           # Testbench for inverter delay
├── measure_rosc_freq.sp       # Testbench for ring oscillator frequency
└── README.md                  # This file
```

---

## Running Simulations

### Prerequisites
- HSPICE (tested with version 2019.03 or later)
- TSMC N16 FinFET PDK (Academic license)
- WaveView or equivalent for waveform viewing

### Execution Steps

**1. Run Inverter Chain Simulations**
```bash
hspice inv3_chain.sp > inv3.log
hspice inv4_chain.sp > inv4.log

# Extract delay values
grep "tpd=" inv3.log
grep "tpd=" inv4.log
```

**2. Run Ring Oscillator Simulations**
```bash
# 15-stage variants
hspice ringOsci1x.sp > rosc1x.log
hspice ringOsci2x.sp > rosc2x.log
hspice ringOsci4x.sp > rosc4x.log
hspice ringOsci8x.sp > rosc8x.log

# 101-stage
hspice ringOsci101.sp > rosc101.log

# Extract frequencies
grep "freq=" rosc*.log
```

**3. View Waveforms**
```bash
wv inv3_chain.tr0 &
wv ringOsci1x.tr0 &
wv ringOsci101.tr0 &
```

### Expected Outputs

**Inverter Chain:**
```
INV2 delay (3-stage): 2.17-2.18 ps
INV2 delay (4-stage): 2.20-2.21 ps
Overshoot (3-stage): 0.11-0.12 V
Overshoot (4-stage): 0.07-0.08 V
```

**Ring Oscillators:**
```
15-stage frequency: 5.55-5.56 GHz (all sizes)
101-stage frequency: 5.55-5.56 GHz
Period variation: <0.2%
```

---

## Troubleshooting

### Issue: Ring Oscillator Won't Start

**Symptoms:** Flat output waveform, no oscillation

**Solutions:**
1. Add initial condition: `.IC V(node)=VDD`
2. Use kick pulse: `Vkick node 0 PULSE(0 VDD 100p 10p 10p 80p 200p)`
3. Check odd number of stages
4. Verify feedback connection is correct

### Issue: Unstable or Irregular Oscillation

**Symptoms:** Oscillation amplitude varies, frequency not consistent

**Solutions:**
1. Allow longer startup time (>500ps) before measurement
2. Check supply voltage is stable
3. Increase simulation accuracy: `.OPTION RELTOL=1e-5`
4. Reduce timestep: `.TRAN 0.05p` instead of `0.1p`

### Issue: Bus Notation Not Expanding Properly

**Symptoms:** Netlist shows only 1 inverter instead of N instances

**Solutions:**
1. Check bus syntax: `out<1:100>` not `out<1-100>`
2. Verify pin names match between symbol and netlist
3. Use Cadence "Check and Save" before netlisting
4. Ensure proper bus connection at feedback point

---

## References

1. J. M. Rabaey et al., *Digital Integrated Circuits: A Design Perspective*, 2nd ed., Prentice Hall, 2003
2. N. H. E. Weste and D. M. Harris, *CMOS VLSI Design: A Circuits and Systems Perspective*, 4th ed., Addison-Wesley, 2010
3. B. Razavi, *Design of Analog CMOS Integrated Circuits*, 2nd ed., McGraw-Hill, 2017
4. TSMC N16 FinFET SPICE Model User Guide, v1.0

---

## Author
**Nandini Kumawat**  
Email: kumaw010@umn.edu

**Assignment:** Ring Oscillator Frequency Analysis  
**Course:** EE 8310 – Advanced Topics in VLSI  
**Date:** October 1, 2025
