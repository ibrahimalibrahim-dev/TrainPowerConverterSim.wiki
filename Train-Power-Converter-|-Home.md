<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/fb459dd3-a6c1-4e3e-8487-edbd18be171a" alt="Figure 3.5: S4 is off and D2 and D3 is active (Mitra & Chowdhuri, 2016)" />
</div>

## Introduction:
The configuration of power conversion devices encompasses a variety of fields from electrical engineering (Hart, p.1). Power conversion is present in power electronics application in both high-power conversion equipment and in day-to-day equipment. Amongst its many applications, it includes an ac (Alternating current) to dc (Direct current), dc to ac, and unregulated to regulated dc voltage conversion (Hart, p.1). 


In particular, the ac-to-dc converters are classified as rectifiers (Hart, p.2). An application example of such a rectifier would be in electric trains as shown in Figure 1.1. Amongst the various power converters embodied in electric trains, it consists of a rectifier that converts the ac current entering the transformer to a low dc voltage, which the train can use (McFadden, 2020).

 
Two papers are discussed in this report. After an obstacle is faced simulating the traction circuit from the first paper, the second paper is analyzed with the intention of simulating it due to its resemblance to the topic. The obstacle is discussed in detail.


The first paper elaborates on an approach for railway electrical traction drive systems utilizing converters consisting of a single-phase rectifier, dc-link circuit and a three-phase inverter (Gou et al, 2016). In comparison between the single-phase rectifier and the three-phase inverter component, the former is more frequently faulted than the latter. 


Hence, a new approach to quickly diagnose the fault in the single-phase pulse width modulation rectifier with open-switch analysis is presented. The approach uses the assistance of residual generation, mixed logical dynamic (MLD) model, and control system to measure and command signals to the circuit. On top of its diagnose rate, the approach is applicable to electrical traction applications due to its simplicity in structure and reliability in its method.


Since the circuit features diodes and IGBTs, a discussion highlighting their main characteristics under ideal and non-ideal assumptions is compelling. For diodes, the electronic switches are defined as forward biased (ON) when the current from the anode-cathode polarity is positive (Hart, p.6) as shown in figure 1.2. 


In contrast, they are reverse- biased (OFF) when the voltage across anode-cathode polarity is negative. Under the assumption of idealized characteristics, It is evident that circuits become open when the voltage across them is negative and vice versa.


In contrast with diodes, IGBTs are able to control their turn-on and turnoff stages as shown in figure 1.3. To enable the transistor, an appropriate gate-source voltage is to be applied to achieve saturation. The IGBT’s driver circuit is similar to MOSFET switches while the on-state characteristics are similar to those of BJTs (Hart, p.11). The ideal and non-ideal characteristics are shown in figure 1.3. 


Both IGBTs and diodes in the traction circuit are assumed to be ideal components.
Via the agency of MATLAB’s Simulink simulator, this type of rectifier in electric trains is investigated amongst all parts involved in the procedure. Despite the circuit’s slight modification for simulation purposes, the paper is closely followed.

## First Paper:

The rectifier is exploited to govern both the active and reactive power flowing through grid to establish a unity power factor activity in addition to regulating the dc-link Voltage $U_{dc}$. Figure 2.1 displays the grid voltage $U_N$  and catenary current $i_N$. RN and $L_N$ are the traction winding leakage resistance and inductance, respectively. $U_{ab}$ is the rectifier’s input voltage where $C_2$ and $L_2$ are the series resonant circuit capacitance and inductance, respectively. The dc-link capacitance is $C_d$.

 
The switching functions are characterized as

$$ S_A = \begin{cases} 
1 & \text{when } D_1 \text{ or } T_1 \text{ is On} \\
0 & \text{when } D_2 \text{ or } T_2 \text{ is On} 
\end{cases} $$

$$ S_B = \begin{cases} 
1 & \text{when } D_3 \text{ or } T_3 \text{ is On} \\
0 & \text{when } D_4 \text{ or } T_4 \text{ is On} 
\end{cases} $$

