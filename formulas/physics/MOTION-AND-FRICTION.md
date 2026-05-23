# 🚀 JEE Mains & Advanced Laws of Motion and Friction Revision Guide

This module covers the core concepts, rigorous force formulations, vector systems, and high-yield niche topics for **Newton's Laws of Motion (NLM) and Friction**, specifically optimized for JEE exam patterns.

---

## 📅 Table of Contents
1. [Core Forces & Equilibrium](#1-core-forces--equilibrium)
2. [JEE Niche: Constraint Equations (String & Wedge)](#2-jee-niche-constraint-equations-string--wedge)
3. [JEE Niche: Pseudo Forces & Non-Inertial Frames](#3-jee-niche-pseudo-forces--non-inertial-frames)
4. [JEE Niche: Variable Mass Systems & Rocket Propulsion](#4-jee-niche-variable-mass-systems--rocket-propulsion)
5. [Friction (Static, Kinetic & Core Properties)](#5-friction-static-kinetic--core-properties)
6. [JEE Niche: Stacked Block-on-Block Friction Systems](#6-jee-niche-stacked-block-on-block-friction-systems)
7. [Dynamics of Circular Motion & Road Banking](#7-dynamics-of-circular-motion--road-banking)

---

## 1. Core Forces & Equilibrium

### 🔹 Newton's Second Law (General Form)
$$\vec{F}_{\text{net}} = \frac{d\vec{p}}{dt} = \frac{d(m\vec{v})}{dt} = m\frac{d\vec{v}}{dt} + \vec{v}\frac{dm}{dt}$$
*   For **constant mass** ($dm/dt = 0$): $\vec{F}_{\text{net}} = m\vec{a}$.
*   For **variable mass**: See Section 4.

### 🔹 Key Force Types
1.  **Normal Contact Force ($N$):** Perpendicular to the common contact plane, pushing the bodies apart.
2.  **Tension ($T$):** Pulling force along a string/rope.
    *   *Ideal String:* Massless and inextensible $\implies$ Tension is uniform throughout its length.
    *   *Massive String:* Tension varies. If string of mass $M$ and length $L$ is pulled by force $F$ at one end:
        $$T(x) = F\left(1 - \frac{x}{L}\right)$$ (where $x$ is distance from the pulled end).
3.  **Spring Force ($F_s$):** Hooke's Law:
    $$F_s = -kx$$ (where $k$ is the spring stiffness, $x$ is displacement from natural length).
    *   **Spring Cut Theorem:** If a spring of constant $k$ and natural length $L$ is cut into segments of lengths $L_1, L_2, \dots$:
        $$k \cdot L = k_1 L_1 = k_2 L_2 = \text{constant}$$
    *   **Spring Combinations:**
        *   *Series:* $\frac{1}{k_{\text{eq}}} = \frac{1}{k_1} + \frac{1}{k_2} + \dots$
        *   *Parallel:* $k_{\text{eq}} = k_1 + k_2 + \dots$

> [!WARNING]  
> **Spring Cutting vs. String Cutting:**
> *   When a **string is cut**, its tension changes **instantaneously** to its new equilibrium value.
> *   When a **spring is cut/released**, the spring force **cannot change instantaneously** (except at the cut ends), as it depends on the physical displacement of the spring coils which requires time to restore.

---

## 2. JEE Niche: Constraint Equations (String & Wedge)

Constraint equations relate the velocities and accelerations of different bodies in a connected system.

### 🔹 1. String Constraint (Method of Virtual Work)
For any system of inextensible strings and massless pulleys, the total work done by all internal tension forces on the blocks must be zero:
$$\sum \vec{T}_i \cdot \vec{s}_i = 0 \implies \sum \vec{T}_i \cdot \vec{v}_i = 0 \implies \sum \vec{T}_i \cdot \vec{a}_i = 0$$

#### 💡 Step-by-Step Execution Method:
1.  Assume tension $T$ in the primary string.
2.  Mark tension vectors ($\vec{T}_i$) on all moving bodies based on pulley connections.
3.  Define acceleration vectors ($\vec{a}_i$) for each body.
4.  Write the sum of dot products and equate to zero.

*Example:*
```
       [Fixed Ceiling]
         |      |
        [O]    (O) Movable Pulley (downward acceleration a_p)
       /   \    |
     [M1]  [M2] [M3] (acceleration a_3)
```
If the tension at block 3 is $T$, and tension at block 1 & 2 is $2T$:
$$2T a_1 + 2T a_2 + T a_3 = 0 \implies 2a_1 + 2a_2 + a_3 = 0$$ (taking sign according to acceleration direction along tension).

---

### 🔹 2. Wedge Constraint (Common Normal Method)
When two rigid bodies remain in contact, the components of their velocities or accelerations along their **common normal at the point of contact must be equal**.

$$\vec{v}_A \cdot \hat{n} = \vec{v}_B \cdot \hat{n}$$

```
                | Wedge A (moves downward at v_A)
                v
               /|
             /  |
   Wedge B /____|
   (moves horizontally at v_B to the right)
```
*   Let the angle of the incline wedge be $\theta$ with the horizontal.
*   The common normal is perpendicular to the inclined face.
*   **Resulting constraint relation:**
    $$v_A = v_B \tan\theta$$

---

## 3. JEE Niche: Pseudo Forces & Non-Inertial Frames

When analyzing motion from an accelerating reference frame (Non-Inertial Frame), Newton's laws are made valid by applying a fictitious force called **Pseudo Force**.

$$\vec{F}_{\text{pseudo}} = -m\vec{a}_f$$
*   where $m$ is the mass of the observed particle, and $\vec{a}_f$ is the acceleration of the reference frame.
*   The negative sign indicates the pseudo force is directed **opposite** to the frame's acceleration.

### 📌 Class Case: Block on an Accelerating Smooth Wedge
A wedge of inclination $\theta$ is accelerated horizontally with acceleration $a_0$. A block of mass $m$ sits on the wedge.

```
            |\
            | \ [m] 
     a_0    |  \
    <-----+ |   \ 
            |____\ theta
```

*   **From Wedge Frame (Non-Inertial):**
    *   Forces acting on the block: Gravity ($mg$), Normal reaction ($N$), and Pseudo force ($ma_0$ to the right).
    *   Force balance along the incline:
        $$\sum F_{\parallel} = ma_0\cos\theta - mg\sin\theta$$
*   **Conditions:**
    1.  **Block remains stationary w.r.t wedge:**
        $$a_0\cos\theta = g\sin\theta \implies a_0 = g\tan\theta$$
    2.  **Normal Reaction ($N$) in this state:**
        $$N = mg\cos\theta + ma_0\sin\theta = mg\cos\theta + m(g\tan\theta)\sin\theta = \frac{mg}{\cos\theta}$$

---

## 4. JEE Niche: Variable Mass Systems & Rocket Propulsion

When mass enters or leaves a system at a rate $\frac{dm}{dt}$, it exerts a **Thrust Force ($\vec{F}_{\text{thrust}}$)**.

$$\vec{F}_{\text{thrust}} = \vec{v}_{\text{rel}} \frac{dm}{dt}$$
*   where $\vec{v}_{\text{rel}} = \vec{v}_{\text{mass}} - \vec{v}_{\text{system}}$ is the velocity of the escaping/entering mass **relative to the system**.

### 🔹 General Equation of Motion:
$$\vec{F}_{\text{external}} + \vec{v}_{\text{rel}}\frac{dm}{dt} = m\frac{d\vec{v}}{dt}$$

### 🔹 Rocket Propulsion Formulas
Let $m_0$ be the initial mass of the rocket, $r = -\frac{dm}{dt}$ be the constant rate of fuel combustion, and $u$ be the exhaust speed of gases relative to the rocket ($v_{\text{rel}} = -u$):

1.  **Thrust Force:**
    $$F_{\text{thrust}} = u \left(-\frac{dm}{dt}\right)$$
2.  **Velocity at time $t$ under gravity ($g$ constant):**
    $$v(t) = v_0 - gt + u \ln\left(\frac{m_0}{m(t)}\right)$$
3.  **Velocity in gravity-free space ($g = 0$):**
    $$v(t) = v_0 + u \ln\left(\frac{m_0}{m(t)}\right)$$

---

## 5. Friction (Static, Kinetic & Core Properties)

Friction is an electromagnetic contact force that opposes the relative sliding motion (or tendency of motion) between two surfaces.

```
   Friction (f)
       ^
       |                / (Static: f = F_applied)
 Limiting -> *________/
  (f_L)  |   |
         |   |_______ (Kinetic: f_k = const)
         |   |
         +---+------------------> Applied Force (F)
```

### 🔹 Fundamental Equations
*   **Static Friction ($f_s$):** Self-adjusting force. It balances the driving force up to a maximum limiting value:
    $$0 \le f_s \le f_L = \mu_s N$$
*   **Kinetic Friction ($f_k$):** Active during relative sliding. It is constant and independent of the speed of sliding:
    $$f_k = \mu_k N$$
    *(Note: Generally, $\mu_k \le \mu_s$, which is why the graph drops slightly after limiting friction is reached).*

### 🔹 Important Angles
*   **Angle of Friction ($\lambda$):** The angle that the resultant of the normal force and limiting friction makes with the normal:
    $$\tan\lambda = \frac{f_L}{N} = \mu_s$$
*   **Angle of Repose ($\alpha$):** The maximum angle of inclination of a rough plane at which a block placed on it remains at rest:
    $$\tan\alpha = \mu_s$$
    *   If $\theta \le \alpha \implies$ Block remains stationary ($f_s = mg\sin\theta$).
    *   If $\theta > \alpha \implies$ Block slides down with acceleration $a = g(\sin\theta - \mu_k\cos\theta)$.

---

### 🔹 Pulling vs. Pushing on a Rough Surface
For a block of mass $m$ on a surface with friction coefficient $\mu$:

| Vector Action | Pulling at optimal angle $\theta$ | Pushing at optimal angle $\theta$ |
| :--- | :--- | :--- |
| **Normal Force** | $N = mg - F\sin\theta$ (Reduced normal force) | $N = mg + F\sin\theta$ (Increased normal force) |
| **Optimal Angle** | $\theta = \tan^{-1}(\mu)$ | $\theta = \tan^{-1}(\mu)$ |
| **Minimum Force Required** | $$F_{\text{pull, min}} = \frac{\mu mg}{\sqrt{1 + \mu^2}}$$ | $$F_{\text{push, min}} = \frac{\mu mg}{\sqrt{1 - \mu^2}}$$ |

> [!TIP]  
> Since the denominator for pushing is $\sqrt{1 - \mu^2}$ (which is smaller than $\sqrt{1 + \mu^2}$), **$F_{\text{pull, min}} < F_{\text{push, min}}$**. Thus, **pulling is always easier than pushing**. If $\mu \ge 1$, pushing the block at this angle becomes theoretically impossible (forces lock up)!

---

## 6. JEE Niche: Stacked Block-on-Block Friction Systems

Systems with multiple blocks stacked together are standard JEE high-scoring questions.

```
       +-----------+
       |  Block A  |  (mass m_A, friction coefficient \mu_1 with B)
       +-----------+
       |  Block B  |  (mass m_B, friction coefficient \mu_2 with ground)
  ====+=============+=== [Rough Ground]
```

### 🛠️ Systematic Solving Algorithm (Two-Block System)
Let force $F$ be applied on one of the blocks (e.g., Block A). 

1.  **Identify Limiting Friction Values:**
    *   $f_{L1} = \mu_1 m_A g$ (limiting friction between A and B).
    *   $f_{L2} = \mu_2 (m_A + m_B) g$ (limiting friction between B and ground).
2.  **Assume "No Relative Sliding" (Common Acceleration):**
    Assume both blocks move together as a single composite system with common acceleration $a_c$:
    $$a_c = \frac{F - f_{\text{ground}}}{m_A + m_B}$$
    *(Note: If $f_{\text{ground}} = f_{L2}$ is greater than $F$, the whole system remains at rest, $a_c = 0$).*
3.  **Draw Free Body Diagram (FBD) of the *Non-Driven* Block:**
    Find the friction $f_{\text{req}}$ required to accelerate this non-driven block with acceleration $a_c$.
    *   If force $F$ is on A, then friction $f$ accelerates B:
        $$f_{\text{req}} - f_{\text{ground}} = m_B a_c$$
4.  **Perform Validity Check:**
    *   **Case A:** If $f_{\text{req}} \le f_{L1}$, your assumption was **correct**. Both blocks move together with acceleration $a_A = a_B = a_c$, and the static friction between them is $f_s = f_{\text{req}}$.
    *   **Case B:** If $f_{\text{req}} > f_{L1}$, your assumption was **incorrect**. Relative sliding occurs.
5.  **Calculate Individual Accelerations (If Sliding Occurs):**
    Apply kinetic friction $f_k = \mu_{k1} m_A g$ between the blocks, and solve for separate accelerations:
    $$a_A = \frac{F - f_k}{m_A}$$
    $$a_B = \frac{f_k - f_{\text{ground}}}{m_B}$$

---

## 7. Dynamics of Circular Motion & Road Banking

For a particle of mass $m$ to move in a circular path of radius $R$ at speed $v$, a net **Centripetal Force** is required:
$$F_c = \frac{m v^2}{R} = m \omega^2 R$$

### 🔹 1. Turning on a Flat (Unbanked) Rough Road
Friction provides the necessary centripetal force:
$$f_s = \frac{m v^2}{R} \le \mu_s mg \implies v_{\text{max}} = \sqrt{\mu_s g R}$$

### 🔹 2. Turning on a Banked Smooth Road ($\mu = 0$)
The normal force component provides the centripetal force:
$$N\sin\theta = \frac{mv^2}{R}, \quad N\cos\theta = mg \implies v_0 = \sqrt{g R \tan\theta}$$
*   where $v_0$ is the **optimum speed** (no wear and tear on tires).

---

### 🔹 3. Turning on a Banked Rough Road ($\mu \ne 0$)
When both banking ($\theta$) and friction ($\mu$) are present, there is a range of safe velocities:

```
            Normal (N)
              ^    / Friction (f) (sliding down tendency at max speed)
              |  /
              |/  theta
              +---------> Centripetal direction
             / \
            /   \
           /_____\ theta
```

1.  **Maximum Safe Speed ($v_{\text{max}}$):** (Tendency to slide up the incline, friction acts down the incline)
    $$v_{\text{max}} = \sqrt{g R \left( \frac{\tan\theta + \mu_s}{1 - \mu_s\tan\theta} \right)}$$
2.  **Minimum Safe Speed ($v_{\text{min}}$):** (Tendency to slip down, friction acts up the incline)
    $$v_{\text{min}} = \sqrt{g R \left( \frac{\tan\theta - \mu_s}{1 + \mu_s\tan\theta} \right)}$$
    *(Note: If $\tan\theta \le \mu_s$, then $v_{\text{min}} = 0$, meaning the vehicle can park stationary on the bank without sliding down).*
