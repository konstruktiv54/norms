# 5 Analysis, classification and modelling

## 5.1 Global analysis

### 5.1.1 General

(1) The effects of the behaviour of the joints on the distribution of internal forces and moments within a structure, and on the overall deformations of the structure, should generally be taken into account, but where these effects are sufficiently small they may be neglected.

(2) To identify whether the effects of joint behaviour on the analysis need be taken into account, a distinction may be made between three simplified joint models as follows:

- simple, in which the joint may be assumed not to transmit bending moments;
- continuous, in which the behaviour of the joint may be assumed to have no effect on the analysis;
- semi-continuous, in which the behaviour of the joint needs to be taken into account in the analysis.

(3) The appropriate type of joint model should be determined from Table 5.1, depending on the classification of the joint and on the chosen method of analysis.

(4) The design moment-rotation characteristic of a joint used in the analysis may be simplified by adopting any appropriate curve, including a linearized approximation (e.g. bi-linear or tri-linear), provided that the approximate curve lies wholly below the design moment-rotation characteristic.

**Table 5.1: Type of joint model**

| Method of global analysis | Classification of joint: Nominally pinned | Classification of joint: Rigid | Classification of joint: Semi-rigid |
|---|---|---|---|
| Elastic | Nominally pinned | Rigid | Semi-rigid |
| Rigid-Plastic | Nominally pinned | Full-strength | Partial-strength |
| Elastic-Plastic | Nominally pinned | Rigid and full-strength | Semi-rigid and partial-strength<br>Semi-rigid and full-strength<br>Rigid and partial-strength |
| Type of joint model | Simple | Continuous | Semi-continuous |

### 5.1.2 Elastic global analysis

(1) The joints should be classified according to their rotational stiffness, see 5.2.2.

(2) The joints should have sufficient strength to transmit the forces and moments acting at the joints resulting from the analysis.

(3) In the case of a semi-rigid joint, the rotational stiffness $S_j$ corresponding to the bending moment $M_{j,Ed}$ should generally be used in the analysis. If $M_{j,Ed}$ does not exceed $2/3\,M_{j,Rd}$ the initial rotational stiffness $S_{j,ini}$ may be taken in the global analysis, see Figure 5.1(a).

(4) As a simplification to 5.1.2(3), the rotational stiffness may be taken as $S_{j,ini}/\eta$ in the analysis, for all values of the moment $M_{j,Ed}$, as shown in Figure 5.1(b), where $\eta$ is the stiffness modification coefficient from Table 5.2.

(5) For joints connecting H or I sections $S_j$ is given in 6.3.1.

![[images/en1993_1_8_fig51.png]]

*Figure 5.1: Rotational stiffness to be used in elastic global analysis*

**Table 5.2: Stiffness modification coefficient $\eta$**

| Type of connection | Beam-to-column joints | Other types of joints (beam-to-beam joints, beam splices, column base joints) |
|---|---|---|
| Welded | 2 | 3 |
| Bolted end-plates | 2 | 3 |
| Bolted flange cleats | 2 | 3,5 |
| Base plates | - | 3 |

### 5.1.3 Rigid-plastic global analysis

(1) The joints should be classified according to their strength, see 5.2.3.

(2) For joints connecting H or I sections $M_{j,Rd}$ is given in 6.2.

(3) For joints connecting hollow sections the method given in section 7 may be used.

(4) The rotation capacity of a joint should be sufficient to accommodate the rotations resulting from the analysis.

(5) For joints connecting H or I sections the rotation capacity should be checked according to 6.4.

### 5.1.4 Elastic-plastic global analysis

(1) The joints should be classified according to both stiffness (see 5.2.2) and strength (see 5.2.3).

(2) For joints connecting H or I sections $M_{j,Rd}$ is given in 6.2, $S_j$ is given in 6.3.1 and $\phi_{Cd}$ is given in 6.4.

(3) For joints connecting hollow sections the method given in section 7 may be used.

(4) The moment rotation characteristic of the joints should be used to determine the distribution of internal forces and moments.

(5) As a simplification, the bi-linear design moment-rotation characteristic shown in Figure 5.2 may be adopted. The stiffness modification coefficient $\eta$ should be obtained from Table 5.2.

![[images/en1993_1_8_fig52.png]]

*Figure 5.2: Simplified bi-linear design moment-rotation characteristic*

### 5.1.5 Global analysis of lattice girders

(1) The provisions given in 5.1.5 apply only to structures whose joints are verified according to section 7.

