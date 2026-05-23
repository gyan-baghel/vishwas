# 🚀 Ultimate JEE Mains Kinematics Formula Sheet & Concept Guide

Welcome to the comprehensive, exam-oriented study guide for **Kinematics**, specifically tailored for **JEE Mains & Advanced**. This document covers fundamental definitions, core equations, vector formulations, graphical analysis, and high-yield, niche topics that are frequently asked in the exam.

---

## 📅 Table of Contents
1. [Fundamental Parameters & Vector Definitions](#1-fundamental-parameters--vector-definitions)
2. [Motion in One Dimension (1D Motion)](#2-motion-in-one-dimension-1d-motion)
3. [Graphical Analysis & Transformations](#3-graphical-analysis--transformations)
4. [Motion in Two Dimensions (2D Motion)](#4-motion-in-two-dimensions-2d-motion)
5. [JEE Mains Niche: Projectile on an Inclined Plane](#5-jee-mains-niche-projectile-on-an-inclined-plane)
6. [Relative Motion in 1D & 2D](#6-relative-motion-in-1d--2d)
7. [JEE Mains Niche: Classic 2D Relative Motion Problems](#7-jee-mains-niche-classic-2d-relative-motion-problems)
8. [Circular Motion Kinematics](#8-circular-motion-kinematics)

---

## 1. Fundamental Parameters & Vector Definitions

### 🔹 Position, Displacement, and Distance
*   **Position Vector ($\vec{r}$):** Specifies the location of a particle relative to an origin.
    $$\vec{r} = x\hat{i} + y\hat{j} + z\hat{k}$$
*   **Displacement ($\Delta\vec{r}$):** Change in position vector. It is a path-independent vector.
    $$\Delta\vec{r} = \vec{r}_f - \vec{r}_i = (x_f - x_i)\hat{i} + (y_f - y_i)\hat{j} + (z_f - z_i)\hat{k}$$
*   **Distance ($s$):** Actual path length traversed by the particle. It is a scalar, path-dependent quantity.
    $$\text{Distance } s = \int |d\vec{r}| = \int \sqrt{dx^2 + dy^2 + dz^2} \ge |\Delta\vec{r}|$$
    > [!IMPORTANT]  
    > $\text{Distance} \ge |\text{Displacement}|$. The equality holds if and only if the particle moves in a straight line without reversing its direction of motion.

### 🔹 Velocity (Average and Instantaneous)
*   **Average Velocity ($\vec{v}_{\text{avg}}$):** Total displacement divided by total time.
    $$\vec{v}_{\text{avg}} = \frac{\Delta\vec{r}}{\Delta t} = \frac{\vec{r}_f - \vec{r}_i}{t_f - t_i}$$
*   **Average Speed ($v_{\text{avg}}$):** Total path length (distance) divided by total time.
    $$v_{\text{avg}} = \frac{\text{Total Distance}}{\text{Total Time}} = \frac{s}{\Delta t}$$
*   **Instantaneous Velocity ($\vec{v}$):** Rate of change of position at a specific instant.
    $$\vec{v} = \frac{d\vec{r}}{dt} = \frac{dx}{dt}\hat{i} + \frac{dy}{dt}\hat{j} + \frac{dz}{dt}\hat{k}$$
*   **Instantaneous Speed ($v$):** Magnitude of instantaneous velocity.
    $$v = |\vec{v}| = \left|\frac{d\vec{r}}{dt}\right| = \sqrt{\left(\frac{dx}{dt}\right)^2 + \left(\frac{dy}{dt}\right)^2 + \left(\frac{dz}{dt}\right)^2}$$

### 🔹 Acceleration (Average and Instantaneous)
*   **Average Acceleration ($\vec{a}_{\text{avg}}$):** Total change in velocity divided by total time.
    $$\vec{a}_{\text{avg}} = \frac{\Delta\vec{v}}{\Delta t} = \frac{\vec{v}_f - \vec{v}_i}{t_f - t_i}$$
*   **Instantaneous Acceleration ($\vec{a}$):** Rate of change of velocity at a specific instant.
    $$\vec{a} = \frac{d\vec{v}}{dt} = \frac{d^2\vec{r}}{dt^2}$$
*   **Calculus Tricks for 1D Variable Acceleration:**
    $$a = \frac{dv}{dt} = v\frac{dv}{dx} = \frac{d^2x}{dt^2}$$

### 🔹 Tangential and Normal Components of Acceleration
When a particle moves along a curved path, its acceleration vector can be broken into two mutually perpendicular components:
$$\vec{a} = \vec{a}_t + \vec{a}_n$$
*   **Tangential Acceleration ($a_t$):** Responsible for changing the *speed* of the particle. It is directed along the tangent.
    $$a_t = \frac{d|\vec{v}|}{dt} = \frac{dv}{dt} = \frac{\vec{v} \cdot \vec{a}}{v}$$
*   **Normal (Centripetal) Acceleration ($a_n$ or $a_c$):** Responsible for changing the *direction* of the velocity vector. It is directed towards the center of curvature.
    $$a_n = \frac{v^2}{\rho} = \sqrt{|\vec{a}|^2 - a_t^2}$$
    where $\rho$ is the **Radius of Curvature** of the path.

---

## 2. Motion in One Dimension (1D Motion)

### 🔹 Equations of Motion under Constant Acceleration ($a = \text{const}$)
1.  $$v = u + at$$
2.  $$s = ut + \frac{1}{2}at^2$$
3.  $$v^2 = u^2 + 2as$$
4.  $$s = \left(\frac{u + v}{2}\right)t$$
5.  **Displacement in the $n^{\text{th}}$ second ($S_n$):**
    $$S_n = u + \frac{a}{2}(2n - 1)$$

> [!TIP]  
> **Galileo's Law of Odd Numbers:** For a body starting from rest ($u = 0$) under constant acceleration, the distances traversed in successive equal intervals of time (e.g. $1\text{s}, 1\text{s}, 1\text{s}, \dots$) are in the ratio:
> $$1 : 3 : 5 : 7 : 9 \dots$$

### 🔹 Motion under Gravity (Vertically Upward/Downward, $g \approx 9.8\text{ m/s}^2$ or $10\text{ m/s}^2$)
Assuming upward direction as positive ($+y$) and downward acceleration due to gravity as negative ($-g$):

| Physical Parameter | Body Thrown Vertically Upward (with speed $u$) | Body Dropped Vertically Downward ($u=0$) |
| :--- | :--- | :--- |
| **Velocity at time $t$** | $v = u - gt$ | $v = -gt$ |
| **Height/Displacement at time $t$** | $h = ut - \frac{1}{2}gt^2$ | $h = -\frac{1}{2}gt^2$ |
| **Velocity-Height Relation** | $v^2 = u^2 - 2gh$ | $v^2 = 2g|h|$ |
| **Maximum Height Achieved ($H_{\text{max}}$)** | $$H_{\text{max}} = \frac{u^2}{2g}$$ | N/A |
| **Time to reach Max Height ($t_{\text{up}}$)** | $$t_{\text{up}} = \frac{u}{g}$$ | N/A |
| **Total Time of Flight ($T$)** | $$T = \frac{2u}{g}$$ (if returning to same level) | $$t_{\text{fall}} = \sqrt{\frac{2H}{g}}$$ (to fall height $H$) |
| **Symmetry Principle** | $t_{\text{ascent}} = t_{\text{descent}}$ and $|v_{\text{landing}}| = u$ | Speed of striking ground: $v = \sqrt{2gH}$ |

> [!NOTE]  
> **Balloon/Platform Dropping Problems:** When a packet is released from a balloon rising upwards with velocity $v_b$ at a height $H$, the packet inherits the balloon's velocity as its initial velocity:
> $$\vec{u}_{\text{packet}} = +v_b\hat{j}$$
> Then apply: $-H = v_b t - \frac{1}{2}g t^2$ to find the time $t$ it takes to strike the ground.

---

## 3. Graphical Analysis & Transformations

Graphs are highly tested in JEE Mains. Understanding slopes and areas is critical:

| Graph Type | Slope of tangent ($\frac{dy}{dx}$) represents | Area under curve ($\int y \, dx$) represents |
| :--- | :--- | :--- |
| **Position-Time ($x-t$)** | Velocity ($v = \frac{dx}{dt}$) | No standard physical quantity |
| **Velocity-Time ($v-t$)** | Acceleration ($a = \frac{dv}{dt}$) | Displacement ($\int v \, dt = \Delta x$) (Note: Area magnitude sum is distance) |
| **Acceleration-Time ($a-t$)** | Jerk ($\frac{da}{dt}$) | Change in velocity ($\int a \, dt = v_f - v_i$) |
| **Acceleration-Position ($a-x$)** | No standard physical quantity | $\int a \, dx = \frac{v_f^2 - v_i^2}{2}$ (Half of change in speed squared) |
| **Velocity-Position ($v-x$)** | $\frac{dv}{dx}$ | No standard physical quantity (Note: $a = v \frac{dv}{dx}$) |

### 📈 Important Graph Conversions & Characteristics
1.  **Parabolic $x-t$ Graph:** Indicates uniform acceleration ($a = \text{constant}$).
    *   Concave upwards ($\cup$) $\implies a > 0$
    *   Concave downwards ($\cap$) $\implies a < 0$
2.  **$v^2 - x$ Graph:**
    *   From $v^2 = u^2 + 2ax$, if $a$ is constant, the graph of $v^2$ versus $x$ is a straight line.
    *   $\text{Slope} = 2a$
    *   $\text{Intercept on y-axis} = u^2$
3.  **Non-Differentiability / Sharp Turns:**
    *   A sharp corner in $x-t$ graph implies an instantaneous change in velocity, meaning infinite acceleration (physically impossible but theoretically representative of impulsive forces).
    *   A vertical tangent in $x-t$ or $v-t$ graph implies infinite velocity or infinite acceleration respectively.

---

## 4. Motion in Two Dimensions (2D Motion)

### 🔹 Principle of Physical Independence of Perpendicular Motions
2D motion can be analyzed as two independent, mutually perpendicular 1D motions occurring simultaneously along the $x$ and $y$ axes.

### 🔹 Ground-to-Ground Projectile Motion
A particle projected from the ground ($y=0$) with an initial velocity $\vec{u} = u\cos\theta\hat{i} + u\sin\theta\hat{j}$ at an angle $\theta$ with the horizontal ($x$-axis):

```
       y ^            _
         |          /   \  H_max
         |        /       \
         |       /    |    \
         |      /     v     \
        (o)----+------------+----> x
         \ u, theta          R
```

*   **Acceleration components:** $a_x = 0$, $a_y = -g$
*   **Velocity components at any time $t$:**
    $$v_x(t) = u\cos\theta, \quad v_y(t) = u\sin\theta - gt$$
    $$\vec{v}(t) = u\cos\theta\hat{i} + (u\sin\theta - gt)\hat{j}$$
*   **Position coordinates at any time $t$:**
    $$x(t) = (u\cos\theta)t, \quad y(t) = (u\sin\theta)t - \frac{1}{2}gt^2$$

#### 📌 Core Formulas:
1.  **Time of Flight ($T$):**
    $$T = \frac{2u_y}{g} = \frac{2u\sin\theta}{g}$$
2.  **Maximum Height ($H_{\text{max}}$):**
    $$H_{\text{max}} = \frac{u_y^2}{2g} = \frac{u^2\sin^2\theta}{2g}$$
3.  **Horizontal Range ($R$):**
    $$R = \frac{2u_x u_y}{g} = \frac{u^2\sin 2\theta}{g}$$
    *   *Max Range:* occurs when $\theta = 45^\circ \implies R_{\text{max}} = \frac{u^2}{g}$.
    *   *Complementary Angles:* Range is identical for projection angles $\theta$ and $(90^\circ - \theta)$ at the same speed $u$.
4.  **Relation between $H_{\text{max}}$ and $R$:**
    $$g T^2 = 8 H_{\text{max}}$$
    $$\tan\theta = \frac{4H_{\text{max}}}{R}$$
5.  **Equation of Trajectory:**
    $$y = x\tan\theta - \frac{gx^2}{2u^2\cos^2\theta} = x\tan\theta\left(1 - \frac{x}{R}\right)$$
    *(This horizontal range form is highly useful for solving trajectory intercept problems quickly!)*

### 🔹 Average Velocity in Projectile Motion
*   **Average velocity between projection point and highest point:**
    $$\vec{v}_{\text{avg}} = u\cos\theta\hat{i} + \frac{u\sin\theta}{2}\hat{j} \implies |\vec{v}_{\text{avg}}| = u\sqrt{1 - \frac{3}{4}\sin^2\theta}$$
*   **Average velocity between projection point and landing point:**
    $$\vec{v}_{\text{avg}} = u\cos\theta\hat{i}$$

### 🔹 Radius of Curvature ($\rho$) of a Projectile's Path
The radius of curvature at any point is given by:
$$\rho = \frac{v^2}{a_n} = \frac{v^2}{a_{\perp}}$$
where $a_{\perp}$ is the component of acceleration perpendicular to the velocity vector at that instant.

*   **At the point of projection:**
    $$\rho_0 = \frac{u^2}{g\cos\theta}$$
*   **At the highest point of trajectory:** (velocity is purely horizontal $v = u\cos\theta$, and acceleration $g$ is perpendicular to it)
    $$\rho_{\text{highest}} = \frac{u^2\cos^2\theta}{g}$$
*   **At any general point where velocity makes an angle $\alpha$ with the horizontal:**
    $$\rho = \frac{v^2}{g\cos\alpha} = \frac{(u\cos\theta)^2}{g\cos^3\alpha}$$

---

## 5. JEE Mains Niche: Projectile on an Inclined Plane

Analyzing projection on an inclined plane of inclination $\beta$. 
We set our coordinate axes: **$x$-axis along the incline** (upwards is $+x$) and **$y$-axis perpendicular to the incline**.

```
          y ^
            |      * (trajectory)
            |    *   *
            |  *       *
            |*          *
            +-------------> x (along incline)
           / \ theta
          /   \
         /     \ beta
        /_______\_______________ (horizontal plane)
```

### 🔹 Case A: Up the Incline
*   **Effective Accelerations:** $a_x = -g\sin\beta$, $a_y = -g\cos\beta$
*   **Initial Velocities:** $u_x = u\cos\theta$, $u_y = u\sin\theta$ (where $\theta$ is the angle of projection *with respect to the incline*).

1.  **Time of Flight ($T$):** (Set $y = 0 \implies u_y T + \frac{1}{2}a_y T^2 = 0$)
    $$T = \frac{2u\sin\theta}{g\cos\beta}$$
2.  **Range along the Incline ($R_{\text{up}}$):**
    $$R_{\text{up}} = u_x T + \frac{1}{2}a_x T^2 = \frac{2u^2\sin\theta\cos(\theta + \beta)}{g\cos^2\beta}$$
3.  **Maximum Range Condition ($R_{\text{up, max}}$):**
    *   Occurs when $\theta = \frac{\pi}{4} - \frac{\beta}{2}$
    $$R_{\text{up, max}} = \frac{u^2}{g(1 + \sin\beta)}$$

---

### 🔹 Case B: Down the Incline
*   **Effective Accelerations:** $a_x = +g\sin\beta$, $a_y = -g\cos\beta$
*   **Initial Velocities:** $u_x = u\cos\theta$, $u_y = u\sin\theta$ (where $\theta$ is the angle of projection *with respect to the incline*).

1.  **Time of Flight ($T$):**
    $$T = \frac{2u\sin\theta}{g\cos\beta}$$
    *(Note: Time of flight is the same for both up and down the incline for the same projection angle w.r.t the incline).*
2.  **Range along the Incline ($R_{\text{down}}$):**
    $$R_{\text{down}} = \frac{2u^2\sin\theta\cos(\theta - \beta)}{g\cos^2\beta}$$
3.  **Maximum Range Condition ($R_{\text{down, max}}$):**
    *   Occurs when $\theta = \frac{\pi}{4} + \frac{\beta}{2}$
    $$R_{\text{down, max}} = \frac{u^2}{g(1 - \sin\beta)}$$

---

## 6. Relative Motion in 1D & 2D

### 🔹 Basic Relative Relations
For two objects $A$ and $B$:
*   **Relative Position:** $\vec{r}_{AB} = \vec{r}_A - \vec{r}_B$
*   **Relative Velocity:** $\vec{v}_{AB} = \vec{v}_A - \vec{v}_B$
*   **Relative Acceleration:** $\vec{a}_{AB} = \vec{a}_A - \vec{a}_B$

### 🔹 1D Relative Motion Equations (Constant relative acceleration)
If relative acceleration $\vec{a}_{AB}$ is constant:
$$v_{AB} = u_{AB} + a_{AB}t$$
$$s_{AB} = u_{AB}t + \frac{1}{2}a_{AB}t^2$$
$$v_{AB}^2 = u_{AB}^2 + 2a_{AB}s_{AB}$$

---

### 🔹 JEE Mains Niche: Shortest Distance & Collision Conditions

#### 1. Collision of Two Projectiles in Mid-Air
Suppose projectile 1 is projected from position vector $\vec{r}_1$ with velocity $\vec{u}_1$ and projectile 2 is projected from $\vec{r}_2$ with velocity $\vec{u}_2$.
*   Since both experience the same gravitational acceleration $\vec{g}$, their **Relative Acceleration** is:
    $$\vec{a}_{12} = \vec{g} - \vec{g} = 0$$
*   Therefore, the relative motion of one projectile as seen from the other is a **straight line with constant relative velocity**:
    $$\vec{v}_{12} = \vec{u}_1 - \vec{u}_2$$
*   **Condition for Collision:** For them to collide, the relative velocity vector must point directly along the initial relative displacement vector $\vec{r}_{21} = \vec{r}_2 - \vec{r}_1$:
    $$\frac{\vec{u}_1 - \vec{u}_2}{|\vec{u}_1 - \vec{u}_2|} = \frac{\vec{r}_2 - \vec{r}_1}{|\vec{r}_2 - \vec{r}_1|}$$
    Alternatively, their component of relative velocity perpendicular to the line joining them must be zero:
    $$(\vec{u}_1 - \vec{u}_2) \times (\vec{r}_2 - \vec{r}_1) = 0$$

#### 2. Shortest Distance of Approach Between Two Moving Particles
Let particle $A$ start at position $\vec{r}_A(0)$ with constant velocity $\vec{v}_A$, and particle $B$ start at $\vec{r}_B(0)$ with constant velocity $\vec{v}_B$.
*   **Relative velocity of $A$ w.r.t $B$:** $\vec{v}_{AB} = \vec{v}_A - \vec{v}_B$
*   **Relative initial position vector:** $\vec{r}_{AB}(0) = \vec{r}_A(0) - \vec{r}_B(0)$
*   **Time of closest approach ($t_{\text{min}}$):** Obtained by minimizing $|\vec{r}_{AB}(t)|^2$:
    $$t_{\text{min}} = -\frac{\vec{r}_{AB}(0) \cdot \vec{v}_{AB}}{|\vec{v}_{AB}|^2}$$
*   **Minimum Separation Distance ($d_{\text{min}}$):**
    $$d_{\text{min}} = \frac{|\vec{r}_{AB}(0) \times \vec{v}_{AB}|}{|\vec{v}_{AB}|} = |\vec{r}_{AB}(0)|\sin\phi$$
    where $\phi$ is the angle between $\vec{r}_{AB}(0)$ and $-\vec{v}_{AB}$.

---

## 7. JEE Mains Niche: Classic 2D Relative Motion Problems

### 🔹 River-Swimmer / River-Boat Problems
Let $v_{sr}$ = speed of swimmer relative to river (swimmer's capacity in still water), $v_r$ = speed of river flow, and $d$ = width of the river.
Assuming the river flows along the $+x$ axis and the width is along the $y$ axis.

```
              Bank 2  (y = d)
      +-----------------------------+
      |            /|               |
      |   v_sr   /  |               |
      |        /    |               |
      |      / theta|               |
      |    /        |               |
      +-----------------------------+  ---> v_r (River velocity)
              Bank 1  (y = 0)
```

The swimmer heads at an angle $\theta$ *with the normal (y-axis)* towards the upstream direction:
$$\vec{v}_r = v_r \hat{i}$$
$$\vec{v}_{sr} = -v_{sr}\sin\theta\hat{i} + v_{sr}\cos\theta\hat{j}$$
$$\vec{v}_s = \vec{v}_{sr} + \vec{v}_r = (v_r - v_{sr}\sin\theta)\hat{i} + v_{sr}\cos\theta\hat{j}$$

1.  **Time to cross the river ($t$):**
    $$t = \frac{d}{v_y} = \frac{d}{v_{sr}\cos\theta}$$
2.  **Drift along the bank ($x$):** Distance travelled along the river direction during crossing.
    $$x = v_x t = (v_r - v_{sr}\sin\theta)\frac{d}{v_{sr}\cos\theta}$$

#### 📌 Special Cases:
*   **Case 1: Crossing in Shortest Time ($t_{\text{min}}$):**
    To minimize time, $\cos\theta$ must be maximum ($1$) $\implies \theta = 0^\circ$ (swimmer heads directly perpendicular to flow).
    $$t_{\text{min}} = \frac{d}{v_{sr}}$$
    $$\text{Corresponding Drift } x = v_r \left(\frac{d}{v_{sr}}\right)$$
*   **Case 2: Crossing through Shortest Path / Zero Drift ($x=0$):**
    To land directly opposite the starting point, drift must be zero:
    $$v_r - v_{sr}\sin\theta = 0 \implies \sin\theta = \frac{v_r}{v_{sr}}$$
    $$\text{Time taken: } t = \frac{d}{\sqrt{v_{sr}^2 - v_r^2}}$$
    > [!WARNING]  
    > Zero drift is **only possible** if $v_{sr} > v_r$ (swimmer is faster than the river). If $v_{sr} < v_r$, the minimum drift is non-zero, and the angle for **minimum drift** is:
    > $$\sin\theta = \frac{v_{sr}}{v_r} \quad (\text{with respect to the normal})$$
    > $$\text{Minimum Drift } x_{\text{min}} = d \sqrt{\left(\frac{v_r}{v_{sr}}\right)^2 - 1}$$

---

### 🔹 Rain-Man Problems
Let $\vec{v}_r$ = velocity of rain and $\vec{v}_m$ = velocity of the man.
To protect himself, the man must hold his umbrella in the direction of the **relative velocity of rain w.r.t the man ($\vec{v}_{rm}$)**.
$$\vec{v}_{rm} = \vec{v}_r - \vec{v}_m$$

*   **Case 1: Rain falling vertically downward at speed $v_r$, and man running horizontally at speed $v_m$:**
    $$\vec{v}_r = -v_r\hat{j}, \quad \vec{v}_m = v_m\hat{i}$$
    $$\vec{v}_{rm} = -v_m\hat{i} - v_r\hat{j}$$
    *   **Angle to hold umbrella w.r.t vertical ($\theta$):**
        $$\tan\theta = \frac{|\vec{v}_m|}{|\vec{v}_r|} = \frac{v_m}{v_r}$$
        *(The man must tilt the umbrella forward in his direction of motion).*

---

### 🔹 Wind-Airplane & Wind-Flag Problems
*   **Wind-Airplane:** Similar to river-boat. Let $\vec{v}_{aw}$ = velocity of airplane relative to wind, $\vec{v}_w$ = velocity of wind. The ground velocity is:
    $$\vec{v}_a = \vec{v}_{aw} + \vec{v}_w$$
*   **Wind-Flag:** A flag mounted on a moving vehicle drifts in the direction of the **velocity of wind relative to the vehicle ($\vec{v}_{wv}$)**.
    $$\vec{v}_{\text{flag}} \parallel \vec{v}_{wv} = \vec{v}_w - \vec{v}_v$$

---

## 8. Circular Motion Kinematics

When a particle moves in a circle of radius $R$:

### 🔹 Angular Variables
*   **Angular Position ($\theta$):** Angle swept relative to a reference line. Measured in radians.
*   **Angular Displacement ($\Delta\theta$):** Change in angular position. $\Delta\theta = \theta_f - \theta_i$.
*   **Angular Velocity ($\omega$):** Rate of change of angular position.
    $$\omega = \frac{d\theta}{dt} \quad (\text{rad/s})$$
*   **Angular Acceleration ($\alpha$):** Rate of change of angular velocity.
    $$\alpha = \frac{d\omega}{dt} = \frac{d^2\theta}{dt^2} = \omega\frac{d\omega}{d\theta} \quad (\text{rad/s}^2)$$

### 🔹 Relations Between Linear and Angular Variables
If $\vec{r}$ is the position vector from the center of the circle:
1.  **Linear Velocity Vector:**
    $$\vec{v} = \vec{\omega} \times \vec{r} \implies v = \omega R$$
2.  **Acceleration Components:**
    $$\vec{a} = \vec{a}_t + \vec{a}_c = (\vec{\alpha} \times \vec{r}) + (\vec{\omega} \times \vec{v})$$
    *   **Tangential Acceleration ($a_t$):**
        $$a_t = \alpha R = \frac{dv}{dt}$$
    *   **Centripetal Acceleration ($a_c$ / $a_n$):**
        $$a_c = \frac{v^2}{R} = \omega^2 R = v\omega$$
3.  **Net Acceleration ($a_{\text{net}}$):**
    $$a_{\text{net}} = \sqrt{a_t^2 + a_c^2} = \sqrt{(\alpha R)^2 + (\omega^2 R)^2}$$
    The angle $\phi$ that the net acceleration vector makes with the velocity (tangential direction):
    $$\tan\phi = \frac{a_c}{a_t} = \frac{\omega^2}{\alpha}$$

### 🔹 Equations of Circular Motion under Constant Angular Acceleration ($\alpha = \text{constant}$)
1.  $$\omega = \omega_0 + \alpha t$$
2.  $$\theta = \omega_0 t + \frac{1}{2}\alpha t^2$$
3.  $$\omega^2 = \omega_0^2 + 2\alpha\theta$$
4.  $$\theta_n = \omega_0 + \frac{\alpha}{2}(2n - 1)$$ (Angular displacement in $n^{\text{th}}$ second)
