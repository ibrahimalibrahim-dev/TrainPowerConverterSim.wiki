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