Where the relationship between Switches $S_A$ and $S_B$ are highlighted alongside command signals $s_1$ - $s_4$ in Table 2.1. The table shows that it considers the sign of the catenary current to draw a robust conclusion.


According to the function characterization, it is noted that the upper and lower switches of either leg cannot be turned on simultaneously. Moreover, having both $s_1$ and $s_2$ off would result in a dead-time period of PWM, which could also be due to an open-circuit fault in either of the corresponding switches.


In contrast to the paper that follows, real traction drive systems can encounter both IGBTs and Diode open-circuit faults. However, the paper’s analysis assumes that only either one happens at a time.


The analysis is split into two categories: IGBT Open-circuit Fault of rectifier and Diode Open-Circuit Fault Analysis. It should be noted that IGBT and Tn, where n = 1, 2, 3, 4, are used interchangeably.

### IGBT Open-Circuit Fault Analysis:

The circuit is first analyzed when the IGBTs are at fault. Although only T1 is examined extensively, the same analysis can be applied for the rest of the IGBTs. 

In figures 2.1.1 and figure 2.1.2, two circuits are displayed when the catenary current $i_N$ is negative. This is due to the unique structure of the circuit where positive catenary current always bypasses through $D_1$ regardless of the $T_1$ being faulty, resulting in a consistently normal waveform for the positive half of the cycle. Therefore, the analysis of each circuit topology in this section is focused on only when the catenary current is negative.

**Command signals 1010:** Beginning with left circuit in figure 2.1.1, the circuit shows the topology for command signals 1010, with respect to $s_1$ - $s_4$, when switch $T_1$ is operating in an optimal condition. The command signals enable switches $T_1$ and $T_3$ while disabling $T_2$ and $T_4$. Particularly, $i_N$ can only leave from point b through $D_3$. Similarly, $i_N$ can reach point a by either bypassing  $T_2$ or $D_2$. 


Returning to the analysis, when $T_1$ is functioning accordingly, the negative current begins from the source, goes through $D_3$, and returns to the source by flowing through both $T_1$ and the traction winding leakage components, $R_N$ and $L_N$. This results in the grid voltage $U_N$ charging the inductor, easing the process of energy storage. This entails an amplitude increase of the catenary current, leading to the energy in the dc-link capacitor to be released to the load. Therefore, the voltage across the dc-link reduces.

Revisiting figure 2.1.1, the right-sided circuit showcases the current when $T_1$ is faulty. Since the IGBT is open circuited, the current cannot pass through $T_1$ after flowing through $D_3$. Instead, $i_N$ can only complete the loop by flowing through the dc-link capacitor and through $D_2$ to return to the source. 


The reasoning behind it lies with command signal itself. Examining the command signal 1010, the combination of having a HIGH command signal to $T_1$ while simulatively $T_1$ being faulty allows the energy stored in the inductor to be released. Since the inductor current cannot rapidly change, it must flow through $D_2$ after $D_3$.


In this case, the dc-link capacitor is charged by both the inductor and grid voltage, concurrently. This results in the catenary current to decline in amplitude and the dc-link voltage $U_{dc}$ to rise. Since the amplitude of the catenary current is reducing, the amplitude increase of the dc-link is limited. That limitation is based entirely on the load. Coincidentally, the same analysis for command signals 1000 can be drawn from the analysis of command signals 1010. Since $T_3$ is unused in both conditions of $T_1$, the same conclusion reached when the command is 1010 is the conclusion when it is 1000.


**Command signals 1001:** Moving to figure 2.1.2, the left-sided circuit shows the topology for command signals 1001, with respect to $s_1$ - $s_4$, when switch $T_1$ is operating in an optimal condition. The command signals enable switches $T_1$ and $T_4$ while disabling $T_2$ and $T_3$. When $T_1$ is functioning accordingly, $i_N$ bypasses $T_4$ and $T_1$ by flowing through the dc-link capacitor. In this instant, the inductor is charged by both $U_{ab}$ and $U_{dc}$, leading to energy being stored. Subsequently, the voltage of the dc-link reduces while the amplitude of $i_N$ greatly increases.