(2) The distribution of axial forces in a lattice girder may be determined on the assumption that the members are connected by pinned joints (see also 2.7).

(3) Secondary moments at the joints, caused by the rotational stiffnesses of the joints, may be neglected both in the design of the members and in the design of the joints, provided that both of the following conditions are satisfied:

- the joint geometry is within the range of validity specified in Table 7.1, Table 7.8, Table 7.9 or Table 7.20 as appropriate;
- the ratio of the system length to the depth of the member in the plane of the lattice girder is not less than the appropriate minimum value. For building structures, the appropriate minimum value may be assumed to be 6. Larger values may apply in other parts of EN 1993;
- [AC2] the eccentricity is within the limits specified in 5.1.5(5). [AC2]

(4) The moments resulting from transverse loads (whether in-plane or out-of-plane) that are applied between panel points, should be taken into account in the design of the members to which they are applied. Provided that the conditions given in 5.1.5(3) are satisfied:

- the brace members may be considered as pin-connected to the chords, so moments resulting from transverse loads applied to chord members need not be distributed into brace members, and vice versa;
- the chords may be considered as continuous beams, with simple supports at panel points.

(5) Moments resulting from eccentricities may be neglected in the design of tension chord members and brace members. They may also be neglected in the design of connections if the eccentricities are within the following limits:

$$-0,55\,d_0 \le e \le 0,25\,d_0 \tag{5.1a}$$

$$-0,55\,h_0 \le e \le 0,25\,h_0 \tag{5.1b}$$

where:

$e$ is the eccentricity defined in Figure 5.3;

$d_0$ is the diameter of the chord;

$h_0$ is the depth of the chord, in the plane of the lattice girder.

(6) When the eccentricities are within the limits given in 5.1.5(5), the moments resulting from the eccentricities should be taken into account in the design of compression chord members. In this case the moments produced by the eccentricity should be distributed between the compression chord members on each side of the joint, on the basis of their relative stiffness coefficients $I/L$, where $L$ is the system length of the member, measured between panel points.

(7) When the eccentricities are outside the limits given in 5.1.5(5), the moments resulting from the eccentricities should be taken into account in the design of the joints [AC2] and the members [AC2]. In this case the moments produced by the eccentricity should be distributed between all the members meeting at the joint, on the basis of their relative stiffness coefficients $I/L$.

(8) The stresses in a chord resulting from moments taken into account in the design of the chord, should also be taken into account in determining the factors $k_m$, $k_n$ and $k_p$ used in the design of the joints, see Table 7.2 to Table 7.5, Table 7.10 and Table 7.12 to Table 7.14.

(9) The cases where moments should be taken into account are summarized in Table 5.3.

![[images/en1993_1_8_fig53.png]]

*Figure 5.3: Eccentricity of joints*

**Table 5.3 Allowance for bending moments**

| Type of component | Source of the bending moment: Secondary effects | Source of the bending moment: Transverse loading | Source of the bending moment: Eccentricity |
|---|---|---|---|
| Compression chord | Not if 5.1.5(3) is satisfied | Yes | Yes |
| Tension chord | Not if 5.1.5(3) is satisfied | Yes | [AC2] Not if 5.1.5(3) and (5) are satisfied |
| Brace member | Not if 5.1.5(3) is satisfied | Yes | Not if 5.1.5(3) and (5) are satisfied |
| Joint | Not if 5.1.5(3) is satisfied | Yes | Not if 5.1.5(3) and (5) are satisfied [AC2] |

## 5.2 Classification of joints

### 5.2.1 General

(1) The details of all joints should fulfil the assumptions made in the relevant design method, without adversely affecting any other part of the structure.

(2) Joints may be classified by their stiffness (see 5.2.2) and by their strength (see 5.2.3).

NOTE: The National Annex may give additional information on the classification of joints by their stiffness and strength to that given in 5.2.2.1(2).

### 5.2.2 Classification by stiffness

#### 5.2.2.1 General

(1) A joint may be classified as rigid, nominally pinned or semi-rigid according to its rotational stiffness, by comparing its initial rotational stiffness $S_{j,ini}$ with the classification boundaries given in 5.2.2.5.

NOTE: Rules for the determination of $S_{j,ini}$ for joints connecting H or I sections are given in 6.3.1. Rules for the determination of $S_{j,ini}$ for joints connecting hollow sections are not given in this Standard.

(2) A joint may be classified on the basis of experimental evidence, experience of previous satisfactory performance in similar cases or by calculations based on test evidence.

