# 🧪 JEE Mains & Advanced Coordination Compounds Revision Guide

This module details the core bonding models, mathematical formulations of field splitting, thermodynamic parameters, charge transfer systems, and shortcut isomerism algorithms for **Coordination Compounds**.

---

## 📅 Table of Contents
1. [Coordination Terminology & Sidgwick's EAN Rule](#1-coordination-terminology--sidgwicks-ean-rule)
2. [Valence Bond Theory (VBT) & Magnetic Moments](#2-valence-bond-theory-vbt--magnetic-moments)
3. [Crystal Field Theory (CFT): Splitting & CFSE Formulations](#3-crystal-field-theory-cft-splitting--cfse-formulations)
4. [JEE Niche: Spectrochemical Series & Splitting Factors](#4-jee-niche-spectrochemical-series--splitting-factors)
5. [JEE Niche: Jahn-Teller Distortion & Coordination Geometry](#5-jee-niche-jahn-teller-distortion--coordination-geometry)
6. [Color in Complexes & Charge Transfer Spectra (CT)](#6-color-in-complexes--charge-transfer-spectra-ct)
7. [JEE Niche: Shortcut Algorithms for Isomerism Count](#7-jee-niche-shortcut-algorithms-for-isomerism-count)

---

## 1. Coordination Terminology & Sidgwick's EAN Rule

### 🔹 Effective Atomic Number (EAN)
Sidgwick proposed that a metal cation accepts electron pairs from ligands until the total number of electrons in its valence shell equals the atomic number of the nearest noble gas.

$$\text{EAN} = Z - \text{ON} + 2 \times \text{CN}$$
*   where:
    *   $Z$: Atomic number of the central metal atom.
    *   $\text{ON}$: Oxidation Number (oxidation state) of the metal.
    *   $\text{CN}$: Coordination Number of the metal (total number of donor electron pairs accepted).

> [!NOTE]  
> While many highly stable complexes follow the EAN rule (e.g. $[Fe(CN)_6]^{4-} \implies \text{EAN} = 26 - 2 + 12 = 36$ [Krypton]), there are numerous exceptions (e.g. $[Fe(CN)_6]^{3-} \implies \text{EAN} = 35$) that are still highly stable.

---

## 2. Valence Bond Theory (VBT) & Magnetic Moments

VBT explains the hybridization of metal orbitals to accommodate ligand lone pairs.

### 🔹 Spin-Only Magnetic Moment ($\mu_s$)
The magnetic character of a coordination complex depends on the number of unpaired $d$-electrons ($n$):
$$\mu_s = \sqrt{n(n + 2)} \quad \text{B.M. (Bohr Magnetons)}$$

*   *Correlation between $n$ and $\mu_s$:*

| Unpaired Electrons ($n$) | Spin-Only Magnetic Moment ($\mu_s$ in B.M.) |
| :--- | :--- |
| **1** | $\approx 1.73$ |
| **2** | $\approx 2.83$ |
| **3** | $\approx 3.87$ |
| **4** | $\approx 4.90$ |
| **5** | $\approx 5.92$ |

---

### 🔹 Inner Orbital vs. Outer Orbital Complexes
For $d^4$ to $d^7$ octahedral configurations, two hybridization pathways exist:
1.  **Inner Orbital Complex ($d^2sp^3$):** Uses inner $(n-1)d$ orbitals. Occurs when electrons are paired up by **Strong Field Ligands**. It is usually **low-spin**.
2.  **Outer Orbital Complex ($sp^3d^2$):** Uses outer $nd$ orbitals. Occurs when inner orbitals are occupied and cannot be paired by **Weak Field Ligands**. It is usually **high-spin**.

---

## 3. Crystal Field Theory (CFT): Splitting & CFSE Formulations

CFT treats the metal-ligand bond as purely electrostatic. The approach of ligands splits the five degenerate $d$-orbitals.

### 🔹 1. Octet Field Splitting ($\Delta_o$)
In an octahedral field, the ligands approach along the axes ($x, y, z$). This causes the $d$-orbitals pointing along the axes ($e_g$ set: $d_{z^2}, d_{x^2-y^2}$) to undergo higher repulsion than those pointing between the axes ($t_{2g}$ set: $d_{xy}, d_{yz}, d_{zx}$).

```
                     eg (dz2, dx2-y2)  [+0.6 \Delta_o / +6 Dq]
                    /
  Degenerate d ----* (Barycenter - average energy level)
                    \
                     t2g (dxy, dyz, dzx)  [-0.4 \Delta_o / -4 Dq]
```

#### 📌 CFSE Equation (Octahedral):
$$\text{CFSE} = \left[ -0.4 n_{t2g} + 0.6 n_{eg} \right] \Delta_o + mP$$
*   where:
    *   $n_{t2g}$, $n_{eg}$: Number of electrons in $t_{2g}$ and $e_g$ orbitals respectively.
    *   $P$: Pairing energy.
    *   $m$: Number of **newly formed** electron pairs due to SFL action (does not include pairs already present in the free atom state).
    *   $Dq$: Deciquanta unit ($1\Delta_o = 10 Dq$).

---

### 🔹 2. Tetrahedral Field Splitting ($\Delta_t$)
In a tetrahedral field, the ligands approach between the axes. Thus, the $t_2$ set ($d_{xy}, d_{yz}, d_{zx}$) undergoes higher repulsion than the $e$ set ($d_{z^2}, d_{x^2-y^2}$). (No 'g' subscript is used since tetrahedral geometry lacks a center of inversion).

```
                     t2 (dxy, dyz, dzx)  [+0.4 \Delta_t]
                    /
  Degenerate d ----* (Barycenter)
                    \
                     e (dz2, dx2-y2)  [-0.6 \Delta_t]
```

#### 📌 CFSE Equation (Tetrahedral):
$$\text{CFSE} = \left[ -0.6 n_e + 0.4 n_{t2} \right] \Delta_t$$

#### 📌 Splitting Relation:
$$\Delta_t = \frac{4}{9} \Delta_o \approx 0.44 \Delta_o$$
> [!IMPORTANT]  
> Because $\Delta_t$ is extremely small (less than half of $\Delta_o$), **$\Delta_t < P$ is always true**. Therefore, tetrahedral complexes are **exclusively high-spin** (pairing never occurs in the $e$ set before the $t_2$ set is filled).

---

### 🔹 3. Square Planar Field Splitting ($\Delta_{sp}$)
If the two axial ligands in an octahedral complex are completely pulled out to infinity, it yields a square planar field. The splitting energy order (highest to lowest) is:

$$d_{x^2-y^2} \gg d_{xy} > d_{z^2} \gg \left( d_{xz} = d_{yz} \right)$$

#### 📌 Splitting Relation:
$$\Delta_{sp} \approx 1.3 \Delta_o$$

---

## 4. JEE Niche: Spectrochemical Series & Splitting Factors

### 🔹 The Spectrochemical Series
Arranges ligands in order of their crystal field splitting ability ($\Delta$):

$$I^- < Br^- < S^{2-} < SCN^- < Cl^- < N_3^- < F^- < OH^- < C_2O_4^{2-} < H_2O < NCS^- < edta^{4-} < NH_3 < en < NO_2^- < CN^- < CO$$

*   **Weak Field Ligands (WFL):** Up to $H_2O$. High-spin complexes.
*   **Strong Field Ligands (SFL):** From $NH_3$ onwards. Low-spin complexes (force pairing).

---

### 🔹 Factors Influencing Crystal Field Splitting ($\Delta$)
1.  **Oxidation State of Metal Cation:** Higher positive charge pulls ligands closer, raising repulsion.
    $$\Delta_o \propto \text{Oxidation State} \quad \implies \quad \Delta_o\left([Fe(CN)_6]^{3-}\right) > \Delta_o\left([Fe(CN)_6]^{4-}\right)$$
2.  **Transition Series ($d$-shell depth):** Moving from $3d \to 4d \to 5d$ series increases the size of $d$-orbitals, leading to stronger electrostatic overlap with ligands.
    $$\Delta_o(3d) < \Delta_o(4d) < \Delta_o(5d) \quad (\text{by } 30\% \text{ to } 50\% \text{ per step})$$
    > [!WARNING]  
    > For **$4d$ and $5d$ transition metals** (e.g. $Pd^{2+}, Pt^{2+}, Rh^{3+}, Ir^{3+}$), the splitting $\Delta$ is exceptionally large. Consequently, **all ligands (even WFL like $Cl^-$) act as Strong Field Ligands**, forcing low-spin configurations!
3.  **Geometry of Complex:**
    $$\Delta_{sp} > \Delta_o > \Delta_t$$

---

## 5. JEE Niche: Jahn-Teller Distortion & Coordination Geometry

The **Jahn-Teller theorem** states that any non-linear molecular system in an electronically degenerate ground state will undergo a geometrical distortion to remove the degeneracy and lower its energy.

```
       eg (degenerate)           eg split
          |    |                      | (dx2-y2)
         ---  ---                    ---
                                      | (dz2)  [Energy lowered]
                                     ---
```

*   **Primary Pronouncement:** Strongest in octahedral complexes with asymmetric occupancy in the **$e_g$ orbitals**.
*   **Major High-Yield Configurations:**
    *   **$d^9$ configuration** (e.g. $Cu^{2+}$: $t_{2g}^6 e_g^3 \implies (d_{z^2})^2 (d_{x^2-y^2})^1$ - highly asymmetric).
    *   **High-spin $d^4$** ($t_{2g}^3 e_g^1$).
    *   **Low-spin $d^7$** ($t_{2g}^6 e_g^1$).
*   **Geometrical Consequence (Tetragonal Elongation / "Z-Out"):**
    *   The two axial metal-ligand bonds stretch and become **significantly longer and weaker** than the four equatorial bonds.
    *   Example: In $[Cu(NH_3)_6]^{2+}$, two axial $Cu-N$ bonds are longer than the four equatorial ones.

---

## 6. Color in Complexes & Charge Transfer Spectra (CT)

### 🔹 1. $d-d$ Transitions
*   An electron in a lower energy $d$-orbital ($t_{2g}$) absorbs a photon of energy $\Delta E = \frac{hc}{\lambda}$ and is excited to a vacant higher $d$-orbital ($e_g$).
*   The color observed by the eye is the **complementary color** of the wavelength absorbed:
    $$\Delta E = \text{Splitting Energy } (\Delta_o) = \frac{hc}{\lambda_{\text{absorbed}}}$$

---

### 🔹 2. Charge Transfer Spectra (CT) — Niche Exceptions
Certain transition metal complexes show extremely intense, brilliant colors even with a **$d^0$ electronic configuration** (where $d-d$ transition is theoretically impossible).

1.  **Ligand-to-Metal Charge Transfer (LMCT):**
    *   An electron momentarily jumps from a highly filled ligand molecular orbital to an empty metal $d$-orbital.
    *   Common in highly oxidized metals (high oxidation state, e.g. $Mn^{7+}, Cr^{6+}$) combined with polarizable oxide ligands:
        *   **$KMnO_4$ (Deep Purple):** $Mn^{7+} \implies 3d^0$. Color due to $O^{2-} \to Mn^{7+}$ LMCT.
        *   **$K_2Cr_2O_7$ (Bright Orange):** $Cr^{6+} \implies 3d^0$. Color due to $O^{2-} \to Cr^{6+}$ LMCT.
        *   **$CrO_2Cl_2$ (Deep Red-Brown).**
2.  **Metal-to-Ligand Charge Transfer (MLCT):**
    *   Occurs in complexes with low-oxidation-state metals and $\pi$-acceptor ligands (e.g. $[Fe(bpy)_3]^{2+}$).

---

## 7. JEE Niche: Shortcut Algorithms for Isomerism Count

### 🔹 Coordination Number 4

1.  **Tetrahedral Geometry:**
    *   *Geometrical Isomerism (GI):* **0** (All positions are adjacent to each other).
    *   *Optical Isomerism (OI):* Possible only for unsymmetric chiral systems of the type $[Mabcd]$ or $[M(AB)_2]$.
2.  **Square Planar Geometry:**
    *   *Optical Isomerism (OI):* **0** (The square plane itself acts as a plane of symmetry [POS]).
    *   *Geometrical Isomerism (GI):* Highly active.

| Complex Formula | GI Count | Description |
| :--- | :--- | :--- |
| **$[Ma_2b_2]$** | **2** | Cis and Trans |
| **$[Ma_2bc]$** | **2** | Cis and Trans |
| **$[Mabcd]$** | **3** | Three isomers (fix one ligand, rotate others) |
| **$[M(AB)_2]$** | **2** | Cis and Trans (where $AB$ is an unsymmetric bidentate ligand) |

---

### 🔹 Coordination Number 6 (Octahedral Complexes)

Here is the definitive high-speed lookup table for stereoisomers of formula $[M x_6]$:

| Complex Formula | Geometrical Isomers (GI) | Optically Active Pairs (Pairs) | Total Stereoisomers (GI + Pairs) |
| :--- | :--- | :--- | :--- |
| **$[Ma_6]$** | 1 | 0 | 1 |
| **$[Ma_5b]$** | 1 | 0 | 1 |
| **$[Ma_4b_2]$** | 2 | 0 | 2 (Cis, Trans) |
| **$[Ma_3b_3]$** | 2 | 0 | 2 (Facial, Meridional) |
| **$[Ma_2b_2c_2]$** | 5 | 1 | 6 (Only all-cis is optically active) |
| **$[Mabcdef]$** | 15 | 15 | 30 (All 15 GI are chiral enantiomeric pairs!) |
| **$[M(AA)_3]$** | 1 | 1 | 2 (Chiral $d$ and $l$ enantiomeric forms) |
| **$[M(AA)_2b_2]$** | 2 | 1 | 3 (Cis is chiral [chiral pair], Trans is inactive) |
| **$[M(AA)_2bc]$** | 2 | 1 | 3 (Cis is chiral [chiral pair], Trans is inactive) |
| **$[M(AA)a_2b_2]$** | 3 | 1 | 4 |
