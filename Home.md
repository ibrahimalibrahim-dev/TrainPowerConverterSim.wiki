### Current Equations

$$ \hat{i}_{NT1} $$ 

$$ = \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

î_{NT1} = (S₁ S₂ U_dc) / R_N * (1 - e^(-R_N / L_N * t))


$$
\hat{i}_{NT1} = \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$


$\hat{i}_{NT_1} $
 $= \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)$

$$
\hat{i}_{NT_2} = -\frac{S_2 (S_1 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_3} = -\frac{S_3 S_4 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_4} = \frac{S_4 (S_3 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

### Delta Conditions

$$
\delta = 1 \iff \dot{i}_{N} > 0
$$

$$
\delta = 0 \iff \dot{i}_{N} < 0
$$

### Maximum Current

$$
\left[\hat{i}_{NT_n}\right]_{\text{max}} = \frac{U_{dc}}{R_N}
$$



## Current Equations

$$
\hat{i}_{NT_1} = \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_2} = -\frac{S_2 (S_1 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_3} = -\frac{S_3 S_4 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

$$
\hat{i}_{NT_4} = \frac{S_4 (S_3 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right)
$$

## Delta Conditions

$$
\delta = 1 \iff \dot{i}_{N} > 0
$$

$$
\delta = 0 \iff \dot{i}_{N} < 0
$$

## Maximum Current

$$
\left[\hat{i}_{NT_n}\right]_{\text{max}} = \frac{U_{dc}}{R_N}
$$









## Equations

### State Equations
$$ S_A = \begin{cases} 
1 & \text{when } D_1 \text{ or } T_1 \text{ is On} \\
0 & \text{when } D_2 \text{ or } T_2 \text{ is On} 
\end{cases} $$

$$ S_B = \begin{cases} 
1 & \text{when } D_3 \text{ or } T_3 \text{ is On} \\
0 & \text{when } D_4 \text{ or } T_4 \text{ is On} 
\end{cases} $$

### Current Equations

$$ \hat{i}_{NT_1} = \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

$$ \hat{i}_{NT_2} = -\frac{S_2 (S_1 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

$$ \hat{i}_{NT_3} = -\frac{S_3 S_4 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

$$ \hat{i}_{NT_4} = \frac{S_4 (S_3 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$




$$\hat{i}_{NT_1} = \frac{S_1 S_2 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) 
$$

$$ \hat{i}_{NT_2} = -\frac{S_2 (S_1 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

$$ \hat{i}_{NT_3} = -\frac{S_3 S_4 U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

$$ \hat{i}_{NT_4} = \frac{S_4 (S_3 + \delta) U_{dc}}{R_N} \left(1 - e^{-\frac{R_N}{L_N}t}\right) $$

### Delta Conditions
$$ \delta = 1 \iff \dot{i}_{N} > 0 $$

$$ \delta = 0 \iff \dot{i}_{N} < 0 $$

### Maximum Current
$$ \left[\hat{i}_{NT_n}\right]_{\text{max}} = \frac{U_{dc}}{R_N} $$

$$ \left[\hat{i}_{NT_n}\right]_{\text{max}} = \frac{U_{dc}}{R_N} $$


### Voltage Equations
$$ V_S = j \omega L_S I_{S_1} + V_{C_1} $$

$$ V_C = m_a V_{DC} $$

$$ V_S = L_S \frac{di_S}{dt} + V_C $$

$$ V_S = L_S \frac{di_S}{dt} = L_S \frac{I_2 - I_1}{T_{on}} $$

### Current Differences
$$ I_2 - I_1 = \frac{V_S T_{on}}{L_S} $$

### Voltage Equations with DC
$$ V_S = L_S \frac{di_S}{dt} + V_{DC} $$

$$ V_S - V_{DC} = L_S \frac{di_S}{dt} $$

$$ V_S - V_{DC} = L_S \frac{I_1 - I_2}{T_{off}} $$

$$ I_2 - I_1 = \frac{V_{DC} - V_S}{L_S} T_{off} $$

### Switching Conditions
$$ I_2 - I_1 = \frac{V_{DC} - V_S}{L_S} T_{off} \quad \text{(when } S_2 \text{ is off)} $$

$$ I_2 - I_1 = \frac{V_S T_{on}}{L_S} \quad \text{(when } S_1 \text{ is on)} $$

### Time Periods

$$ (V_{DC} - V_S) T_{off} = V_S T_{on} $$

$$ V_S (T_{on} + T_{off}) = V_{DC} T_{off} \implies V_S T = V_{DC} T_{off} $$

### Voltage Ratio
$$ V_S \left(\frac{T_{off}}{T}\right)^{-1} = V_{DC} \implies V_S (1 - D)^{-1} = V_{DC} $$

### Power Factor
$$ \frac{V_S}{1 - D} = V_{DC} $$

$$ \text{pf} = \frac{P}{S} = \frac{P}{V_{RMS} I_{RMS}} $$