#### 5.2.2.2 Nominally pinned joints

(1) A nominally pinned joint should be capable of transmitting the internal forces, without developing significant moments which might adversely affect the members or the structure as a whole.

(2) A nominally pinned joint should be capable of accepting the resulting rotations under the design loads.

#### 5.2.2.3 Rigid joints

(1) Joints classified as rigid may be assumed to have sufficient rotational stiffness to justify analysis based on full continuity.

#### 5.2.2.4 Semi-rigid joints

(1) A joint which does not meet the criteria for a rigid joint or a nominally pinned joint should be classified as a semi-rigid joint.

NOTE: Semi-rigid joints provide a predictable degree of interaction between members, based on the design moment-rotation characteristics of the joints.

(2) Semi-rigid joints should be capable of transmitting the internal forces and moments.

#### 5.2.2.5 Classification boundaries

(1) Classification boundaries for joints other than column bases are given in 5.2.2.1(1) and Figure 5.4.

![[images/en1993_1_8_fig54.png]]

*Figure 5.4: Classification of joints by stiffness*

Key:
- $K_b$ is the mean value of $I_b/L_b$ for all the beams at the top of that storey;
- $K_c$ is the mean value of $I_c/L_c$ for all the columns in that storey;
- $I_b$ is the second moment of area of a beam;
- $I_c$ is the second moment of area of a column;
- $L_b$ is the span of a beam (centre-to-centre of columns);
- $L_c$ is the storey height of a column.

(2) Column bases may be classified as rigid provided the following conditions are satisfied:

- in frames where the bracing system reduces the horizontal displacement by at least 80 % and where the effects of deformation may be neglected:
  - if $\bar{\lambda}_0 \le 0,5$; ... (5.2a)
  - if $0,5 < \bar{\lambda}_0 < 3,93$ and $S_{j,ini} \ge 7(2\bar{\lambda}_0 - 1)EI_c/L_c$; ... (5.2b)
  - if $\bar{\lambda}_0 \ge 3,93$ and $S_{j,ini} \ge 48\,EI_c/L_c$; ... (5.2c)
- otherwise if $S_{j,ini} \ge 30\,EI_c/L_c$. ... (5.2d)

where:

$\bar{\lambda}_0$ is the slenderness of a column in which both ends are assumed to be pinned;

$I_c$, $L_c$ are as given in Figure 5.4.

### 5.2.3 Classification by strength

#### 5.2.3.1 General

(1) A joint may be classified as full-strength, nominally pinned or partial strength by comparing its design moment resistance $M_{j,Rd}$ with the design moment resistances of the members that it connects. When classifying joints, the design resistance of a member should be taken as that member adjacent to the joint.

#### 5.2.3.2 Nominally pinned joints

(1) A nominally pinned joint should be capable of transmitting the internal forces, without developing significant moments which might adversely affect the members or the structure as a whole.

(2) A nominally pinned joint should be capable of accepting the resulting rotations under the design loads.

(3) A joint may be classified as nominally pinned if its design moment resistance $M_{j,Rd}$ is not greater than 0,25 times the design moment resistance required for a full-strength joint, provided that it also has sufficient rotation capacity.

#### 5.2.3.3 Full-strength joints

(1) The design resistance of a full strength joint should be not less than that of the connected members.

(2) A joint may be classified as full-strength if it meets the criteria given in Figure 5.5.

![[images/en1993_1_8_fig55.png]]

*Figure 5.5: Full-strength joints*

Key:
- $M_{b,pl,Rd}$ is the design plastic moment resistance of a beam;
- $M_{c,pl,Rd}$ is the design plastic moment resistance of a column.

#### 5.2.3.4 Partial-strength joints

(1) A joint which does not meet the criteria for a full-strength joint or a nominally pinned joint should be classified as a partial-strength joint.

## 5.3 Modelling of beam-to-column joints

(1) To model the deformational behaviour of a joint, account should be taken of the shear deformation of the web panel and the rotational deformation of the connections.

(2) Joint configurations should be designed to resist the internal bending moments $M_{b1,Ed}$ and $M_{b2,Ed}$, normal forces $N_{b1,Ed}$ and $N_{b2,Ed}$ and shear forces $V_{b1,Ed}$ and $V_{b2,Ed}$ applied to the joints by the connected members, see Figure 5.6.

(3) The resulting shear force $V_{wp,Ed}$ in the web panel should be obtained using:

$$V_{wp,Ed} = (M_{b1,Ed} - M_{b2,Ed})/z - (V_{c1,Ed} - V_{c2,Ed})/2 \tag{5.3}$$

where:

$z$ is the lever arm, see 6.2.7.

(4) To model a joint in a way that closely reproduces the expected behaviour, the web panel in shear and each of the connections should be modelled separately, taking account of the internal moments and forces in the members, acting at the periphery of the web panel, see Figure 5.6(a) and Figure 5.7.

(5) As a simplified alternative to 5.3(4), a single-sided joint configuration may be modelled as a single joint, and a double-sided joint configuration may be modelled as two separate but inter-acting joints, one on each side. As a consequence a double-sided beam-to-column joint configuration has two moment-rotation characteristics, one for the right-hand joint and another for the left-hand joint.

(6) In a double-sided, beam-to-column joint each joint should be modelled as a separate rotational spring, as shown in Figure 5.8, in which each spring has a moment-rotation characteristic that takes into account the behaviour of the web panel in shear as well as the influence of the relevant connections.

(7) When determining the design moment resistance and rotational stiffness for each of the joints, the possible influence of the web panel in shear should be taken into account by means of the transformation parameters $\beta_1$ and $\beta_2$, where:

$\beta_1$ is the value of the transformation parameter $\beta$ for the right-hand side joint;

$\beta_2$ is the value of the transformation parameter $\beta$ for the left-hand side joint.

NOTE: The transformation parameters $\beta_1$ and $\beta_2$ are used directly in 6.2.7.2(7) and 6.3.2(1). They are also used in 6.2.6.2(1) and 6.2.6.3(4) in connection with Table 6.3 to obtain the reduction factor $\omega$ for shear.

(8) Approximate values for $\beta_1$ and $\beta_2$ based on the values of the beam moments $M_{b1,Ed}$ and $M_{b2,Ed}$ at the periphery of the web panel, see Figure 5.6(a), may be obtained from Table 5.4.

![[images/en1993_1_8_fig56.png]]

*Figure 5.6: Forces and moments acting on the joint*

![[images/en1993_1_8_fig57.png]]

*Figure 5.7: Forces and moments acting on the web panel at the connections*

![[images/en1993_1_8_fig58.png]]

*Figure 5.8: Modelling the joint*

(9) As an alternative to 5.3(8), more accurate values of $\beta_1$ and $\beta_2$ based on the values of the beam moments $M_{j,b1,Ed}$ and $M_{j,b2,Ed}$ at the intersection of the member centrelines, may be determined from the simplified model shown in Figure 5.6(b) as follows:

$$\beta_1 = \left|1 - M_{j,b2,Ed} / M_{j,b1,Ed}\right| \le 2 \tag{5.4a}$$

$$\beta_2 = \left|1 - M_{j,b1,Ed} / M_{j,b2,Ed}\right| \le 2 \tag{5.4b}$$

where:

$M_{j,b1,Ed}$ is the moment at the intersection from the right hand beam;

$M_{j,b2,Ed}$ is the moment at the intersection from the left hand beam.

(10) In the case of an unstiffened double-sided beam-to-column joint configuration in which the depths of the two beams are not equal, the actual distribution of shear stresses in the column web panel should be taken into account when determining the design moment resistance.

**Table 5.4: Approximate values for the transformation parameter $\beta$**

| Type of joint configuration | Action | Value of $\beta$ |
|---|---|---|
| ![[images/en1993_1_8_sch54_type1.png]] | $M_{b1,Ed}$ | $\beta \approx 1$ |
| ![[images/en1993_1_8_sch54_type2.png]] | $M_{b1,Ed} = M_{b2,Ed}$<br>$M_{b1,Ed} / M_{b2,Ed} > 0$<br>$M_{b1,Ed} / M_{b2,Ed} < 0$<br>$M_{b1,Ed} + M_{b2,Ed} = 0$ | $\beta = 0$ $^{*)}$<br>$\beta \approx 1$<br>$\beta \approx 2$<br>$\beta \approx 2$ |

$^{*)}$ In this case the value of $\beta$ is the exact value rather than an approximation.

> Текст перенесен и сверен по растрам страниц PDF 52–61 (печатные с. 50–59); рисунки 5.1–5.8 и графическая таблица 5.4 вырезаны из растра PDF 53–61 при 300 dpi (2026-12-24). [[_Состояние сверки EN 1993-1-8-2005|Состояние сверки]].
