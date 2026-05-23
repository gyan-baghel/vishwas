# 🧪 JEE Mains & Advanced Chemical Bonding & Molecular Structure Revision Guide

This guide compiles all core models, mathematical relationships, electronic structure theories, and crucial niche concepts for **Chemical Bonding**, specifically tailored for high-scoring aspirants.

---

## 📅 Table of Contents
1. [Formal Charge & Lewis Exceptions](#1-formal-charge--lewis-exceptions)
2. [VSEPR & Steric Formulations](#2-vsepr--steric-formulations)
3. [JEE Niche: Bent's Rule & Fractional Hybridization](#3-jee-niche-bents-rule--fractional-hybridization)
4. [Dipole Moment ($\mu$) & Vector Analysis](#4-dipole-moment--vector-analysis)
5. [JEE Niche: Molecular Orbital Theory (MOT) & Exceptions](#5-jee-niche-molecular-orbital-theory-mot--exceptions)
6. [JEE Niche: Back Bonding & Synergic Bonding](#6-jee-niche-back-bonding--synergic-bonding)
7. [Fajan's Rules (Covalent Character in Ionic Bonds)](#7-fajans-rules-covalent-character-in-ionic-bonds)
8. [Hydrogen Bonding & Intermolecular Interactions](#8-hydrogen-bonding--intermolecular-interactions)

---

## 1. Formal Charge & Lewis Exceptions

### 🔹 Formal Charge Calculation (FC)
Formal charge helps in selecting the most stable Lewis resonance structure by estimating the virtual charge distribution.
$$\text{FC} = V - L - \frac{S}{2}$$
*   where:
    *   $V$: Total number of valence electrons in the free, unbonded atom.
    *   $L$: Total number of non-bonding (lone-pair) electrons.
    *   $S$: Total number of shared (bonding) electrons.

> [!TIP]  
> **Lewis Stability Principle:** Resonance structures with the lowest absolute formal charges, and those putting negative formal charges on the more electronegative atoms, are the most stable (major contributors).

---

### 🔹 Exceptions to the Octet Rule
*   **Electron-Deficient (Hypovalent) Species:** Central atom has $<8$ valence electrons (e.g. $BF_3$, $AlCl_3$, $BeH_2$).
*   **Expanded Octet (Hypervalent) Species:** Central atom has $>8$ valence electrons utilizing empty $d$-orbitals (e.g. $PCl_5$, $SF_6$, $IF_7$).
*   **Odd-Electron Molecules:** Molecules containing an odd number of total electrons (e.g. $NO$, $NO_2$, $ClO_2$). These are paramagnetic.

---

## 2. VSEPR & Steric Formulations

Valence Shell Electron Pair Repulsion (VSEPR) predicts the 3D shape of molecules based on minimizing repulsion between electron pairs.

### 🔹 Steric Number Equation (SN)
$$\text{SN} = \frac{1}{2} \left[ V + M - C + A \right]$$
*   where:
    *   $V$: Number of valence electrons on the **central atom**.
    *   $M$: Number of **monovalent atoms** (H, F, Cl, Br, I) directly attached to it.
    *   $C$: Charge on the **cation** (if positive).
    *   $A$: Charge on the **anion** (if negative).

$$\text{Steric Number (SN)} = (\text{Number of } \sigma \text{ bonds}) + (\text{Number of Lone Pairs})$$

### 🔹 Geometry vs. Shape Summary

| SN | Hybridization | Lone Pairs | Basic Geometry | Shape | Bond Angles (Ideal) | Example |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **2** | $sp$ | 0 | Linear | Linear | $180^\circ$ | $CO_2$, $BeCl_2$ |
| **3** | $sp^2$ | 0 | Trigonal Planar | Trigonal Planar | $120^\circ$ | $BF_3$ |
| | | 1 | | Bent / V-shape | $<120^\circ$ | $SO_2$, $O_3$ |
| **4** | $sp^3$ | 0 | Tetrahedral | Tetrahedral | $109.5^\circ$ | $CH_4$ |
| | | 1 | | Trigonal Pyramidal | $<109.5^\circ$ | $NH_3$ |
| | | 2 | | Bent / V-shape | $<109.5^\circ$ | $H_2O$ |
| **5** | $sp^3d$ | 0 | Trigonal Bipyramidal | TBP | $120^\circ$ (eq), $90^\circ$ (ax) | $PCl_5$ |
| | | 1 | | Seesaw | $<120^\circ, <90^\circ$ | $SF_4$ |
| | | 2 | | T-shape | $<90^\circ$ | $ClF_3$ |
| | | 3 | | Linear | $180^\circ$ | $XeF_2$, $I_3^-$ |
| **6** | $sp^3d^2$ | 0 | Octahedral | Octahedral | $90^\circ$ | $SF_6$ |
| | | 1 | | Square Pyramidal | $<90^\circ$ | $ClF_5$, $XeOF_4$ |
| | | 2 | | Square Planar | $90^\circ$ | $XeF_4$ |
| **7** | $sp^3d^3$ | 0 | Pentagonal Bipyramidal | PBP | $72^\circ$ (eq), $90^\circ$ (ax) | $IF_7$ |
| | | 1 | | Distorted Octahedral | $<90^\circ$ | $XeF_6$ |

---

## 3. JEE Niche: Bent's Rule & Fractional Hybridization

Bent's Rule describes how the s-character of a hybrid orbital is distributed based on ligand properties.

> [!IMPORTANT]  
> **Bent's Rule Statement:**  
> More electronegative substituents prefer hybrid orbitals containing **less s-character** (more p-character).  
> Conversely, lone pairs or highly electropositive groups prefer hybrid orbitals containing **more s-character**.

### 🔹 Fractional Hybridization Mathematics
The angle $\theta$ between two equivalent hybrid orbitals is related to their $s$ and $p$ character fractions by:
$$\cos\theta = \frac{s}{s-1} = \frac{p-1}{p}$$
*   where:
    *   $s$ is the fraction of $s$-orbital ($0 \le s \le 1$).
    *   $p$ is the fraction of $p$-orbital ($s + p = 1$).

### 📌 High-Yield Applications of Bent's Rule:
1.  **Axial vs. Equatorial in $sp^3d$ (TBP):**
    *   An $sp^3d$ system is a linear combination of $sp^2$ (equatorial) and $pd$ (axial) components.
    *   Equatorial orbitals have **33.3% s-character** ($sp^2$), whereas axial orbitals have **0% s-character** ($pd$).
    *   Therefore, **lone pairs** (seeking high s-character) always occupy the **equatorial positions** (e.g. in $SF_4, ClF_3, XeF_2$).
    *   **Highly electronegative substituents** (e.g. fluorine) always occupy the **axial positions** (e.g. in $PCl_3F_2$, the two F atoms are axial, and three Cl are equatorial).
2.  **Bond Angle Deviations (e.g., $CH_2F_2$):**
    *   Fluorine is highly electronegative, so the carbon-fluorine bonds ($C-F$) draw more p-character from the carbon atom, reducing their s-character.
    *   Consequently, the remaining carbon-hydrogen bonds ($C-H$) receive an excess of s-character.
    *   Applying $\cos\theta = \frac{s}{s-1}$, a higher s-character yields a larger angle:
        $$\theta(H-C-H) > 109.5^\circ \quad \text{and} \quad \theta(F-C-F) < 109.5^\circ$$

---

## 4. Dipole Moment ($\mu$) & Vector Analysis

The dipole moment measures the net polarity of a molecule. It is a vector quantity pointing from the electropositive atom to the electronegative atom (and towards lone pairs).

$$\vec{\mu} = q \times \vec{d}$$
*   **Units:** Debye ($D$). $1\text{ D} = 3.33 \times 10^{-30}\text{ C}\cdot\text{m}$.
*   **Vector Sum:**
    $$\mu_{\text{net}} = \sqrt{\mu_1^2 + \mu_2^2 + 2\mu_1\mu_2\cos\theta}$$

```
                Dipole Vectors (NH_3 vs NF_3)
          
                 (..)  [Lone Pair]             (..)
                  ^                             ^
                  | (add)                       | (oppose)
                  N                             N
                / | \                         / | \
               v  v  v                       ^  ^  ^
              H  H  H                       F  F  F
            
            Net \mu is large              Net \mu is small
```

### 📌 Standard JEE Dipole Moment Comparisons:
1.  **$NH_3$ vs. $NF_3$:** In $NH_3$, the bond dipoles point towards nitrogen (same direction as lone pair dipole), reinforcing each other. In $NF_3$, the bond dipoles point away from nitrogen (towards F), opposing the lone pair dipole.
    $$\mu(NH_3) > \mu(NF_3)$$
2.  **$CH_3F$ vs. $CH_3Cl$:** Although F is more electronegative than Cl, the bond length ($d$) of $C-Cl$ is significantly larger than $C-F$.
    $$\mu(CH_3Cl) > \mu(CH_3F) > \mu(CH_3Br) > \mu(CH_3I)$$ *(Exception alert!)*

---

## 5. JEE Niche: Molecular Orbital Theory (MOT) & Exceptions

Molecular Orbital Theory (MOT) calculates bond orders, stability, and magnetic characteristics using LCAO (Linear Combination of Atomic Orbitals).

### 🔹 Bond Order Formula (BO)
$$\text{BO} = \frac{N_b - N_a}{2}$$
*   where $N_b$ is the number of electrons in bonding orbitals, and $N_a$ is the number of electrons in antibonding orbitals.
*   **Key relationships:**
    $$\text{Bond Energy} \propto \text{BO} \quad \text{and} \quad \text{Bond Length} \propto \frac{1}{\text{BO}}$$

---

### 🔹 Energy Level Configurations
Due to $2s-2p$ orbital mixing, the energy order changes at nitrogen ($Z = 7$):

#### 1. For $Z \le 7$ ($B_2, C_2, N_2$): (with $s-p$ mixing)
$$\sigma 1s < \sigma^* 1s < \sigma 2s < \sigma^* 2s < \left( \pi 2p_x = \pi 2p_y \right) < \sigma 2p_z < \left( \pi^* 2p_x = \pi^* 2p_y \right) < \sigma^* 2p_z$$

#### 2. For $Z > 7$ ($O_2, F_2, Ne_2$): (no $s-p$ mixing)
$$\sigma 1s < \sigma^* 1s < \sigma 2s < \sigma^* 2s < \sigma 2p_z < \left( \pi 2p_x = \pi 2p_y \right) < \left( \pi^* 2p_x = \pi^* 2p_y \right) < \sigma^* 2p_z$$

---

### 📌 Crucial Niche Cases (High-Yield MOT Exceptions)

1.  **$O_2$ Paramagnetism:** In its ground state, $O_2$ has 16 electrons. The last two electrons enter the degenerate antibonding orbitals $\pi^* 2p_x$ and $\pi^* 2p_y$ individually with parallel spins (Hund's Rule):
    $$\pi^* 2p_x^1 = \pi^* 2p_y^1 \implies \text{Paramagnetic (2 unpaired electrons)}$$
2.  **The $CO^+$ Anomaly (Classic JEE Advanced Question):**
    *   In $CO$ (14 electrons): $\text{BO} = 3.0$
    *   In $CO^+$ (13 electrons): The electron is removed from the weakly antibonding **$\sigma 2s^*$** molecular orbital. Because an electron is lost from an *antibonding* orbital, the bond order increases:
        $$\text{BO}(CO^+) = 3.5 \quad (\text{Bond length decreases from } 1.128\text{ Å to } 1.115\text{ Å})$$
3.  **$B_2$ and $C_2$ Pure $\pi$-Bond Character:**
    *   In $B_2$ (10 electrons): The last two electrons fill $(\pi 2p_x^1 = \pi 2p_y^1)$. Thus, both bonds in $B_2$ are $\pi$-bonds.
    *   In $C_2$ (12 electrons): The configuration ends with $(\pi 2p_x^2 = \pi 2p_y^2)$. Thus, **both bonds in $C_2$ are purely $\pi$-bonds** (no $\sigma$-bond exists in $C_2$!).

---

## 6. JEE Niche: Back Bonding & Synergic Bonding

### 🔹 1. Back Bonding ($p\pi - p\pi$ or $p\pi - d\pi$)
Back bonding occurs when an atom containing a lone pair of electrons donates them into an adjacent atom's empty valence shell orbital (usually $p$ or $d$ orbital).

```
        Back Bonding in Trimethylamine vs. Trisilylamine
        
             N (sp3, pyramidal)               N (sp2, planar)
            / | \                            / | \
           CH3 CH3 CH3                     SiH3 SiH3 SiH3
        
        No empty orbitals on C.       Si has empty 3d orbital.
        Lone pair localized.          Lone pair delocalized (p\pi-d\pi).
```

*   **Comparison Case Study ($N(CH_3)_3$ vs. $N(SiH_3)_3$):**
    *   In **Trimethylamine ($N(CH_3)_3$)**: Nitrogen is $sp^3$ hybridized, pyramidal shape, and acts as a strong Lewis base.
    *   In **Trisilylamine ($N(SiH_3)_3$)**: Nitrogen donates its $2p$ lone pair into the empty $3d$ orbital of Silicon ($2p\pi(N) \to 3d\pi(Si)$ back bonding). Nitrogen becomes **$sp^2$ hybridized, trigonal planar geometry**, and loses its Lewis basicity.

---

### 🔹 2. Synergic Bonding (in Metal Carbonyls)
Synergic bonding describes a dual donor-acceptor relationship between a transition metal ($M$) and carbon monoxide ($CO$).

```
        Donor action:      M  <==== \sigma ====  C === O  (Lone pair to metal)
        Acceptor action:   M  ==== \pi* ====>   C === O  (d-electrons to \pi*)
```

*   **Mechanistic Cycle:**
    1.  **$\sigma$-Donation:** Carbon monoxide donates its carbon lone pair to empty $d$-orbitals of the transition metal ($M \leftarrow CO$).
    2.  **$\pi$-Back-donation:** The filled metal $d$-orbitals back-donate electron density into the empty **$\pi^*$ antibonding orbital** of $CO$ ($M \to CO$).
*   **JEE Structural Relationships:**
    As back-donation increases:
    *   The metal-carbon ($M-C$) bond gets **stronger** and **shorter**.
    *   The carbon-oxygen ($C-O$) bond gets **weaker** and **longer** (due to electron density filling the antibonding orbital of $CO$).
    *   $$\text{Bond Length}(C-O) \propto \frac{1}{\text{Bond Strength}(C-O)} \propto \text{Negative charge on metal complex}$$

---

## 7. Fajan's Rules (Covalent Character in Ionic Bonds)

No bond is $100\%$ ionic. Fajan's Rules determine the degree of **covalent character** introduced by polarization.

```
       Cation (Polarizing)              Anion (Polarizable)
          (+)  -----> polarizes ----->   ( - )
```

Covalent character increases under the following conditions:

1.  **Small Cation Size:** Smaller cations have a higher charge density (polarizing power).
    $$\text{Covalent character: } LiCl > NaCl > KCl > RbCl$$
2.  **Large Anion Size:** Larger anions have valence shells held loosely by the nucleus, making them easy to distort (high polarizability).
    $$\text{Covalent character: } CaI_2 > CaBr_2 > CaCl_2 > CaF_2$$
3.  **High Ionic Charge:** High charge on either cation or anion increases electrostatic distortion.
    $$\text{Covalent character: } AlCl_3 > MgCl_2 > NaCl$$
4.  **Pseudo-Noble Gas Configuration of Cation ($ns^2 np^6 nd^{10}$):**
    Cations with $18$ electrons in their outermost shell (e.g. $Cu^+, Ag^+, Zn^{2+}, Cd^{2+}$) have a poor shielding effect from $d$-electrons, exerting a stronger nuclear pull than noble-gas configuration cations ($8$ valence electrons, e.g. $Na^+, Ca^{2+}$).
    $$\text{Covalent character: } CuCl > NaCl \quad (\text{Hence, } CuCl \text{ is less soluble in water than } NaCl)$$

---

## 8. Hydrogen Bonding & Intermolecular Interactions

Hydrogen bonding is an electrostatic dipole-dipole attraction occurring when H is covalently bonded to highly electronegative elements (F, O, N).

### 🔹 1. Intramolecular vs. Intermolecular Hydrogen Bonding

| Properties | Intermolecular H-Bonding (Between molecules) | Intramolecular H-Bonding (Within a single molecule) |
| :--- | :--- | :--- |
| **Boiling & Melting Point** | **Increases** (forces molecules together; e.g. *p*-nitrophenol). | **Decreases** (minimizes molecular interaction; e.g. *o*-nitrophenol). |
| **Solubility in Water** | **Increases** (forms bonds with water). | **Decreases** (H-bonding sites are internally locked up). |
| **Viscosity & Surface Tension** | **Increases** due to network formation. | **Decreases** due to localized configuration. |

---

### 🔹 2. The Ice Anomaly
*   In **Ice**, each water molecule is tetrahedrally surrounded by four other water molecules through hydrogen bonds, creating an **open cage-like structure** with large vacant spaces.
*   Upon melting (at $0^\circ\text{C}$ to $4^\circ\text{C}$), H-bonds collapse, and molecules fall into the vacant spaces, increasing the packing density.
*   **Result:** Density of water reaches its **maximum at $4^\circ\text{C}$ ($1.0\text{ g/cm}^3$)**.