Revisiting figure 2.1.2, the right-sided circuit showcases the current when $T_1$ is faulty for the same command signal. In this arrangement, $i_N$ only bypasses $T_4$ and $D_2$. This allows the inductor to be charged by the grid voltage only, permitting an increase of catenary-current’s amplitude. 
The analysis of these two command signal arrangements highlights that a faulty $T_1$ does not necessarily lead to $i_N$ decreasing in amplitude. Equivalently, a perfectly functioning $T_1$ does not necessary lead to $i_N$ increasing in amplitude.


Although the paper does not mention it due to its trivialness, it should be noted that command signals discussed intentionally start with 10xx. Since $T_1$ is under scrutiny, command signals 01xx, where xx could be any binary combination, would defeat the purpose since the faulty and optimal status of the switch would constantly give out the same circuit analysis. As for 00xx and 11xx, the switching characterization of $S_A$ and $S_B$ should be referred to as it defines the scheme.  


Part (a) of Figure 2.1.3 visualizes the catenary current and the dc-link voltage waveforms during both states of $T_1$ for commands 1010 and 1000. It is apparent that only when T1 is faulty that the waveform’s negative cycle gets distorted due to an amplitude decrease. Part (b) of the figure displays $U_{dc}$, concentrating on the period at which the amplitude increases as a consequence of the dc-link capacitor being charged by both the inductor and grid voltage. 


As for 1000, $i_N$ and $U_{dc}$ waveforms are the same but with $T_1$ periods swapped around.


### Diode Open-Circuit Fault Analysis:

Similar to IGBT analysis, the switch is investigated, particularly the diodes, under optimal and faulty conditions. Similar to before, although only switch $S_A$, particularly $D_1$, is focused on, the same analysis can be extended to the rest of the switches. 


In contrast with IGBT analysis, diode analysis is only affected when the $i_N$ is positive, since negative catenary current always bypasses through $T_1$ regardless of the $D_1$ being faulty, resulting in a consistently normal waveform for the negative half of the cycle. Therefore, the analysis of each circuit topology in this section is focused on only when the catenary current is positive. It is crucial to highlight that diode analysis is completely different to the IGBT analysis despite them being both from the same circuit. This difference is unraveled by inspecting figures 2.2.1 and 2.2.2.

*Command signals 1010, 1001 and 1000:* Beginning with left circuit in figure 2.2.1, the circuit shows the topology for command signals 1010, with respect to $s_1$ - $s_4$, when switch $D_1$ is operating in an optimal condition. The command signals enable switches $T_1$ and $T_3$ while disabling $T_2$ and $T_4$. Particularly, $i_N$ can only leave from point a through $D_1$. The positive current begins from the source, goes through $D_1$, and returns to the source by flowing through $T_3$. This results in the grid voltage $U_N$ charging the inductor, easing the process of energy storage. This entails an amplitude increase of the catenary current, leading to the energy in the dc-link capacitor to be released to the load. Therefore, the voltage across the dc-link reduces.


However, when $D_1$ is faulty, the catenary current does not have any path to bypass $s_1$ as shown in the right-sided circuit of figure 2.2.1. The only other path it can flow through is via $T_3$. Nonetheless, an instantaneous change in inductor current can lead to a sharp increase of inductor voltage. 


Moreover, in accordance to Kirchhoff’s law, an abrupt voltage rise in a rectifier can result in stress on either switch on leg A. Figure 2.2.3 demonstrates the severity of the situation when the catenary current is open resulting in a 50,000 volts in a fraction of a second. Given that IGBT’s rated blocking voltage is 6.5 kilovolts, the abnormal voltage stress can result in an IGBT overvoltage-failure. Therefore, diode open-circuit fault is amongst the most hazardous faults in a traction converter. 
Similar hazardous faults are faced for command signals 1001 and 1000 when D1 is faulty, presented in figure 2.2.2.

### Open-Switch Fault Detection:

