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

### First Paper:

The rectifier is exploited to govern both the active and reactive power flowing through grid to establish a unity power factor activity in addition to regulating the dc-link Voltage $U_{dc}$. Figure 2.1 displays the grid voltage $U_N$  and catenary current $i_N$. RN and $L_N$ are the traction winding leakage resistance and inductance, respectively. Uab is the rectifier’s input voltage where $C_2$ and $L_2$ are the series resonant circuit capacitance and inductance, respectively. The dc-link capacitance is $C_d$.

 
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

* **Command signals 1010:** Beginning with left circuit in figure 2.1.1, the circuit shows the topology for command signals 1010, with respect to s1 - s4, when switch T1 is operating in an optimal condition. The command signals enable switches T1 and T3 while disabling T2 and T4. Particularly, iN can only leave from point b through D3. Similarly, iN can reach point a by either bypassing  T2 or D2. 
Returning to the analysis, when T1 is functioning accordingly, the negative current begins from the source, goes through D3, and returns to the source by flowing through both T1 and the traction winding leakage components, RN and LN. This results in the grid voltage UN charging the inductor, easing the process of energy storage. This entails an amplitude increase of the catenary current, leading to the energy in the dc-link capacitor to be released to the load. Therefore, the voltage across the dc-link reduces.
Revisiting figure 2.1.1, the right-sided circuit showcases the current when T1 is faulty. Since the IGBT is open circuited, the current cannot pass through T1 after flowing through D3. Instead, iN can only complete the loop by flowing through the dc-link capacitor and through D2 to return to the source. 
The reasoning behind it lies with command signal itself. Examining the command signal 1010, the combination of having a HIGH command signal to T1 while simulatively T1 being faulty allows the energy stored in the inductor to be released. Since the inductor current cannot rapidly change, it must flow through D2 after D3.
In this case, the dc-link capacitor is charged by both the inductor and grid voltage, concurrently. This results in the catenary current to decline in amplitude and the dc-link voltage Udc to rise. Since the amplitude of the catenary current is reducing, the amplitude increase of the dc-link is limited. That limitation is based entirely on the load. Coincidentally, the same analysis for command signals 1000 can be drawn from the analysis of command signals 1010. Since T3 is unused in both conditions of T1, the same conclusion reached when the command is 1010 is the conclusion when it is 1000.


