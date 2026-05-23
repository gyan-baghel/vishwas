# 🚀 JEE Mains & Advanced Work, Power and Energy Revision Guide

This guide compiles all core equations, mathematical derivations, force-energy transformations, and high-yield niche topics for **Work, Power, and Energy (WPE)**, specifically structured for competitive examinations.

---

## 📅 Table of Contents
1. [Work Done by Forces (Constant & Variable)](#1-work-done-by-forces-constant--variable)
2. [Kinetic Energy & Work-Energy Theorem (WET)](#2-kinetic-energy--work-energy-theorem-wet)
3. [Potential Energy & Conservative Fields](#3-potential-energy--conservative-fields)
4. [JEE Niche: Equilibrium States & $U(x)$ Curve Analysis](#4-jee-niche-equilibrium-states--ux-curve-analysis)
5. [Power (Average, Instantaneous & Constant Power Dynamics)](#5-power-average-instantaneous--constant-power-dynamics)
6. [JEE Niche: Vertical Circular Motion (String & Rod Systems)](#6-jee-niche-vertical-circular-motion-string--rod-systems)
7. [JEE Niche: Motion on the Outside/Inside of a Smooth Sphere](#7-jee-niche-motion-on-the-outsideinside-of-a-smooth-sphere)

---

## 1. Work Done by Forces (Constant & Variable)

Work is the line integral of force over displacement. It is a scalar quantity representing energy transfer.

### 🔹 1. Work Done by a Constant Force ($\vec{F}$)
$$W = \vec{F} \cdot \vec{d} = F d \cos\theta$$
*   where $\vec{d}$ is the displacement of the point of application of the force, and $\theta$ is the angle between $\vec{F}$ and $\vec{d}$.

### 🔹 2. Work Done by a Variable Force
If the force varies with position $\vec{r} = x\hat{i} + y\hat{j} + z\hat{k}$:
$$W = \int_{\vec{r}_i}^{\vec{r}_f} \vec{F} \cdot d\vec{r} = \int_{x_i}^{x_f} F_x \, dx + \int_{y_i}^{y_f} F_y \, dy + \int_{z_i}^{z_f} F_z \, dz$$

> [!TIP]  
> **Force-Displacement Graphs ($F-x$):** The area under the $F_x$ vs. $x$ graph, taking sign into account, equals the work done:
> $$W = \int F_x \, dx = \text{Area under the curve}$$

### 🔹 3. Work Done by standard Conservative Forces
1.  **Gravity ($W_g$):** Path independent. Depends only on change in vertical height ($\Delta h$).
    $$W_g = \mp mg \Delta h \quad (\text{$-$ for upward motion, $+$ for downward motion})$$
2.  **Ideal Spring ($W_s$):** Hooke's Law force $F_s = -kx$.
    $$W_s = \int_{x_i}^{x_f} (-kx) \, dx = \frac{1}{2}k(x_i^2 - x_f^2)$$
    *   *Note:* The work done **on the spring** by an external agent is the negative of this: $W_{\text{ext}} = \frac{1}{2}k(x_f^2 - x_i^2)$.

---

## 2. Kinetic Energy & Work-Energy Theorem (WET)

### 🔹 Kinetic Energy ($K$)
$$K = \frac{1}{2}mv^2 = \frac{\vec{p} \cdot \vec{p}}{2m} = \frac{p^2}{2m}$$
*   where $\vec{p} = m\vec{v}$ is the linear momentum vector.
*   **Error / Percentage Change Trick:** If momentum $p$ increases by a small percentage $x\%$ ($x < 10\%$):
    $$\frac{\Delta K}{K} \approx 2 \frac{\Delta p}{p}$$

### 🔹 The Work-Energy Theorem (General)
The net work done by **all active forces** on a particle equals the change in its kinetic energy.
$$W_{\text{net}} = \Delta K = K_f - K_i$$
$$W_{\text{conservative}} + W_{\text{non-conservative}} + W_{\text{external}} + W_{\text{pseudo}} = \Delta K$$

> [!IMPORTANT]  
> The Work-Energy Theorem is valid in both **Inertial and Non-Inertial frames**. When writing it in a non-inertial frame, you must explicitly include the work done by the pseudo force ($W_{\text{pseudo}}$).

---

## 3. Potential Energy & Conservative Fields

Potential Energy ($U$) is defined **only for conservative forces**. 

$$\Delta U = U_f - U_i = -W_{\text{conservative}} = -\int_{\vec{r}_i}^{\vec{r}_f} \vec{F}_c \cdot d\vec{r}$$

### 🔹 Conservative Force as the Gradient of Potential Energy
If the potential energy function $U(x, y, z)$ is known, the conservative force vector is given by the negative gradient:
$$\vec{F} = -\nabla U = -\left( \frac{\partial U}{\partial x}\hat{i} + \frac{\partial U}{\partial y}\hat{j} + \frac{\partial U}{\partial z}\hat{k} \right)$$
*   where $\frac{\partial}{\partial x}$ denotes partial differentiation w.r.t $x$ (treating $y$ and $z$ as constants).

### 🔹 Conservation of Mechanical Energy
If only conservative forces perform work in a system ($W_{\text{nc}} = 0$ and $W_{\text{ext}} = 0$):
$$K_i + U_i = K_f + U_f \implies E_{\text{mechanical}} = \text{constant}$$

---

## 4. JEE Niche: Equilibrium States & $U(x)$ Curve Analysis

For a particle moving in a one-dimensional potential field $U(x)$, the force is $F(x) = -\frac{dU}{dx}$.

```
   Potential Energy U(x)
       ^
       |       * Unstable (Max U)
       |      / \
       |     /   \       * Neutral (Constant U)
       |    /     \_____/______
       |   /
       |  * Stable (Min U)
       +------------------------------> Position (x)
```

### 🔹 1. Mathematical Classification of Equilibrium ($F = 0$)
Equilibrium occurs when the net force on the particle is zero:
$$\frac{dU}{dx} = 0$$

| Equilibrium Type | Physical Behavior | Mathematical Criteria |
| :--- | :--- | :--- |
| **Stable Equilibrium** | Returns to original position if nudged slightly (undergoes SHM). | $$\frac{dU}{dx} = 0 \quad \text{and} \quad \frac{d^2U}{dx^2} > 0$$ (Local Minimum of $U$) |
| **Unstable Equilibrium** | Continues to accelerate away if nudged slightly. | $$\frac{dU}{dx} = 0 \quad \text{and} \quad \frac{d^2U}{dx^2} < 0$$ (Local Maximum of $U$) |
| **Neutral Equilibrium** | Remains at the new position if nudged slightly. | $$\frac{dU}{dx} = 0 \quad \text{and} \quad \frac{d^2U}{dx^2} = 0$$ (Constant $U$ region) |

### 🔹 2. High-Yield Insights for Potential Curves
*   **Maximum Velocity ($v_{\text{max}}$):** Since mechanical energy $E = K + U$ is conserved, Kinetic Energy is maximized where Potential Energy is minimized:
    $$K_{\text{max}} = E - U_{\text{min}} \implies v_{\text{max}} = \sqrt{\frac{2(E - U_{\text{min}})}{m}}$$
*   **Bound State / Turning Points:** The particle is restricted to regions where $U(x) \le E$. The points where $U(x) = E$ are called **turning points** (where $K = 0$, meaning the particle instantaneously stops and reverses direction).

---

## 5. Power (Average, Instantaneous & Constant Power Dynamics)

Power is the rate at which work is done (or energy is transferred).

### 🔹 Fundamental Formulations
*   **Average Power ($P_{\text{avg}}$):**
    $$P_{\text{avg}} = \frac{W}{\Delta t}$$
*   **Instantaneous Power ($P$):**
    $$P = \frac{dW}{dt} = \vec{F} \cdot \vec{v} = F v \cos\phi$$
    where $\phi$ is the angle between the velocity vector and force vector.

### 🔹 Constant Power Dynamics (Highly Tested JEE Niche)
Suppose a machine delivers constant power $P$ to a body of mass $m$ starting from rest ($u=0$ at $t=0$).

1.  **Velocity as a function of time ($v-t$):**
    $$P = F v = \left(m \frac{dv}{dt}\right) v \implies \int_0^v v \, dv = \int_0^t \frac{P}{m} \, dt \implies v(t) = \sqrt{\frac{2P}{m}} t^{1/2}$$
    $$\text{Hence: } v \propto t^{1/2}$$
2.  **Displacement as a function of time ($s-t$):**
    $$s(t) = \int_0^t v(t) \, dt = \int_0^t \sqrt{\frac{2P}{m}} t^{1/2} \, dt = \frac{2}{3} \sqrt{\frac{2P}{m}} t^{3/2}$$
    $$\text{Hence: } s \propto t^{3/2}$$
3.  **Acceleration as a function of time ($a-t$):**
    $$a(t) = \frac{dv}{dt} = \frac{1}{2} \sqrt{\frac{2P}{m}} t^{-1/2}$$
    $$\text{Hence: } a \propto t^{-1/2}$$

---

## 6. JEE Niche: Vertical Circular Motion (String & Rod Systems)

### 🔹 1. Light String & Mass System
A particle of mass $m$ is tied to an inextensible massless string of length $R$ and projected horizontally with velocity $u$ from the lowest point. Let $\theta$ be the angle of the string with the downward vertical.

```
                  * Highest Point (theta = 180 deg)
                /   \
              /       \
             |         |
             |    o    | (Pivot)
             \    |   /
              \   | /  theta
                \ * (Mass m, velocity v, Tension T)
                  * Lowest Point (theta = 0 deg, speed u)
```

*   **Velocity at angle $\theta$:** (From conservation of mechanical energy)
    $$v^2 = u^2 - 2gR(1 - \cos\theta)$$
*   **Tension at angle $\theta$:** (Centripetal force equation: $T - mg\cos\theta = \frac{mv^2}{R}$)
    $$T = \frac{m}{R}\left[ u^2 - gR(2 - 3\cos\theta) \right]$$

#### 📌 Critical Dynamic Zones:

```
                      Tension (T) & Velocity (v) State Map
       
                        [Highest Point: \theta = 180°]
                                    |
            Zone III:               |             Zone III:
            T becomes 0 first       |             T becomes 0 first
            (String slackens,       |             (String slackens,
             projectile motion)     |              projectile motion)
                                    |
      [\theta = 90°]----------------+----------------[\theta = 90°]
                                    |
            Zone I:                 |             Zone I:
            Oscillation             |             Oscillation
            (v becomes 0 first)     |             (v becomes 0 first)
                                    |
                        [Lowest Point: \theta = 0°]
```

1.  **Zone I: Oscillation ($u \le \sqrt{2gR}$)**
    *   Velocity becomes zero in the lower half ($\theta \le 90^\circ$) while tension remains non-zero. The particle oscillates as a simple pendulum.
    *   Maximum angle of oscillation ($\theta_{\text{max}}$):
        $$\cos\theta_{\text{max}} = 1 - \frac{u^2}{2gR}$$
2.  **Zone II: Loop Completion ($u \ge \sqrt{5gR}$)**
    *   The particle successfully completes the entire vertical loop without slackening.
    *   Tension at the highest point: $T_{\text{top}} = \frac{m(u^2 - 5gR)}{R} \ge 0$.
    *   Velocity at the highest point: $v_{\text{top}} \ge \sqrt{gR}$.
    *   Difference in tensions at lowest and highest points:
        $$T_{\text{lowest}} - T_{\text{highest}} = 6mg \quad (\text{independent of } u!)$$
3.  **Zone III: Slackening and Projectile Motion ($\sqrt{2gR} < u < \sqrt{5gR}$)**
    *   Tension becomes zero in the upper half ($90^\circ < \theta < 180^\circ$) while velocity is still non-zero ($v \ne 0$). The string slackens.
    *   **Angle of Slackening ($\theta_0$):**
        $$\cos\theta_0 = \frac{2gR - u^2}{3gR}$$
    *   *Path after slackening:* The particle leaves the circular path and acts as a **free projectile** under gravity with initial velocity $v_0 = \sqrt{u^2 - 2gR(1 - \cos\theta_0)}$ at angle $\theta_0$ to the horizontal, until the string becomes taut again.

---

### 🔹 2. Light Rigid Rod & Mass System
Because a rigid rod can sustain compressive forces, **tension can never go to zero (no slackening)**. The particle will complete the circle as long as its velocity at the highest point is strictly greater than zero ($v_{\text{top}} \ge 0$).

*   **Condition to complete the loop:**
    $$u \ge \sqrt{4gR} = 2\sqrt{gR}$$
    *(Compare this to the string requirement of $\sqrt{5gR}$).*

---

## 7. JEE Niche: Motion on the Outside/Inside of a Smooth Sphere

### 🔹 1. Sliding on the Outside of a Smooth Sphere
A particle of mass $m$ is placed at the top of a smooth fixed sphere of radius $R$ and given an infinitesimal nudge ($u \approx 0$).

```
                * Particle leaves surface (Normal N = 0)
              /   \
            /  \   \  theta
           |    \   |
           |      o | (Center of sphere)
```

*   **Velocity at angle $\theta$ from the vertical:**
    $$v^2 = 2gR(1 - \cos\theta)$$
*   **Normal force at angle $\theta$:**
    $$mg\cos\theta - N = \frac{mv^2}{R} \implies N = mg(3\cos\theta - 2)$$
*   **Condition for leaving the surface ($N = 0$):**
    $$3\cos\theta - 2 = 0 \implies \cos\theta = \frac{2}{3}$$
    *   **Vertical height from the center when it leaves:** $h = R\cos\theta = \frac{2}{3}R$.
    *   **Speed when leaving:** $v = \sqrt{\frac{2}{3}gR}$.

---

### 🔹 2. Loop the Loop (Inside a Hollow Sphere)
A block is released from rest at height $H$ on a smooth track that leads into a vertical loop of radius $R$.

```
     \  [m] (Released from height H)
      \
       \       _ (Vertical loop of radius R)
        \    /   \
_________\ (O)___/
```

*   **To complete the loop:** The speed at the lowest point of the loop must be at least $\sqrt{5gR}$.
*   **Required Release Height ($H$):**
    $$mgH \ge \frac{1}{2}m(\sqrt{5gR})^2 \implies H \ge \frac{5}{2}R$$