Two techniques are used to locate the faulty switch out of the four in the circuit: system residual generation and command-swap. Although the paper does not give the second technique a name, command-swap fits its function as a name. 


Only the derivation result of each expression is mentioned. For the full derivation, the paper should be referred to.


Beginning with the first technique, the system residual expression for each $T_n$ switch being faulty are:

$$
\hat{i} _{NT1} = \frac{S_1 S_2 U _{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) 
$$

$$
\hat{i} _{NT_2} = -\frac{S_2 (S_1 + \delta) U _{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_3} = -\frac{S_3 S_4 U _{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_4} = \frac{S_4 (S_3 + \delta) U _{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

Where <ins>$s_n$</ins> is NOT $s_n$ (which corresponds to a specific switch command) and the auxiliary binary variable δ is defined as:

$$
\delta = 1 \iff \dot{i}_{N} > 0
$$

$$
\delta = 0 \iff \dot{i}_{N} < 0
$$

The rest of the variables are already discussed. Observing the residual expressions, it becomes clear that the maximum system residual value for any faulty switch is:

$$
\left[\hat{i} _{NT_n}\right] _{\text{max}} = \frac{U _{dc}}{R_N}
$$


Since the maximum value depends only on the dc-link voltage and traction winding resistance, the detection process becomes easy. As an example, typical dc-link voltage and winding resistance are 2700 to 3600 volts and 0.068 Ω, respectively. Therefore, the system residual becomes extremely large, which directly aids detectability.


Although the system residual value can detect a fault, it does not specifically identify which of the four switches is faulty, since switches $T_1$ and $T_4$ both give a negative value while switches $T_2$ and $T_3$ both give a positive value. That is where the second technique fits in.


For the command-swap technique, the method proposed to identify faulty IGBT is through switching the current command signal pattern to the command signal 1010 after a fault detection. As a consequence, the system residual becomes a zero only if $T_2$ or $T_4$ were originally faulty. However, if switches $T_1$ or $T_3$ were originally faulty, the residual system value would remain the same. 


As for the fault diagnosis time, the paper should be referred to concerning it. Since the main troubleshooting technique is already discussed, the fault diagnosis time is left out due to its irrelevance.


## MATLAB Simulation: 

To simulate the theoretical part, the traction circuit is constructed in MATLAB’s Simulink as illustrated in figure 2.4.1. Due to Simulink’s environment, extra blocks were necessary to be included into the circuit in order for the simulation to run, such as a solver configuration block and tools converters. Moreover, scope blocks are added to verify the waveforms at certain points in the circuit.


Starting from the left side of the circuit, the grid voltage is shown. Since ground must be included into the circuit under SIMULINK’s environment, the grid voltage is split into two to satisfy such a requirement. 


In the paper, the grid voltage $U_N$ is taken to be 1550 $V_{rms}$. However, due to MATLAB’s interface, AC source voltages do not take in RMS values. Therefore, under trial and error, the AC voltage source is estimated to be 2107 V, which is verified to be 1550 when converted back to RMS format as shown in the circuit.


Revisiting the beginning of circuit analysis, the command signal is considered to be 1010 when $T_1$ is under investigation. To replicate that instant, the simulation is set to 0.5 seconds where the first 0.25 seconds corresponds to the IGBT functions accordingly (15 V is applied to $T_1$) while the second half is when $T_1$ open-circuited (0 V is applied to $T_1$). In particular, 15 V is chosen since it is the recommended voltage at IGBT’s gate. In contrast to $T_1$, $T_2$ is fed a constant 15 V while $T_3$ and $T_4$ are open circuited (grounded). The rest of the component values are taken from the paper which are irrelevant to the discussion.


Figure 2.4.2 provides the catenary current waveform of the constructed circuit when $T_1$ is both normal and faulty. In comparison with figure 2.1.3, the magnitude of the simulated catenary current does not match the paper’s catenary current in the instant of 1010. Moreover, when $T_1$ is open-circuited (after the 0.25 seconds mark), not only does the waveform seem to become more negative, there also appears to be a discrepancy with the distorted region. 


In the theoretical analysis, the waveform is distorted only when the waveform is negative due to the inductor-capacitor path taken. However, figure 2.4.2 shows the waveform to be distorted when the current is positive. Furthermore, Figures 2.4.3 and 2.4.4 show the grid voltage $U_N$ and the pulse generated at $T_1$, respectively, verifying the inputs to be precisely accurate.


Figure 2.4.5 showcases the dc-link voltage. In contrast with figure 2.1.3, the waveform simulated is a complete mismatch to the paper’s result. By increasing the runtime when $T_1$ is faulty, SIMULINK’s waveform settles at 4000 V whereas the paper’s waveform settles at 3000 V. Additionally, the dc-link voltage is measured to be 6.2 V when $T_1$ is normal, further strengthening the mismatch.


Despite adjusting the values of on-state resistance and off-state conductance with various threshold voltages for the IGBT, the result remains a mismatch. Similarly, modifying diode’s forward voltage, On-resistance and off-conductance gave similar results. Due to this obstacle, the rest of the paper is not followed through all the way. Furthermore, other circuit analyses, such as power efficiency across the switches, are not calculated due to this phenomenon’s presence.

## Second Paper:
Analyzing the aforementioned circuit shown in Figure 3.1, the second paper presents a compound of a full wave rectifier and a boost converter (Mitra & Chowduri, 2016).
The purpose of this circuit is to convert the AC power to DC power in a controlled manner. In addition to conversion, DC output is regulated by PWMs which can be output within a range from 0 volts to a value above the rectified voltage source.


### Analysis:
**Boost Converter:** The overall circuit is a boost converter under closer examination. Consider the full wave rectifier as a switch, the remaining factors that are notable are the inductor in series with the voltage source, switch that shorts the circuit when active, and a capacitance and resistance load. This in its fundamental form is a boost converter where the switch controls the duty cycle of the circuit therefore controlling the output voltage.


Like an average boost converter when the switch off the inductor is being charged as well as the load capacitor and resistor. Once the switch is closed, the system becomes short circuited where the source voltage would charge the inductor. Once the switch is off again, the system would have more power in the system as it would be betting voltage from the voltage source as well as the inductor itself.


**Thyristors and PWMs:** Thyristors are the core component of this circuit that essentially act like a switch for the overall boost converter. The thyristors are switches that are voltage controlled, having the thyristors on and off at a set frequency a PWM can be generated. When a singular switch is turned on, i.e. $S_2$ in Figure 3.2, the load would have 0V as the active diode would direct the current back to the voltage source. After the switch $S_2$ is off after a given time, the load would obtain the positive AC magnitude. 


Once the AC signal hits 0V, the circuit's AC source would output the negative voltage which would be rectified due to the full wave bridge rectifier. However, similar to the of Figure 3.2, as seen in Figure 3.4, switch $S_4$ would be on and therefore driving the load to a voltage of 0V for a set amount of time. 


When the switch is off after a given time, the load would obtain the absolute value of the negative AC magnitude. Thus, creating a PWM.


**Full Wave Bridge Rectifier:** When the switches are all off, the only device controlling the current flow are the four diodes which are active, depending on the direction of the current there would be two active diodes at a time both directing current for the load to receive positive voltage.

**Full Circuit:** The full circuit starts as an AC voltage input. Based on the switches that are active, the load would be driven to 0V which acts as a PWM. When the switches are inactive, the full wave bridge rectifier is implemented to convert the AC input into a DC output. 

Due to the configuration of the switch, inductor, capacitor, and load this output can be controlled to greater magnitudes of the AC voltage supplied. 


**Calculations:** The flow of logic from the basic parameters of this circuit would allow better comprehension of the operations of this circuit. Initially, Assuming the supply voltage is $V_S$ to be sinusoidal, the AC side of the rectifier can be governed as by the following direction:


$$ V_S = j \omega L_S I_{S_1} + V_{C_1} $$


where $I_{S1}$ and $V_{C1}$ are the source current and the voltage across the converter, respectively, corresponding to the fundamental frequency (Mitra & Chowduri, 2016). 
The voltage across the converter is generated by the PWM switching the dc bus voltage and can be equated as:


$$ V_C = m_a V_{DC} $$


Where $m_a$ is the amplitude of modulation index, which is $\frac{V_{sin}}{V_{tri}}$. Considering the voltage across the switches is important for the power loss across the entire system as it would determine the efficiency of this design due to switches not being ideal. 


**Case 1: Switch $S_2$ ON (Figure 3.2)**
When $S_2$ is ON, the capacitor and load would be shortened and diode $D_4$ would be active there for VC = 0. The voltage across the inductor can be expressed as:


$$ V_S = L_S \frac{di_S}{dt} + V_C $$


Since VC is known to be driven low, it can be neglected and the equation could be simplified to 

$$ V_S = L_S \frac{di_S}{dt} = L_S \frac{I_2 - I_1}{T_{on}} $$

This can be written as 

$$ I_2 - I_1 = \frac{V_S T_{on}}{L_S} $$

where $I_1$ is the initial current of the inductor before switch $S_2$ turns on and $I_2$ is the final current of the inductor during the ON period. 


**Case 2: Switch S2 OFF (Figure 3.3)**
When S2 is off, diode $D_1$ is active. From here diodes $D_1$ and $D_4$ are active, leading to the current being guided through the load and where the capacitor begins to charge. As discussed before this is one half of the full wave bridge rectifier. 


Therefore, this drives a positive voltage of the source with the voltage across the load and the capacitor being equivalent expressed as $V_C$ = $V_{DC}$. The corresponding voltage through the inductor is:

$$ V_S = L_S \frac{di_S}{dt} + V_{DC} $$

After being rearranged, the equation becomes:

$$ V_S - V_{DC} = L_S \frac{di_S}{dt} $$

Simplifying it further:

$$ V_S - V_{DC} = L_S \frac{I_1 - I_2}{T_{off}} $$

$$ I_2 - I_1 = \frac{V_{DC} - V_S}{L_S} T_{off} $$

From the previous derived equations: 

$$ I_2 - I_1 = \frac{V_{DC} - V_S}{L_S} T_{off} \quad \text{(when } S_2 \text{ is off)} $$

and 

$$ I_2 - I_1 = \frac{V_S T_{on}}{L_S} \quad \text{(when } S_1 \text{ is on)} $$

By Setting them equal to each other, the DC voltage output can be determined output in the following:

$$ (V_{DC} - V_S) T_{off} = V_S T_{on} $$

$$ V_S (T_{on} + T_{off}) = V_{DC} T_{off} \implies V_S T = V_{DC} T_{off} $$

$$ V_S \left(\frac{T_{off}}{T}\right)^{-1} = V_{DC} \implies V_S (1 - D)^{-1} = V_{DC} $$

$$ \frac{V_S}{1 - D} = V_{DC} $$

From the given voltage input to output equation that had just been derived it is more apparent that the circuit, as a whole, creates a PWM and in turn creates a boost converter. 

**Case 3: Switch S4 ON (Figure 3.4)**

The same theory applies to this case as it did for case 1 as the load and capacitor is shorted with the there being the same change in current across the inductor as was observed from case 1.

**Case 4: Switch S4 ON (Figure 3.5)**

The same theory applies to this case as it did for case 2 as negative voltage redirects to the same direction giving the load and capacitor a positive voltage signal rather than a negative one.

**Power Factor:**

The Power Factor of a load is designed as the ratio of average power to apparent power. As shown in the equation: 

$$ \text{pf} = \frac{P}{S} = \frac{P}{V_{RMS} I_{RMS}} $$

with P as power and S being apparent power. In sinusoidal AC circuits, the calculation from the given power factor equation becomes pf = cos θ (Hart, p.1). It is important to note that apparent power in AC circuits is the magnitude of complex power. Power factor is the measure of evaluating how effectively the incoming electrical power is being utilized in an electrical system. Therefore, from an intuitive understanding, the higher the power factor is, the more efficient the electrical system is.

**Phasors:**

In the paper, the controller is implemented by inserting a loop for reference input of phase angle. The phase angle is compared to the actual phase angle for a working circuit so that the users of the circuit could adjust the design to operate at any power factor. A general phasor diagram for the converter is shown in Figure 3 where a lag can be seen between the source current and the voltage source itself by a phase of θ. 

## Conclusion:
The first paper showcases a developed approach to diagnosing open-switch faults in single-phase PWM rectifiers, using two simple techniques, as presented. The procedure requires no extra hardware aside from command signals, and measurements of the catenary current and dc-link voltage, which happens to be available in high-speed trains. 
Therefore, the method is independent of the system load and grid voltage. However, the method is only in effect when the IGBT is gated. Due to the rectifier's dependence on command signals, it cannot work as a full diode bridge.


The system residual for each switch is continuously compared against the threshold until a fault is detected. Following that, a command-swap is applied to specifically locate the faulty switch. The diagnosis procedure is solid with minimum requirements. Only a single threshold value is needed for all four switches. 


In regard to the simulation, it is hypothesized that only due to SIMULINK’s non-ideal component characteristics did the discrepancy occur. Due to the discrepancy, other analyses investigating the robustness of the circuit were not achieved. In addition to that, an implementation of a train model using MATLAB’s vehicle simulation, where natural forces would act on it similar to how they would in real trains, was in place. This would essentially fully simulate the system both in terms of circuit practicality and in-motion simulation, which would enable further conclusions to be drawn. Despite the obstacle faced with the simulation, the theoretical aspect still holds. 


Following this, the second paper is selected due to its resemblance to the topic of the traction. In doing so, the techniques learnt in the first paper can still be put into use.


The purpose of the circuit is to convert the AC power to DC power in a controlled manner. In addition to conversion, DC output is regulated by PWMs which can be output within a range of 0 volts to a value above the rectified voltage source. 


The different types of applications for the PWM rectifier are highlighted. From the analysis, the flexibility of the rectifier is apparent since it can operate under various modes of operations. Moreover, the flexibility can be further improved by adding in a control of input phase angle. This would ease the tracking process of the required phase angle, which is generally solely dependent on the user’s specific requirement. Although a simulation is not made possible, the theory is discussed in detail.


Viewing the two papers, a comprehensive understanding of rectifiers can be formed adequately.

## Figures and Tables:
![image](https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/ed2ae704-ea6e-424a-91c1-fa3b2d4b095f)

<p align="center">
Figure 1.1: Anatomy of an electric train (McFadden, 2020).
</p>



![image](https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/d78519c8-8740-47f0-ab45-5a96bef1a9f6)

<p align="center">
Figure 1.2: Diode’s non-ideal and ideal current-voltage characteristic, respectively (Hart, p.6).</p>



![image](https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/92c204bc-9d2e-48e5-83b2-63b1adb68303)

<p align="center">
Figure 1.3: IGBT’s non-ideal and ideal current-voltage characteristic, respectively (Hart, p.10).</p>



![image](https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/3ce1968c-d336-4f21-a82c-3a5f8f4c0947)

<p align="center">
Figure 2.1: Topology of the single-phase PWM rectifier circuit.
</p>


<p align="center">
Table 2.1: Truth Table of SA and SB.
</p>

![image](https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/213ed9ae-43aa-4561-8d17-0883d6507a5b)


<div align="center">

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/81363578-81d0-4989-ad5e-6725943434f4" />

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/1e95e134-3f86-420b-a248-5dc0a6d0a12f" />

Figure 2.1.1: The normal (left circuit) and faulty (right circuit) topologies of T1 for signal command 1010 and 1000.



<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/bf40088c-807d-4707-8fe4-ab5b79fdd3c7" />

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/618b86b1-d7c1-4c64-8a2d-9ab91df49313" />

Figure 2.1.2: The normal (left circuit) and faulty (right circuit) topologies of T1 for signal command 1001.



<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/229e0d49-93fc-44af-a0f6-42b829ed8e9e" />

Figure 2.1.3: Paper’s simulation in both states of T1 (IGBT open-circuit t = 1 s): (a) Grid voltage and catenary current waveforms (UN/V,iN/V), (b) DC-link voltage waveform (Udc/V).






<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/14c06276-44cf-43f9-9585-709962e4ef8a" />

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/11b26c11-644e-4a55-8685-d4dbc642d091" />

Figure 2.2.1: The normal (left circuit) and faulty (right circuit) topologies of D1 for signal command 1010.



<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/827e5acf-b0ff-477e-b8f7-59cd3d665e11" />

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/700ff48b-cb75-4caf-a91d-589d611ced07" />

Figure 2.2.2: The normal (left circuit) and faulty (right circuit) topologies of D1 for signal command 1001 and 1000.




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/92dc8015-9dc3-4391-aaa3-8e186b9177a2" />

Figure 2.2.3: Paper’s Simulation in both states of D1 (Diode open-circuit t = 1s): (a) Grid voltage and catenary current waveforms (UN/V,iN/V), (b) input voltage of the rectifier (Uab/V).


<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/f4ff51de-bac3-4795-bb9b-317fffd3af50" />

Figure 2.4.1: Traction Circuit constructed in Simulink.





<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/9b619891-9752-480f-b22d-763c0042e39b" />

Figure 2.4.2: SIMULINK’s catenary Current waveform when T1 when it is optimal (t = 0s) and when it is faulty (t = 0.25s).

<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/3378e8cd-c461-4ebc-82c3-7101997232a7" />

Figure 2.4.3: SIMULINK’s Grid Voltage UN.




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/a11756af-fece-4c9f-8285-ae0792454bce" />

Figure 2.4.4: SIMULINK’s Pulse generated at T1.





<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/8aced6a4-50cb-41fa-9287-18e251261f3f" />

Figure 2.4.5: SIMULINK’s DC-link voltage Udc waveform.




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/d4b4f530-9383-4d94-bcbb-71f82c3a68ab" />

Figure 3.1: PWM boost rectifier (Mitra & Chowdhuri, 2016)




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/3188b3ee-b8f7-4474-8430-fcdeef87ecff" />

Figure 3.2: S2 is on and D4 is active (Mitra & Chowdhuri, 2016)




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/59696807-497e-4c38-b9f3-820375d86bb9" />

Figure 3.3: S4 is off and D1 and D4 is active (Mitra & Chowdhuri, 2016)




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/781733b0-9500-40c4-937d-c2902a85c81a" />

Figure 3.4: S4 is on and D2 is active (Mitra & Chowdhuri, 2016)




<img src="https://github.com/EngrIbrahimAdnan/TrainPowerConverterSim/assets/123921774/f1216781-6a20-408d-9786-c2ed59498aa1" />

Figure 3.5: S4 is off and D2 and D3 is active (Mitra & Chowdhuri, 2016)
</div>


## References:
1. Gou, B. et al (May 2016). “An Open-Switch Fault Diagnosis Method for Single-Phase PWM Rectifier Using a Model-Based Approach in High-Speed Railway Electrical Traction Drive System”. IEEE transactions on power electronics, 31(5), 3816-3826. https://doi.org/10.1109/TPEL.2015.2465299
1. Hart, D. (2011). “Power Electronics”. Pearson Education, Inc. 
1. McFadden, C. (Oct. 27th, 2020). Here's Why DC Is Used in Most Trains Over AC. Retrieved from: https://interestingengineering.com/innovation/heres-why-dc-is-used-in-most-trains-over-ac
1. Mitra, A., & Chowdhuri, S. (June 2016). “Analysis of single phase PWM rectifier for different applications”. Journal of The Institution of Engineers (India) Series B, 98(2), 161–169 (2017). https://doi.org/10.1007/s40031-016-0217-9
