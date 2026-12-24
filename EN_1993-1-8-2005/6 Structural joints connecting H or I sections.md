# 6 Structural joints connecting H or I sections

## 6.1 General

### 6.1.1 Basis

(1) This section contains design methods to determine the structural properties of joints in frames of any type. To apply these methods, a joint should be modelled as an assembly of basic components, see 1.4(1).

(2) The basic components used in this Standard are identified in Table 6.1 and their properties should be determined in accordance with the provisions given in this Standard. Other basic components may be used provided their properties are based on tests or analytical and numerical methods supported by tests, see EN 1990.

NOTE: The design methods for basic joint components given in this Standard are of general application and can also be applied to similar components in other joint configurations. However the specific design methods given for determining the design moment resistance, rotational stiffness and rotation capacity of a joint are based on an assumed distribution of internal forces for joint configurations indicated in Figure 1.2. For other joint configurations, design methods for determining the design moment resistance, rotational stiffness and rotation capacity should be based on appropriate assumptions for the distribution of internal forces.

### 6.1.2 Structural properties

#### 6.1.2.1 Design moment-rotation characteristic

(1) A joint may be represented by a rotational spring connecting the centre lines of the connected members at the point of intersection, as indicated in Figure 6.1(a) and (b) for a single-sided beam-to-column joint configuration. The properties of the spring can be expressed in the form of a design moment-rotation characteristic that describes the relationship between the bending moment $M_{j,Ed}$ applied to a joint and the corresponding rotation $\phi_{Ed}$ between the connected members. Generally the design moment-rotation characteristic is non-linear as indicated in Figure 6.1(c).

(2) A design moment-rotation characteristic, see Figure 6.1(c) should define the following three main structural properties:

- moment resistance;
- rotational stiffness;
- rotation capacity.

NOTE: In certain cases the actual moment-rotation behaviour of a joint includes some rotation due to such effects as bolt slip, lack of fit and, in the case of column bases, foundation-soil interactions. This can result in a significant amount of initial hinge rotation that may need to be included in the design moment-rotation characteristic.

(3) The design moment-rotation characteristics of a beam-to-column joint should be consistent with the assumptions made in the global analysis of the structure and with the assumptions made in the design of the members, see EN 1993-1-1.

(4) The design moment-rotation characteristic for joints and column bases of I and H sections as obtained from 6.3.1(4) may be assumed to satisfy the requirements of 5.1.1(4) for simplifying this characteristic for global analysis purposes.

#### 6.1.2.2 Design Moment resistance

(1) The design moment resistance $M_{j,Rd}$, which is equal to the maximum moment of the design moment-rotation characteristic, see Figure 6.1(c), should be taken as that given by 6.1.3(4)

#### 6.1.2.3 Rotational stiffness

(1) The rotational stiffness $S_j$, which is the secant stiffness as indicated in Figure 6.1(c), should be taken as that given by 6.3.1(4). For a design moment-rotation characteristic this definition of $S_j$ applies up to the rotation $\phi_{Xd}$ at which $M_{j,Ed}$ first reaches $M_{j,Rd}$, but not for larger rotations, see Figure 6.1(c). The initial rotational stiffness $S_{j,ini}$, which is the slope of the elastic range of the design moment-rotation characteristic, should be taken as that given by 6.1.3(4).

#### 6.1.2.4 Rotation capacity

(1) The design rotation capacity $\phi_{Cd}$ of a joint, which is equal to the maximum rotation of the design moment-rotation characteristic, see Figure 6.1(c), should be taken as that given by 6.1.3(4).

![[images/en1993_1_8_fig61.png]]

*Figure 6.1: Design moment-rotation characteristic for a joint*

### 6.1.3 Basic components of a joint

(1) The design moment-rotation characteristic of a joint should depend on the properties of its basic components, which should be among those identified in 6.1.3(2).

(2) The basic joint components should be those identified in Table 6.1, together with the reference to the application rules which should be used for the evaluation of their structural properties.

(3) Certain joint components may be reinforced. Details of the different methods of reinforcement are given in 6.2.4.3 and 6.2.6.

(4) The relationships between the properties of the basic components of a joint and the structural properties of the joint should be those given in the following clauses:

- for moment resistance in 6.2.7 and 6.2.8;
- for rotational stiffness in 6.3.1;
- for rotation capacity in 6.4.

**Table 6.1: Basic joint components**

| No | Component | Scheme | Design Resistance | Stiffness coefficient | Rotation capacity |
|---|---|---|---|---|---|
| 1 | Column web panel in shear | ![[images/en1993_1_8_sch61_1.png]] | 6.2.6.1 | 6.3.2 | 6.4.2 and 6.4.3 |
| 2 | Column web In transverse compression | ![[images/en1993_1_8_sch61_2.png]] | 6.2.6.2 | 6.3.2 | 6.4.2 and 6.4.3 |
| 3 | Column web in transverse tension | ![[images/en1993_1_8_sch61_3.png]] | 6.2.6.3 | 6.3.2 | 6.4.2 and 6.4.3 |
| 4 | Column flange in bending | ![[images/en1993_1_8_sch61_4.png]] | 6.2.6.4 | 6.3.2 | 6.4.2 and 6.4.3 |
| 5 | End-plate in bending | ![[images/en1993_1_8_sch61_5.png]] | 6.2.6.5 | 6.3.2 | 6.4.2 |
| 6 | Flange cleat in bending | ![[images/en1993_1_8_sch61_6.png]] | 6.2.6.6 | 6.3.2 | 6.4.2 |
| 7 | Beam or column flange and web in compression | ![[images/en1993_1_8_sch61_7.png]] | 6.2.6.7 | 6.3.2 | $^{*)}$ |
| 8 | Beam web in tension | ![[images/en1993_1_8_sch61_8.png]] | 6.2.6.8 | 6.3.2 | $^{*)}$ |
| 9 | Plate in tension or compression | ![[images/en1993_1_8_sch61_9.png]] | in tension:<br>- EN 1993-1-1<br>in compression:<br>- EN 1993-1-1 | 6.3.2 | $^{*)}$ |
| 10 | Bolts in tension | ![[images/en1993_1_8_sch61_10.png]] | With column flange:<br>- 6.2.6.4<br>with end-plate:<br>- 6.2.6.5<br>with flange cleat:<br>- 6.2.6.6 | 6.3.2 | [AC2] 6.4.2 [AC2] |
| 11 | Bolts in shear | ![[images/en1993_1_8_sch61_11.png]] | 3.6 | 6.3.2 | 6.4.2 |
| 12 | Bolts in bearing (on beam flange, column flange, end-plate or cleat) | ![[images/en1993_1_8_sch61_12.png]] | 3.6 | 6.3.2 | $^{*)}$ |
| 13 | Concrete in compression including grout |  | 6.2.6.9 | 6.3.2 | $^{*)}$ |
| 14 | Base plate in bending under compression |  | 6.2.6.10 | 6.3.2 | $^{*)}$ |
| 15 | Base plate in bending under tension |  | 6.2.6.11 | 6.3.2 | $^{*)}$ |
| 16 | Anchor bolts in tension |  | 6.2.6.12 | 6.3.2 | $^{*)}$ |
| 17 | Anchor bolts in shear |  | 6.2.2 | $^{*)}$ | $^{*)}$ |
| 18 | Anchor bolts in bearing |  | 6.2.2 | $^{*)}$ | $^{*)}$ |
| 19 | Welds |  | 4 | 6.3.2 | $^{*)}$ |
| 20 | Haunched beam | ![[images/en1993_1_8_sch61_20.png]] | 6.2.6.7 | 6.3.2 | $^{*)}$ |

$^{*)}$ No information available in this part.

## 6.2 Design Resistance

### 6.2.1 Internal forces

(1) The stresses due to the internal forces and moments in a member may be assumed not to affect the design resistances of the basic components of a joint, except as specified in 6.2.1(2) and 6.2.1(3).

(2) The longitudinal stress in a column should be taken into account when determining the design resistance of the column web in compression, see 6.2.6.2(2).

(3) The shear in a column web panel should be taken into account when determining the design resistance of the following basic components:

- column web in transverse compression, see 6.2.6.2;
- column web in transverse tension, see 6.2.6.3.

### 6.2.2 Shear forces

(1) In welded connections, and in bolted connections with end-plates, the welds connecting the beam web should be designed to transfer the shear force from the connected beam to the joint, without any assistance from the welds connecting the beam flanges.

(2) In bolted connections with end-plates, the design resistance of each bolt-row to combined shear and tension should be verified using the criterion given in Table 3.4, taking into account the total tensile force in the bolt, including any force due to prying action.

NOTE: As a simplification, bolts required to resist in tension may be assumed to provide their full design resistance in tension when it can be shown that the design shear force does not exceed the sum of:
a) the total design shear resistance of those bolts that are not required to resist tension and;
b) (0,4/1,4) times the total design shear resistance of those bolts that are also required to resist tension.

(3) In bolted connections with angle flange cleats, the cleat connecting the compression flange of the beam may be assumed to transfer the shear force in the beam to the column, provided that:

- the gap $g$ between the end of the beam and the face of the column does not exceed the thickness $t_a$ of the angle cleat;
- the force does not exceed the design shear resistance of the bolts connecting the cleat to the column;
- the web of the beam satisfies the requirement given in EN 1993-1-5, section 6.

(4) The design shear resistance of a joint may be derived from the distribution of internal forces within that joint, and the design resistances of its basic components to these forces, see Table 6.1.

(5) In base plates if no special elements for resisting shear are provided, such as block or bar shear connectors, it should be demonstrated [AC2] that the design friction resistance of the base plate, see 6.2.2(6), and, in cases where the bolt holes are not oversized, the design shear resistance of the anchor bolts, see 6.2.2(7), added up is sufficient [AC2] to transfer the design shear force. The design bearing resistance of the block or bar shear connectors with respect to the concrete should be checked according to EN 1992.

(6) In a column base the design friction resistance $F_{f,Rd}$ between base plate and grout should be derived as follows:

$$F_{f,Rd} = C_{f,d}\,N_{c,Ed} \tag{6.1}$$

where:

$C_{f,d}$ is the coefficient of friction between base plate and grout layer. The following values may be used:

- for sand-cement mortar $\quad C_{f,d} = 0,20$ ;
- for other types of grout the coefficient of friction $C_{f,d}$ should be determined by testing in accordance with EN 1990, Annex D;

$N_{c,Ed}$ is the design value of the normal compressive force in the column.

NOTE: If the column is loaded by a tensile normal force, $F_{f,Rd} = 0$.

(7) In a column base the design shear resistance of an anchor bolt $F_{vb,Rd}$ should be taken as the smaller of $F_{1,vb,Rd}$ and $F_{2,vb,Rd}$ where:

- $F_{1,vb,Rd}$ is the design shear resistance of the anchor bolt, see 3.6.1

- [AC2] $$F_{2,vb,Rd} = \frac{\alpha_b f_{ub} A_s}{\gamma_{M2}} \tag{6.2}$$ [AC2]

where:

$\alpha_b = 0,44 - 0,0003 f_{yb}$

$f_{yb}$ is the yield strength of the anchor bolt, where $235\ \text{N/mm}^2 \le f_{yb} \le 640\ \text{N/mm}^2$

(8) [AC2] The design shear resistance $F_{v,Rd}$ between a column base plate and a grout layer [AC2] should be derived as follows:

$$F_{v,Rd} = F_{f,Rd} + n F_{vb,Rd} \tag{6.3}$$

where:

$n$ is the number of anchor bolts in the base plate.

(9) The concrete and reinforcement used in the base should be designed in accordance with EN 1992.

### 6.2.3 Bending moments

(1) The design moment resistance of any joint may be derived from the distribution of internal forces within that joint and the design resistances of its basic components to these forces, see Table 6.1.

(2) Provided that the axial force $N_{Ed}$ in the connected member does not exceed 5% of the design resistance $N_{pl,Rd}$ of its cross-section, the design moment resistance $M_{j,Rd}$ of a beam-to-column joint or beam splice may be determined using the method given in 6.2.7.

(3) The design moment resistance $M_{j,Rd}$ of a column base may be determined using the method given in 6.2.8.

(4) In all joints, the sizes of the welds should be such that the design moment resistance of the joint $M_{j,Rd}$ is always limited by the design resistance of its other basic components, and not by the design resistance of the welds.

(5) In a beam-to-column joint or beam splice in which a plastic hinge is required to form and rotate under any relevant load case, the welds should be designed to resist the effects of a moment at least equal to the smaller of:

- the design plastic moment resistance of the connected member $M_{pl,Rd}$
- $\alpha$ times the design moment resistance of the joint $M_{j,Rd}$

where:

$\alpha = 1,4$ - for frames in which the bracing system satisfies the criterion (5.1) in EN 1993-1-1 clause 5.2.1(3) with respect to sway;

$\alpha = 1,7$ - for all other cases.

(6) In a bolted connection with more than one bolt-row in tension, as a simplification the contribution of any bolt-row may be neglected, provided that the contributions of all other bolt-rows closer to the centre of compression are also neglected.

### 6.2.4 Equivalent T-stub in tension

#### 6.2.4.1 General

(1) In bolted connections an equivalent T-stub in tension may be used to model the design resistance of the following basic components:

- column flange in bending;
- end-plate in bending;
- flange cleat in bending;
- base plate in bending under tension.

(2) Methods for modelling these basic components as equivalent T-stub flanges, including the values to be used for $e_{min}$, $l_{eff}$ and $m$, are given in 6.2.6.

(3) The possible modes of failure of the flange of an equivalent T-stub may be assumed to be similar to those expected to occur in the basic component that it represents.

(4) The total effective length $\sum l_{eff}$ of an equivalent T-stub, see Figure 6.2, should be such that the design resistance of its flange is equivalent to that of the basic joint component that it represents.

NOTE: The effective length of an equivalent T-stub is a notional length and does not necessarily correspond to the physical length of the basic joint component that it represents.

(5) The design tension resistance of a T-stub flange should be determined from Table 6.2.

NOTE: Prying effects are implicitly taken into account when determining the design tension resistance according to Table 6.2.

(6) In cases where prying forces may develop, see Table 6.2, the design tension resistance of a T-stub flange $F_{T,Rd}$ should be taken as the smallest value for the three possible failure modes 1, 2 and 3.

(7) In cases where prying forces may not develop the design tension resistance of a T-stub flange $F_{T,Rd}$ should be taken as the smallest value for the two possible failure modes according to Table 6.2.

![[images/en1993_1_8_fig62.png]]

*Figure 6.2: Dimensions of an equivalent T-stub flange*

**Table 6.2: Design Resistance $F_{T,Rd}$ of a T-stub flange**

| Mode | Method 1 (prying forces may develop, i.e. $L_b \le L_b^{*}$) | Method 2 (alternative method) (prying forces may develop, i.e. $L_b \le L_b^{*}$) | No prying forces |
|---|---|---|---|
| Mode 1 — without backing plates | $F_{T,1,Rd} = \dfrac{4M_{pl,1,Rd}}{m}$ | $F_{T,1,Rd} = \dfrac{(8n - 2e_w)M_{pl,1,Rd}}{2mn - e_w(m+n)}$ | $F_{T,1-2,Rd} = \dfrac{2M_{pl,1,Rd}}{m}$ |
| Mode 1 — with backing plates | $F_{T,1,Rd} = \dfrac{4M_{pl,1,Rd} + 2M_{bp,Rd}}{m}$ | $F_{T,1,Rd} = \dfrac{(8n - 2e_w)M_{pl,1,Rd} + 4nM_{bp,Rd}}{2mn - e_w(m+n)}$ | $F_{T,1-2,Rd} = \dfrac{2M_{pl,1,Rd}}{m}$ |
| Mode 2 | $F_{T,2,Rd} = \dfrac{2M_{pl,2,Rd} + n\sum F_{t,Rd}}{m+n}$ | | |
| Mode 3 | $F_{T,3,Rd} = \sum F_{t,Rd}$ | | |

Mode 1: Complete yielding of the flange

Mode 2: Bolt failure with yielding of the flange

Mode 3: Bolt failure

$L_b$ &nbsp; is - the bolt elongation length, taken equal to the grip length (total thickness of material and washers), plus half the sum of the height of the bolt head and the height of the nut or
- the anchor bolt elongation length, taken equal to the sum of 8 times the nominal bolt diameter, the grout layer, the plate thickness, the washer and half the height of the nut

[AC2] $L_b^{*} = \dfrac{8,8\,m^3 A_s n_b}{\sum l_{eff,1} t_f^3}$ [AC2]

$F_{T,Rd}$ &nbsp; is the design tension resistance of a T-stub flange

$Q$ &nbsp; is the prying force

$M_{pl,1,Rd} = 0,25\sum l_{eff,1} t_f^2 f_y / \gamma_{M0}$

$M_{pl,2,Rd} = 0,25\sum l_{eff,2} t_f^2 f_y / \gamma_{M0}$

$M_{bp,Rd} = 0,25\sum l_{eff,1} t_{bp}^2 f_{y,bp} / \gamma_{M0}$

$n = e_{min}$ &nbsp; but &nbsp; $n \le 1,25m$

[AC2] $n_b$ &nbsp; is the number of bolt rows (with 2 bolts per row) [AC2]

$F_{t,Rd}$ &nbsp; is the design tension resistance of a bolt, see Table 3.4;

$\sum F_{t,Rd}$ &nbsp; is the total value of $F_{t,Rd}$ for all the bolts in the T-stub;

$\sum l_{eff,1}$ &nbsp; is the value of $\sum l_{eff}$ for mode 1;

$\sum l_{eff,2}$ &nbsp; is the value of $\sum l_{eff}$ for mode 2;

$e_{min}$, $m$ and $t_f$ are as indicated in Figure 6.2.

$f_{y,bp}$ &nbsp; is the yield strength of the backing plates;

$t_{bp}$ &nbsp; is the thickness of the backing plates;

$e_w = d_w/4$;

$d_w$ &nbsp; is the diameter of the washer, or the width across points of the bolt head or nut, as relevant.

![[images/en1993_1_8_sch62.png]]

**NOTE 1:** In bolted beam-to-column joints or beam splices it may be assumed that prying forces will develop.

**NOTE 2:** In method 2, the force applied to the T-stub flange by a bolt is assumed to be uniformly distributed under the washer, the bolt head or the nut, as appropriate, see figure, instead of concentrated at the centre-line of the bolt. This assumption leads to a higher value for mode 1, but leaves the values for $F_{T,1-2,Rd}$ and modes 2 and 3 unchanged.

#### 6.2.4.2 Individual bolt-rows, bolt-groups and groups of bolt-rows

(1) Although in an actual T-stub flange the forces at each bolt-row are generally equal, when an equivalent T-stub flange is used to model a basic component listed in 6.2.4.1(1), allowance should be made for the different in forces at each bolt-row.

(2) When using the equivalent T-stub approach to model a group of bolt rows it may be necessary to divide the group into separate bolt-rows and use an equivalent T-stub to model each separate bolt-row.

(3) When using the T-stub approach to model a group of bolt rows the following conditions should be satisfied:

a) the force at each bolt-row should not exceed the design resistance determined considering only that individual bolt-row;

b) the total force on each group of bolt-rows, comprising two or more adjacent bolt-rows within the same bolt-group, should not exceed the design resistance of that group of bolt-rows.

(4) When determining the design tension resistance of a basic component represented by an equivalent T-stub flange, the following parameters should be calculated:

a) the design resistance of an individual bolt-row, determined considering only that bolt-row;

b) the contribution of each bolt-row to the design resistance of two or more adjacent bolt-rows within a bolt-group, determined considering only those bolt-rows.

(5) In the case of an individual bolt-row $\sum l_{eff}$ should be taken as equal to the effective length $l_{eff}$ tabulated in 6.2.6 for that bolt-row taken as an individual bolt-row.

(6) In the case of a group of bolt-rows $\sum l_{eff}$ should be taken as the sum of the effective lengths $l_{eff}$ tabulated in 6.2.6 for each relevant bolt-row taken as part of a bolt-group.

#### 6.2.4.3 Backing plates

(1) Backing plates may be used to reinforce a column flange in bending as indicated in Figure 6.3.

(2) Each backing plate should extend at least to the edge of the column flange, and to within 3 mm of the toe of the root radius or of the weld.

(3) The backing plate should extend beyond the furthermost bolt rows active in tension as defined in Figure 6.3.

(4) Where backing plates are used, the design resistance of the T-stub $F_{T,Rd}$ should be determined using the method given in Table 6.2.

![[images/en1993_1_8_fig63.png]]

*Figure 6.3: Column flange with backing plates*

### 6.2.5 Equivalent T-stub in compression

(1) In steel-to-concrete joints, the flange of an equivalent T-stub in compression may be used to model the design resistances for the combination of the following basic components:

- the steel base plate in bending under the bearing pressure on the foundation;
- the concrete and/or grout joint material in bearing.

(2) The total effective length $l_{eff}$ and the total effective width $b_{eff}$ of an equivalent T-stub should be such that the design compression resistance of the T-stub is equivalent to that of the basic joint component it represents.

NOTE: [AC2] The values for the effective length and the effective width of an equivalent T-stub are notional values for these lengths [AC2] and may differ to the physical dimensions of the basic joint component it represents.

(3) The design compression resistance of a T-stub flange $F_{C,Rd}$ should be determined as follows:

$$F_{C,Rd} = f_{jd}\,b_{eff}\,l_{eff} \tag{6.4}$$

where:

$b_{eff}$ is the effective width of the T-stub flange, see 6.2.5(5) and 6.2.5(6)

$l_{eff}$ is the effective length of the T-stub flange, see 6.2.5(5) and 6.2.5(6)

$f_{jd}$ is the design bearing strength of the joint, see 6.2.5(7)

(4) The forces transferred through a T-stub should be assumed to spread uniformly as shown in Figure 6.4(a) and (b). The pressure on the resulting bearing area should not exceed the design bearing strength $f_{jd}$ and the additional bearing width, $c$, should not exceed:

$$c = t\,[f_y / (3\,f_{jd}\,\gamma_{M0})]^{0,5} \tag{6.5}$$

where:

$t$ is the thickness of the T-stub flange;
$f_y$ is the yield strength of the T-stub flange.

(5) Where the projection of the physical length of the basic joint component represented by the T-stub is less than $c$, the effective area should be taken as indicated in Figure 6.4(a)

(6) Where the projection of the physical length of the basic joint component represented by the T-stub exceeds $c$ on any side, the part of the additional projection beyond the width $c$ should be neglected, see Figure 6.4(b).

![[images/en1993_1_8_fig64.png]]

*Figure 6.4: Area of equivalent T-stub in compression*

(7) The design bearing strength of the joint $f_{jd}$ should be determined from:

$$f_{jd} = \beta_j\,F_{Rdu} / (b_{eff}\,l_{eff}) \tag{6.6}$$

where:

$\beta_j$ is the foundation joint material coefficient, which may be taken as 2/3 provided that the characteristic strength of the grout is not less than 0,2 times the characteristic strength of the concrete foundation and the thickness of the grout is not greater than 0,2 times the smallest width of the steel base plate. In cases where the thickness of the grout is more than 50 mm, the characteristic strength of the grout should be at least the same as that of the concrete foundation.

$F_{Rdu}$ is the concentrated design resistance force given in EN 1992, where $A_{c0}$ is to be taken as ($b_{eff}\ l_{eff}$).

### 6.2.6 Design Resistance of basic components

#### 6.2.6.1 Column web panel in shear

(1) The design methods given in 6.2.6.1(2) to 6.2.6.1(14) are valid provided the column web slenderness satisfies the condition [AC2] $d_c/t_w \le 69\varepsilon$ [AC2]

(2) For a single-sided joint, or for a double-sided joint in which the beam depths are similar, the design plastic shear resistance $V_{wp,Rd}$ of an unstiffened column web panel, subject to a design shear force $V_{wp,Ed}$, see 5.3(3), should be obtained using:

$$V_{wp,Rd} = \frac{0,9\,f_{y,vc}\,A_{vc}}{\sqrt{3}\,\gamma_{M0}} \tag{6.7}$$

where:

$A_{vc}$ is the shear area of the column, see EN 1993-1-1.

(3) The design shear resistance may be increased by the use of stiffeners or supplementary web plates.

(4) Where transverse web stiffeners are used in both the compression zone and the tension zone, the design plastic shear resistance of the column web panel $V_{wp,Rd}$ may be increased by $V_{wp,add,Rd}$ given by:

$$V_{wp,add,Rd} = \frac{4\,M_{pl,fc,Rd}}{d_s} \quad \text{but} \quad V_{wp,add,Rd} \le \frac{2\,M_{pl,fc,Rd} + 2\,M_{pl,st,Rd}}{d_s} \tag{6.8}$$

where:

$d_s$ is the distance between the centrelines of the stiffeners;

$M_{pl,fc,Rd}$ is the design plastic moment resistance of a column flange

$M_{pl,st,Rd}$ is the design plastic moment resistance of a stiffener.

NOTE: In welded joints, the transverse stiffeners should be aligned with the corresponding beam flange.

(5) When diagonal web stiffeners are used the design plastic shear resistance of a column web should be determined according to EN 1993-1-1.

NOTE: In double-sided beam-to-column joint configurations without diagonal stiffeners on the column webs, the two beams are assumed to have similar depths.

(6) Where a column web is reinforced by adding a supplementary web plate, see Figure 6.5, the shear area $A_{vc}$ may be increased by $b_s t_{w,c}$. If a further supplementary web plate is added on the other side of the web, no further increase of the shear area should be made.

(7) Supplementary web plates may also be used to increase the rotational stiffness of a joint by increasing the stiffness of the column web in shear, compression or tension, see 6.3.2(1).

(8) The steel grade of the supplementary web plate should be equal to that of the column.

(9) The width $b_s$ should be such that the supplementary web plate extends at least to the toe of the root radius or of the weld.

(10) The length $l_s$ should be such that the supplementary web plate extends throughout the effective width of the web in tension and compression, see Figure 6.5.

(11) The thickness $t_s$ of the supplementary web plate should be not less than the column web thickness $t_{wc}$.

(12) The welds between the supplementary web plate and profile should be designed to resist the applied design forces.

(13) The width $b_s$ of a supplementary web plate should be less than $40\varepsilon t_s$.

(14) Discontinuous welds may be used in non corrosive environments.

![[images/en1993_1_8_fig65.png]]

*Figure 6.5: Examples of supplementary web plates*

#### 6.2.6.2 Column web in transverse compression

(1) The design resistance of an unstiffened column web subject to transverse compression should be determined from:

$$F_{c,wc,Rd} = \frac{\omega\,k_{wc}\,b_{eff,c,wc}\,t_{wc}\,f_{y,wc}}{\gamma_{M0}} \quad \text{but} \quad F_{c,wc,Rd} \le \frac{\omega\,k_{wc}\,\rho\,b_{eff,c,wc}\,t_{wc}\,f_{y,wc}}{\gamma_{M1}} \tag{6.9}$$

where:

$\omega$ is a reduction factor to allow for the possible effects of interaction with shear in the column web panel according to Table 6.3;

$b_{eff,c,wc}$ is the effective width of column web in compression:

- for a welded connection:

$$b_{eff,c,wc} = t_{fb} + 2\sqrt{2}\,a_b + 5(t_{fc} + s) \tag{6.10}$$

$a_c$, $r_c$ and $a_b$ are as indicated in Figure 6.6.

- for bolted end-plate connection:

$$b_{eff,c,wc} = t_{fb} + 2\sqrt{2}\,a_p + 5(t_{fc} + s) + s_p \tag{6.11}$$

$s_p$ is the length obtained by dispersion at 45° through the end-plate (at least $t_p$ and, provided that the length of end-plate below the flange is sufficient, up to $2t_p$).

- for bolted connection with angle flange cleats:

$$b_{eff,c,wc} = 2t_a + 0,6r_a + 5(t_{fc} + s) \tag{6.12}$$

- for a rolled I or H section column: $\quad s = r_c$
- for a welded I or H section column: $\quad s = \sqrt{2}\,a_c$

$\rho$ is the reduction factor for plate buckling:

- if $\bar{\lambda}_p \le 0,72$: $\quad \rho = 1,0 \tag{6.13a}$

- if $\bar{\lambda}_p > 0,72$: $\quad \rho = (\bar{\lambda}_p - 0,2)/\bar{\lambda}_p^2 \tag{6.13b}$

$\bar{\lambda}_p$ is the plate slenderness:

$$\bar{\lambda}_p = 0,932\sqrt{\frac{b_{eff,c,wc}\,d_{wc}\,f_{y,wc}}{E\,t_{wc}^2}} \tag{6.13c}$$

- for a rolled I or H section column: $\quad d_{wc} = h_c - 2(t_{fc} + r_c)$
- for a welded I or H section column: $\quad d_{wc} = h_c - 2(t_{fc} + \sqrt{2}a_c)$

$k_{wc}$ is a reduction factor and is given in 6.2.6.2(2).

**Table 6.3: Reduction factor $\omega$ for interaction with shear**

| Transformation parameter $\beta$ | Reduction factor $\omega$ |
|---|---|
| $0 \le \beta \le 0,5$ | $\omega = 1$ |
| $0,5 < \beta < 1$ | $\omega = \omega_1 + 2(1-\beta)(1-\omega_1)$ |
| $\beta = 1$ | $\omega = \omega_1$ |
| $1 < \beta < 2$ | $\omega = \omega_1 + (\beta - 1)(\omega_2 - \omega_1)$ |
| $\beta = 2$ | $\omega = \omega_2$ |
| $\omega_1 = \dfrac{1}{\sqrt{1 + 1,3\left(b_{eff,c,wc} t_{wc} / A_{vc}\right)^2}}$ | $\omega_2 = \dfrac{1}{\sqrt{1 + 5,2\left(b_{eff,c,wc} t_{wc} / A_{vc}\right)^2}}$ |

$A_{vc}$ &nbsp; is the shear area of the column, see 6.2.6.1;

$\beta$ &nbsp; is the transformation parameter, see 5.3(7).

(2) Where the maximum longitudinal compressive stress $\sigma_{com,Ed}$ due to axial force and bending moment in the column exceeds $0,7f_{y,wc}$ in the web (adjacent to the root radius for a rolled section or the toe of the weld for a welded section), its effect on the design resistance of the column web in compression should be allowed for by multiplying the value of $F_{c,wc,Rd}$ given by expression (6.9) by a reduction factor $k_{wc}$ as follows:

- when $\sigma_{com,Ed} \le 0,7f_{y,wc}$: $\quad k_{wc} = 1$
- when $\sigma_{com,Ed} > 0,7f_{y,wc}$: $\quad k_{wc} = 1,7 - \sigma_{com,Ed}/f_{y,wc} \tag{6.14}$

NOTE: Generally the reduction factor $k_{wc}$ is 1,0 and no reduction is necessary. It can therefore be omitted in preliminary calculations when the longitudinal stress is unknown and checked later.

![[images/en1993_1_8_fig66.png]]

*Figure 6.6: Transverse compression on an unstiffened column*

(3) The 'column-sway' buckling mode of an unstiffened column web in compression illustrated in Figure 6.7 should normally be prevented by constructional restraints.

![[images/en1993_1_8_fig67.png]]

*Figure 6.7: 'Column-sway' buckling mode of an unstiffened web*

(4) Stiffeners or supplementary web plates may be used to increase the design resistance of a column web in transverse compression.

(5) Transverse stiffeners or appropriate arrangements of diagonal stiffeners may be used (in association with or as an alternative to transverse stiffeners) in order to increase the design resistance of the column web in compression.

NOTE: In welded joints, the transverse stiffeners should be aligned with the corresponding beam flange. In bolted joints, the stiffener in the compression zone should be aligned with the centre of compression as defined Figure 6.15.

(6) Where an unstiffened column web is reinforced by adding a supplementary web plate conforming with 6.2.6.1, the effective thickness of the web may be taken as $1,5\ t_{wc}$ if one supplementary web plate is added, or $2,0\ t_{wc}$ if supplementary web plates are added to both sides of the web. In calculating the reduction factor $\omega$ for the possible effects of shear stress, the shear area $A_{vc}$ of the web may be increased only to the extent permitted when determining its design shear resistance, see 6.2.6.1(6).

#### 6.2.6.3 Column web in transverse tension

(1) The design resistance of an unstiffened column web subject to transverse tension should be determined from:

$$F_{t,wc,Rd} = \frac{\omega\,b_{eff,t,wc}\,t_{wc}\,f_{y,wc}}{\gamma_{M0}} \tag{6.15}$$

where:

$\omega$ is a reduction factor to allow for the interaction with shear in the column web panel.

(2) For a welded connection, the effective width $b_{eff,t,wc}$ of a column web in tension should be obtained using:

$$b_{eff,t,wc} = t_{fb} + 2\sqrt{2}\,a_b + 5(t_{fc} + s) \tag{6.16}$$

where:

- for a rolled I or H section column: $\quad s = r_c$
- for a welded I or H section column: $\quad s = \sqrt{2}\,a_c$

where:

$a_c$ and $r_c$ are as indicated in Figure 6.8 and $a_b$ is as indicated in Figure 6.6.

(3) For a bolted connection, the effective width $b_{eff,t,wc}$ of column web in tension should be taken as equal to the effective length of equivalent T-stub representing the column flange, see 6.2.6.4.

(4) The reduction factor $\omega$ to allow for the possible effects of shear in the column web panel should be determined from Table 6.3, using the value of $b_{eff,t,wc}$ given in 6.2.6.3(2) or 6.2.6.3(3) as appropriate.

(5) Stiffeners or supplementary web plates may be used to increase the design tension resistance of a column web.

(6) Transverse stiffeners and/or appropriate arrangements of diagonal stiffeners may be used to increase the design resistance of the column web in tension.

NOTE: In welded joints, the transverse stiffeners are normally aligned with the corresponding beam flange.

(7) The welds connecting diagonal stiffeners to the column flange should be fill-in welds with a sealing run providing a combined throat thickness equal to the thickness of the stiffeners.

(8) Where an unstiffened column web is reinforced by adding supplementary web plates conforming with 6.2.6.1, the design tension resistance depends on the throat thickness of the longitudinal welds connecting the supplementary web plates. The effective thickness of the web $t_{w,eff}$ should be taken as follows:

- when the longitudinal welds are full penetration butt welds with a throat thickness $a \ge t_s$ then:
  - for one supplementary web plate: $\quad t_{w,eff} = 1,5\,t_{wc} \tag{6.17}$
  - for supplementary web plates both sides: $\quad t_{w,eff} = 2,0\,t_{wc} \tag{6.18}$
- when the longitudinal welds are fillet welds with a throat thickness $a \ge t_s/\sqrt{2}$ then for either one or two supplementary web plates:
  - for steel grades S235, S275 or S355: $\quad t_{w,eff} = 1,4\,t_{wc} \tag{6.19a}$
  - for steel grades S420 or S460: $\quad t_{w,eff} = 1,3\,t_{wc} \tag{6.19b}$

(9) In calculating the reduction factor $\omega$ for the possible effects of shear stress, the shear area $A_{vc}$ of a column web reinforced by adding supplementary web plates may be increased only to the extent permitted when determining its design shear resistance, see 6.2.6.1(6).

#### 6.2.6.4 Column flange in tranverse bending

##### 6.2.6.4.1 Unstiffened column flange, bolted connection

(1) The design resistance and failure mode of an unstiffened column flange in transverse bending, together with the associated bolts in tension, should be taken as similar to those of an equivalent T-stub flange, see 6.2.4, for both:

- each individual bolt-row required to resist tension;
- each group of bolt-rows required to resist tension.

(2) The dimensions $e_{min}$ and $m$ for use in 6.2.4 should be determined from Figure 6.8.

(3) The effective length of equivalent T-stub flange should be determined for the individual bolt-rows and the bolt-group in accordance with 6.2.4.2 from the values given for each bolt-row in Table 6.4.

![[images/en1993_1_8_fig68.png]]

*Figure 6.8: Definitions of $e$, $e_{min}$, $r_c$ and $m$*

**Table 6.4: Effective lengths for an unstiffened column flange**

| Bolt-row Location | Bolt-row considered individually: Circular patterns $l_{eff,cp}$ | Bolt-row considered individually: Non-circular patterns $l_{eff,nc}$ | Bolt-row considered as part of a group of bolt-rows: Circular patterns $l_{eff,cp}$ | Bolt-row considered as part of a group of bolt-rows: Non-circular patterns $l_{eff,nc}$ |
|---|---|---|---|---|
| Inner bolt-row | $2\pi m$ | $4m + 1,25e$ | $2p$ | $p$ |
| End bolt-row | The smaller of:<br>$2\pi m$<br>$\pi m + 2e_1$ | The smaller of:<br>$4m + 1,25e$<br>$2m + 0,625e + e_1$ | The smaller of:<br>$\pi m + p$<br>$2e_1 + p$ | The smaller of:<br>$2m + 0,625e + 0,5p$<br>$e_1 + 0,5p$ |
| Mode 1: | $l_{eff,1} = l_{eff,nc}$ but $l_{eff,1} \le l_{eff,cp}$ | | $\sum l_{eff,1} = \sum l_{eff,nc}$ but $\sum l_{eff,1} \le \sum l_{eff,cp}$ | |
| Mode 2: | $l_{eff,2} = l_{eff,nc}$ | | $\sum l_{eff,2} = \sum l_{eff,nc}$ | |

[AC2] $e_1$ is the distance from the centre of the fasteners in the end row to the adjacent free end of the column flange measured in the direction of the axis of the column profile (see row 1 and row 2 in Figure 6.9). [AC2]

##### 6.2.6.4.2 Stiffened column flange, joint with bolted end-plate or flange cleats

(1) Transverse stiffeners and/or appropriate arrangements of diagonal stiffeners may be used to increase the design resistance of the column flange in bending.

(2) The design resistance and failure mode of a stiffened column flange in transverse bending, together with the associated bolts in tension, should be taken as similar to those of an equivalent T-stub flange, see 6.2.4, for both:

- each individual bolt-row required to resist tension;
- each group of bolt-rows required to resist tension.

(3) The groups of bolt-rows on either side of a stiffener should be modelled as separate equivalent T-stub flanges, see Figure 6.9. The design resistance and failure mode should be determined separately for each equivalent T-stub.

![[images/en1993_1_8_fig69.png]]

*Figure 6.9: Modelling a stiffened column flange as separate T-stubs*

(4) The dimensions $e_{min}$ and $m$ for use in 6.2.4 should be determined from Figure 6.8.

(5) The effective lengths of an equivalent T-stub flange $l_{eff}$ should be determined in accordance with 6.2.4.2 using the values for each bolt-row given in Table 6.5. The value of $\alpha$ for use in Table 6.5 should be obtained from Figure 6.11.

(6) The stiffeners should meet the requirements specified in 6.2.6.1.

**Table 6.5: Effective lengths for a stiffened column flange**

| Bolt-row Location | Bolt-row considered individually: Circular patterns $l_{eff,cp}$ | Bolt-row considered individually: Non-circular patterns $l_{eff,nc}$ | Bolt-row considered as part of a group of bolt-rows: Circular patterns $l_{eff,cp}$ | Bolt-row considered as part of a group of bolt-rows: Non-circular patterns $l_{eff,nc}$ |
|---|---|---|---|---|
| Bolt-row adjacent to a stiffener | $2\pi m$ | $\alpha m$ | $\pi m + p$ | $0,5p + \alpha m - (2m + 0,625e)$ |
| Other inner bolt-row | $2\pi m$ | $4m + 1,25e$ | $2p$ | $p$ |
| Other end bolt-row | The smaller of:<br>$2\pi m$<br>$\pi m + 2e_1$ | The smaller of:<br>$4m + 1,25e$<br>$2m + 0,625e + e_1$ | The smaller of:<br>$\pi m + p$<br>$2e_1 + p$ | The smaller of:<br>$2m + 0,625e + 0,5p$<br>$e_1 + 0,5p$ |
| End bolt-row adjacent to a stiffener | The smaller of:<br>$2\pi m$<br>$\pi m + 2e_1$ | $e_1 + \alpha m - (2m + 0,625e)$ | not relevant | not relevant |
| For Mode 1: | $l_{eff,1} = l_{eff,nc}$ but $l_{eff,1} \le l_{eff,cp}$ | | $\sum l_{eff,1} = \sum l_{eff,nc}$ but $\sum l_{eff,1} \le \sum l_{eff,cp}$ | |
| For Mode 2: | $l_{eff,2} = l_{eff,nc}$ | | $\sum l_{eff,2} = \sum l_{eff,nc}$ | |

$\alpha$ should be obtained from Figure 6.11.

[AC2] $e_1$ is the distance from the centre of the fasteners in the end row to the adjacent stiffener of the column flange measured in the direction of the axis of the column profile (see row 1 and row 4 in Figure 6.9). [AC2]

##### 6.2.6.4.3 Unstiffened column flange, welded connection

(1) In a welded joint, the design resistance $F_{fc,Rd}$ of an unstiffened column flange in bending, due to tension or compression from a beam flange, should be obtained using:

$$F_{fc,Rd} = b_{eff,b,fc}\,t_{fb}\,f_{y,fb}/\gamma_{M0} \tag{6.20}$$

where:

$b_{eff,b,fc}$ is the effective breath $b_{eff}$ defined in 4.10 where the beam flange is considered as a plate.

NOTE: See also the requirements specified in [AC2] 4.10 [AC2]

#### 6.2.6.5 End-plate in bending

(1) The design resistance and failure mode of an end-plate in bending, together with the associated bolts in tension, should be taken as similar to those of an equivalent T-stub flange, see 6.2.4 for both:

- each individual bolt-row required to resist tension;
- each group of bolt-rows required to resist tension.

(2) The groups of bolt-rows either side of any stiffener connected to the end-plate should be treated as separate equivalent T-stubs. In extended end-plates, the bolt-row in the extended part should also be treated as a separate equivalent T-stub, see Figure 6.10. The design resistance and failure mode should be determined separately for each equivalent T-stub.

(3) The dimension $e_{min}$ required for use in 6.2.4 should be obtained from Figure 6.8 for that part of the end-plate located between the beam flanges. For the end-plate extension $e_{min}$ should be taken as equal to $e_x$, see Figure 6.10.

(4) The effective length of an equivalent T-stub flange $l_{eff}$ should be determined in accordance with 6.2.4.2 using the values for each bolt-row given in Table 6.6.

(5) The values of $m$ and $m_x$ for use in Table 6.6 should be obtained from Figure 6.10.

![[images/en1993_1_8_fig610.png]]

*Figure 6.10: Modelling an extended end-plate as separate T-stubs*

**Table 6.6: Effective lengths for an end-plate**

| Bolt-row location | Bolt-row considered individually: Circular patterns $l_{eff,cp}$ | Bolt-row considered individually: Non-circular patterns $l_{eff,nc}$ | Bolt-row considered as part of a group of bolt-rows: Circular patterns $l_{eff,cp}$ | Bolt-row considered as part of a group of bolt-rows: Non-circular patterns $l_{eff,nc}$ |
|---|---|---|---|---|
| Bolt-row outside tension flange of beam | Smallest of:<br>$2\pi m_x$<br>$\pi m_x + w$<br>$\pi m_x + 2e$ | Smallest of:<br>$4m_x + 1,25e_x$<br>$e + 2m_x + 0,625e_x$<br>$0,5b_p$<br>$0,5w + 2m_x + 0,625e_x$ | — | — |
| First bolt-row below tension flange of beam | $2\pi m$ | $\alpha m$ | $\pi m + p$ | $0,5p + \alpha m - (2m + 0,625e)$ |
| Other inner bolt-row | $2\pi m$ | $4m + 1,25e$ | $2p$ | $p$ |
| Other end bolt-row | $2\pi m$ | $4m + 1,25e$ | $\pi m + p$ | $2m + 0,625e + 0,5p$ |
| Mode 1: | $l_{eff,1} = l_{eff,nc}$ but $l_{eff,1} \le l_{eff,cp}$ | | $\sum l_{eff,1} = \sum l_{eff,nc}$ but $\sum l_{eff,1} \le \sum l_{eff,cp}$ | |
| Mode 2: | $l_{eff,2} = l_{eff,nc}$ | | $\sum l_{eff,2} = \sum l_{eff,nc}$ | |

$\alpha$ should be obtained from Figure 6.11.

#### 6.2.6.6 Flange cleat in bending

(1) The design resistance and failure mode of a bolted angle flange cleat in bending, together with the associated bolts in tension, should be taken as similar to those of an equivalent T-stub flange, see 6.2.4.

(2) The effective length $l_{eff}$ of the equivalent T-stub flange should be taken as $0,5b_a$ where $b_a$ is the length of the angle cleat, see Figure 6.12.

(3) The dimensions $e_{min}$ and $m$ for use in 6.2.4 should be determined from Figure 6.13.

![[images/en1993_1_8_fig611.png]]

*Figure 6.11: Values of $\alpha$ for stiffened column flanges and end-plates*

![[images/en1993_1_8_fig612.png]]

*Figure 6.12: Effective length $l_{eff}$ of an angle flange cleat*

![[images/en1993_1_8_fig613.png]]

*Figure 6.13: Dimensions $e_{min}$ and $m$ for a bolted angle cleat*

#### 6.2.6.7 Beam flange and web in compression

(1) The resultant of the design compression resistance of a beam flange and the adjacent compression zone of the beam web, may be assumed to act at the level of the centre of compression, see 6.2.7. The design compression resistance of the combined beam flange and web is given by the following expression:

$$F_{c,fb,Rd} = M_{c,Rd}/(h - t_{fb}) \tag{6.21}$$

where:

$h$ is the depth of the connected beam;

$M_{c,Rd}$ is the design moment resistance of the beam cross-section, reduced if necessary to allow for shear, see EN 1993-1-1. For a haunched beam $M_{c,Rd}$ may be calculated neglecting the intermediate flange.

$t_{fb}$ is the flange thickness of the connected beam.

If the height of the beam including the haunch exceeds 600 mm the contribution of the beam web to the design compression resistance should be limited to 20%.

(2) If a beam is reinforced with haunches they should be arranged such that:

- the steel grade of the haunch should match that of the member;
- the flange size and the web thickness of the haunch should not be less than that of the member;
- the angle of the haunch flange to the flange of the member should not be greater than 45°;
- the length of stiff bearing $s_s$ should be taken as equal to the thickness of the haunch flange parallel to the beam.

(3) If a beam is reinforced with haunches, the design resistance of beam web in compression should be determined according to 6.2.6.2.

#### 6.2.6.8 Beam web in tension

(1) In a bolted end-plate connection, the design tension resistance of the beam web should be obtained from:

$$F_{t,wb,Rd} = b_{eff,t,wb}\,t_{wb}\,f_{y,wb}/\gamma_{M0} \tag{6.22}$$

(2) The effective width $b_{eff,t,wb}$ of the beam web in tension should be taken as equal to the effective length of the equivalent T-stub representing the end-plate in bending, obtained from 6.2.6.5 for an individual bolt-row or a bolt-group.

#### 6.2.6.9 Concrete in compression including grout

(1) The design bearing strength of the joint between the base plate and its concrete support should be determined taking account of the material properties and dimensions of both the grout and the concrete support. The concrete support should be designed according to EN 1992.

(2) The design resistance of concrete in compression, including grout, together with the associated base plate in bending $F_{c,pl,Rd}$, should be taken as similar to those of an equivalent T-stub, see 6.2.5.

#### 6.2.6.10 Base plate in bending under compression

(1) The design resistance of a base plate in bending under compression, together with concrete slab on which the column base is placed $F_{c,pl,Rd}$, should be taken as similar to those of an equivalent T-stub, see 6.2.5.

#### 6.2.6.11 Base plate in bending under tension

(1) The design resistance and failure mode of a base plate in bending under tension, together with the associated anchor bolts in tension $F_{t,pl,Rd}$, may be determined using the rules given in 6.2.6.5.

(2) In the case of base plates prying forces which may develop should [AC2] not be taken into consideration when determining the thickness of the base plate. Prying forces should be taken into account when determining the anchor bolts. [AC2]

#### 6.2.6.12 Anchor bolt in tension

(1) Anchor bolts should be designed to resist the effects of the design loads. They should provide design resistance to tension due to uplift forces and bending moments where appropriate.

(2) When calculating the tension forces in the anchor bolts due to bending moments, the lever arm should not be taken as more than the distance between the centroid of the bearing area on the compression side and the centroid of the bolt group on the tension side.

NOTE: Tolerances on the positions of the anchor bolts may have an influence.

(3) The design resistance of the anchor bolts should be taken as the smaller of the design tension resistance of the anchor bolt, see 3.6, and the design bond resistance of the concrete on the anchor bolt according to EN 1992-1-1.

(4) One of the following methods should be used to secure anchor bolts into the foundation:

- a hook (Figure 6.14(a)),
- a washer plate (Figure 6.14(b)),
- some other appropriate load distributing member embedded in the concrete,
- some other fixing which has been adequately tested and approved.

(5) When the bolts are provided with a hook, the anchorage length should be such as to prevent bond failure before yielding of the bolt. The anchorage length should be calculated in accordance with EN 1992-1-1. This type of anchorage should not be used for bolts with a yield strength $f_{yb}$ higher than 300 N/mm².

(6) When the anchor bolts are provided with a washer plate or other load distributing member, no account should be taken of the contribution of bond. The whole of the force should be transferred through the load distributing device.

![[images/en1993_1_8_fig614.png]]

*Figure 6.14: Fixing of anchor bolts*

### 6.2.7 Design moment resistance of beam-to-column joints and splices

#### 6.2.7.1 General

(1) The applied design moment $M_{j,Ed}$ should satisfy:

$$\frac{M_{j,Ed}}{M_{j,Rd}} \le 1,0 \tag{6.23}$$

(2) The methods given in 6.2.7 for determining the design moment resistance of a joint $M_{j,Rd}$ do not take account of any co-existing axial force $N_{Ed}$ in the connected member. They should not be used if the axial force in the connected member exceeds 5% of the design plastic resistance $N_{pl,Rd}$ of its cross-section.

(3) If the axial force $N_{Ed}$ in the connected beam exceeds 5% of the design resistance, $N_{pl,Rd}$, the following conservative method may be used:

$$\frac{M_{j,Ed}}{M_{j,Rd}} + \frac{N_{j,Ed}}{N_{j,Rd}} \le 1,0 \tag{6.24}$$

where:

$M_{j,Rd}$ is the design moment resistance of the joint, assuming no axial force;

$N_{j,Rd}$ is the axial design resistance of the joint, assuming no applied moment.

(4) The design moment resistance of a welded joint should be determined as indicated in Figure 6.15(a).

(5) The design moment resistance of a bolted joint with a flush end-plate that has only one bolt-row in tension (or in which only one bolt-row in tension is considered, see 6.2.3(6)) should be determined as indicated in Figure 6.15(c).

(6) The design moment resistance of a bolted joint with angle flange cleats should be determined as indicated in Figure 6.15(b).

(7) The design moment resistance of a bolted end-plate joint with more than one row of bolts in tension should generally be determined as specified in 6.2.7.2.

(8) As a conservative simplification, the design moment resistance of an extended end-plate joint with only two rows of bolts in tension may be approximated as indicated in Figure 6.16, provided that the total design resistance $F_{Rd}$ does not exceed $3,8F_{t,Rd}$, where $F_{t,Rd}$ is given in Table 6.2. In this case the whole tension region of the end-plate may be treated as a single basic component. Provided that the two bolt-rows are approximately equidistant either side of the beam flange, this part of the end-plate may be treated as a T-stub to determine the bolt-row force $F_{1,Rd}$. The value of $F_{2,Rd}$ may then be assumed to be equal to $F_{1,Rd}$, and so $F_{Rd}$ may be taken as equal to $2F_{1,Rd}$.

(9) The centre of compression should be taken as the centre of the stress block of the compression forces. As a simplification the centre of compression may be taken as given in Figure 6.15.

(10) A splice in a member or part subject to tension should be designed to transmit all the moments and forces to which the member or part is subjected at that point.

(11) Splices should be designed to hold the connected members in place. Friction forces between contact surfaces may not be relied upon to hold connected members in place in a bearing splice.

(12) Wherever practicable the members should be arranged so that the centroidal axis of any splice material coincides with the centroidal axis of the member. If eccentricity is present then the resulting forces should be taken into account.

![[images/en1993_1_8_fig615.png]]

*Figure 6.15: Centre of compression, lever arm $z$ and force distributions for deriving the design moment resistance $M_{j,Rd}$*

![[images/en1993_1_8_fig616.png]]

*Figure 6.16: Simplified models for bolted joints with extended end-plates*

(13) Where the members are not prepared for full contact in bearing, splice material should be provided to transmit the internal forces and moments in the member at the spliced section, including the moments due to applied eccentricity, initial imperfections and second-order deformations. The internal forces and moments should be taken as not less than a moment equal to 25% of the moment capacity of the weaker section about both axes and a shear force equal to 2.5% of the normal force capacity of the weaker section in the directions of both axes.

(14) Where the members are prepared for full contact in bearing, splice material should be provided to [AC2] transmit at least 25% [AC2] of the maximum compressive force in the column.

(15) The alignment of the abutting ends of members subjected to compression should be maintained by cover plates or other means. The splice material and its fastenings should be proportioned to carry forces at the abutting ends, acting in any direction perpendicular to the axis of the member. In the design of splices the second order effects should also be taken into account.

(16) Splices in flexural members should comply with the following:

a) Compression flanges should be treated as compression members;

b) Tension flanges should be treated as tension members;

c) Parts subjected to shear should be designed to transmit the following effects acting together:

- the shear force at the splice;
- the moment resulting from the eccentricity, if any, of the centroids of the groups of fasteners on each side of the splice;
- the proportion of moment, deformation or rotations carried by the web or part, irrespective of any shedding of stresses into adjoining parts assumed in the design of the member or part.

#### 6.2.7.2 Beam-to-column joints with bolted end-plate connections

(1) The design moment resistance $M_{j,Rd}$ of a beam-to-column joint with a bolted end-plate connection may be determined from:

$$M_{j,Rd} = \sum_r h_r\,F_{tr,Rd} \tag{6.25}$$

where:

$F_{tr,Rd}$ is the effective design tension resistance of bolt-row $r$ ;
$h_r$ is the distance from bolt-row $r$ to the centre of compression;
$r$ is the bolt-row number.

NOTE: In a bolted joint with more than one bolt-row in tension, the bolt-rows are numbered starting from the bolt-row farthest from the centre of compression.

(2) For bolted end-plate connections, the centre of compression should be assumed to be in line with the centre of the compression flange of the connected member.

(3) The effective design tension resistance $F_{tr,Rd}$ for each bolt-row should be determined in sequence, starting from bolt-row 1, the bolt-row farthest from the centre of compression, then progressing to bolt-row 2, etc.

(4) When determining the effective design tension resistance $F_{tr,Rd}$ for bolt-row $r$ the effective design tension resistance of all other bolt-rows closer to the centre of compression should be ignored.

(5) The effective design tension resistance $F_{tr,Rd}$ of bolt-row $r$ should be taken as its design tension resistance $F_{t,Rd}$ as an individual bolt-row determined from 6.2.7.2(6), reduced if necessary to satisfy the conditions specified in 6.2.7.2(7), (8) and (9).

(6) The effective design tension resistance $F_{tr,Rd}$ of bolt-row $r$ ,taken as an individual bolt-row, should be taken as the smallest value of the design tension resistance for an individual bolt-row of the following basic components:

| Basic component | Symbol | Reference |
|---|---|---|
| the column web in tension | $F_{t,wc,Rd}$ | see 6.2.6.3; |
| the column flange in bending | $F_{t,fc,Rd}$ | see 6.2.6.4; |
| the end-plate in bending | $F_{t,ep,Rd}$ | see 6.2.6.5; |
| the beam web in tension | $F_{t,wb,Rd}$ | see 6.2.6.8. |

(7) The effective design tension resistance $F_{tr,Rd}$ of bolt-row $r$ should, if necessary, be reduced below the value of $F_{t,Rd}$ [AC2] text deleted [AC2] to ensure that, when account is taken of all bolt-rows up to and including bolt-row $r$ the following conditions are satisfied:

- the total design resistance $\sum F_{t,Rd} \le V_{wp,Rd}/\beta$ - with $\beta$ from 5.3(7) - see 6.2.6.1;
- the total design resistance $\sum F_{t,Rd}$ does not exceed the smaller of:
  - the design resistance of the column web in compression $F_{c,wc,Rd}$ - see 6.2.6.2;
  - the design resistance of the beam flange and web in compression $F_{c,fb,Rd}$ - see 6.2.6.7.

(8) The effective design tension resistance $F_{tr,Rd}$ of bolt-row $r$ should, if necessary, be reduced below the value of $F_{t,Rd}$ [AC2] text deleted [AC2] to ensure that the sum of the design resistances taken for the bolt-rows up to and including bolt-row $r$ that form part of the same group of bolt-rows, does not exceed the design resistance of that group as a whole. This should be checked for the following basic components:

| Basic component | Symbol | Reference |
|---|---|---|
| the column web in tension | $F_{t,wc,Rd}$ | see 6.2.6.3; |
| the column flange in bending | $F_{t,fc,Rd}$ | see 6.2.6.4; |
| the end-plate in bending | $F_{t,ep,Rd}$ | see 6.2.6.5; |
| the beam web in tension | $F_{t,wb,Rd}$ | see 6.2.6.8. |

(9) Where the effective design tension resistance $F_{tx,Rd}$ of one of the previous bolt-rows $x$ is greater than $1,9 F_{t,Rd}$, then the effective design tension resistance $F_{tr,Rd}$ for bolt-row $r$ should be reduced, if necessary, in order to ensure that:

$$F_{tr,Rd} \le F_{tx,Rd}\,h_x/h_r \tag{6.26}$$

where:

$h_x$ is the distance from bolt-row $x$ to the centre of compression;

$x$ is the bolt-row farthest from the centre of compression that has a design tension resistance greater than $1,9 F_{t,Rd}$.

NOTE: The National Annex may give further information on the use of equation (6.26).

(10) The method described in 6.2.7.2(1) to 6.2.7.2(9) may be applied to a bolted beam splice with welded end-plates, see Figure 6.17, by omitting the items relating to the column.

![[images/en1993_1_8_fig617.png]]

*Figure 6.17: Bolted beam splices with welded end-plates*

### 6.2.8 Design resistance of column bases with base plates

#### 6.2.8.1 General

(1) Column bases should be of sufficient size, stiffness and strength to transmit the axial forces, bending moments and shear forces in columns to their foundations or other supports without exceeding the load carrying capacity of these supports.

(2) The design bearing strength between the base plate and its support may be determined on the basis of a uniform distribution of compressive force over the bearing area. For concrete foundations the bearing stress should not exceed the design bearing strength, $f_{jd}$ .given in 6.2.5(7).

(3) For a column base subject to combined axial force and bending the forces between the base plate and its support can take one of the following distribution depending on the relative magnitude of the applied axial force and bending moment:

- In the case of a dominant compressive axial force, full compression may develop under both column flanges as shown in Figure 6.18(a).
- In the case of a dominant tensile force, full tension may develop under both flanges as shown in Figure 6.18(b).
- In the case of a dominant bending moment compression may develop under one column flange and tension under the other as shown in Figure 6.18(c) and Figure 6.18(d).

(4) Base plates should be designed using the appropriate methods given in 6.2.8.2 and 6.2.8.3.

(5) One of the following methods should be used to resist the shear force between the base plate and its support:

[AC2] - Frictional design resistance at the joint between the base plate and its support added up with the design shear resistance of the anchor bolts. [AC2]
- The design shear resistance of the surrounding part of the foundation.

If anchor bolts are used to resist the shear forces between the base plate and its support, rupture of the concrete in bearing should also be checked, according to EN 1992.

Where the above methods are inadequate special elements such as blocks or bar shear connectors should be used to transfer the shear forces between the base plate and its support.

![[images/en1993_1_8_fig618.png]]

*Figure 6.18: Determination of the lever arm $z$ for column base connections*

#### 6.2.8.2 Column bases only subjected to axial forces

(1) The design resistance, $N_{j,Rd}$ of a symmetric column base plate subject to an axial compressive force applied concentrically may be determined by adding together the individual design resistance $F_{C,Rd}$ of the three T-stubs shown in Figure 6.19 (Two T-stubs under the column flanges and one T-stub under the column web.) The three T-stubs should not be overlapping, see Figure 6.19. The design resistance of each of these T-stubs should be calculated using the method given in 6.2.5.

![[images/en1993_1_8_fig619.png]]

*Figure 6.19: Non overlapping T-stubs*

#### 6.2.8.3 Column bases subjected to axial forces and bending moments

(1) The design moment resistance $M_{j,Rd}$ of a column base subject to combined axial force and moment should be determined using the method given in Table 6.7 where the contribution of the concrete portion just under the column web (T-stub 2 of Figure 6.19) to the compressive capacity is omitted. The following parameters are used in this method:

- $F_{T,l,Rd}$ is the design tension resistance of the left hand side of the joint - see 6.2.8.3(2)
- $F_{T,r,Rd}$ is the design tension resistance of the right hand side of the joint - see 6.2.8.3(3)
- $F_{C,l,Rd}$ is the design compressive resistance of the left hand side of the joint - see 6.2.8.3(4)
- $F_{C,r,Rd}$ is the design compressive resistance of the right hand side of the joint - see 6.2.8.3(5)

(2) The design tension resistance $F_{T,l,Rd}$ of the left side of the joint should be taken as the smallest values of the design resistance of following basic components:

- the column web in tension under the left column flange $F_{t,wc,Rd}$ - see 6.2.6.3;
- the base plate in bending under the left column flange $F_{t,pl,Rd}$ - see 6.2.6.11.

(3) The design tension resistance $F_{T,r,Rd}$ of the right side of the joint should be taken as the smallest values of the design resistance of following basic components:

- the column web in tension under the right column flange $F_{t,wc,Rd}$ - see 6.2.6.3;
- the base plate in bending under the right column flange $F_{t,pl,Rd}$ - see 6.2.6.11.

(4) The design compressive resistance $F_{C,l,Rd}$ of the left side of the joint should be taken as the smallest values of the design resistance of following basic components:

- the concrete in compression under the left column flange $F_{c,pl,Rd}$ - see 6.2.6.9;
- the left column flange and web in compression $F_{c,fc,Rd}$ - see 6.2.6.7.

(5) The design compressive resistance $F_{C,r,Rd}$ of the right side of the joint should be taken as the smallest values of the design resistance of following basic components:

- the concrete in compression under the right column flange $F_{c,pl,Rd}$ - see 6.2.6.9;
- the right column flange and web in compression $F_{c,fc,Rd}$ - see 6.2.6.7.

(6) For the calculation of $z_{T,l}$, $z_{C,l}$, $z_{T,r}$, $z_{C,r}$ see 6.2.8.1.

**Table 6.7: Design moment resistance $M_{j,Rd}$ of column bases**

| Loading | Lever arm $z$ | Design moment resistance $M_{j,Rd}$ |
|---|---|---|
| Left side in tension<br>Right side in compression | $z = z_{T,l} + z_{C,r}$ | $N_{Ed} > 0$ and $e > z_{T,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $e \le -z_{C,r}$<br>The smaller of $\dfrac{F_{T,l,Rd}\,z}{z_{C,r}/e + 1}$ and $\dfrac{-F_{C,r,Rd}\,z}{z_{T,l}/e - 1}$ |
| Left side in tension<br>Right side in tension | $z = z_{T,l} + z_{T,r}$ | $N_{Ed} > 0$ and $0 < e < z_{T,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} > 0$ and $-z_{T,r} < e \le 0$<br>The smaller of $\dfrac{F_{T,l,Rd}\,z}{z_{T,r}/e + 1}$ and $\dfrac{F_{T,r,Rd}\,z}{z_{T,l}/e - 1}$<br>The smaller of $\dfrac{F_{T,l,Rd}\,z}{z_{T,r}/e + 1}$ and $\dfrac{F_{T,l,Rd}\,z}{z_{T,l}/e - 1}$ |
| Left side in compression<br>Right side in tension | $z = z_{C,l} + z_{T,r}$ | $N_{Ed} > 0$ and $e \le -z_{T,r}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $e > z_{C,l}$<br>The smaller of $\dfrac{-F_{C,l,Rd}\,z}{z_{T,r}/e + 1}$ and $\dfrac{F_{T,r,Rd}\,z}{z_{C,l}/e - 1}$ |
| Left side in compression<br>Right side in compression | $z = z_{C,l} + z_{C,r}$ | $N_{Ed} \le 0$ and $0 < e < z_{C,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $-z_{C,r} < e \le 0$<br>The smaller of $\dfrac{-F_{C,l,Rd}\,z}{z_{C,r}/e + 1}$ and $\dfrac{-F_{C,r,Rd}\,z}{z_{C,l}/e - 1}$<br>The smaller of $\dfrac{-F_{C,l,Rd}\,z}{z_{C,r}/e + 1}$ and $\dfrac{-F_{C,r,Rd}\,z}{z_{C,l}/e - 1}$ |

$M_{Ed} > 0$ is clockwise, $N_{Ed} > 0$ is tension

$e = \dfrac{M_{Ed}}{N_{Ed}} = \dfrac{M_{Rd}}{N_{Rd}}$

## 6.3 Rotational stiffness

### 6.3.1 Basic model

(1) The rotational stiffness of a joint should be determined from the flexibilities of its basic components, each represented by an elastic stiffness coefficient $k_i$ obtained from 6.3.2.

NOTE: These elastic stiffness coefficients are for general application.

(2) For a bolted end-plate joint with more than one row of bolts in tension, the stiffness coefficients $k_i$ for the related basic components should be combined. For beam-to-column joints and beam splices a method is given in 6.3.3 and for column bases a method is given in 6.3.4.

(3) In a bolted end plate joint with more than one bolt-row in tension, as a simplification the contribution of any bolt-row may be neglected, provided that the contributions of all other bolt-rows closer to the centre of compression are also neglected. The number of bolt-rows retained need not necessarily be the same as for the determination of the design moment resistance.

(4) Provided that the axial force $N_{Ed}$ in the connected member does not exceed 5% of the design resistance $N_{pl,Rd}$ of its cross-section, the rotational stiffness $S_j$ of a beam-to-column joint or beam splice, for a moment $M_{j,Ed}$ less than the design moment resistance $M_{j,Rd}$ of the joint, may be obtained with sufficient accuracy from:

$$S_j = \frac{E\,z^2}{\mu \sum_i \dfrac{1}{k_i}} \tag{6.27}$$

where:

$k_i$ is the stiffness coefficient for basic joint component $i$ ;
$z$ is the lever arm, see 6.2.7;
$\mu$ is the stiffness ratio $S_{j,ini}/S_j$, see 6.3.1(6).

NOTE: The initial rotational stiffness $S_{j,ini}$ of the joint is given by expression (6.27) with $\mu = 1,0$.

(5) The rotational stiffness $S_j$ of a column base, for a moment $M_{j,Ed}$ less than the design moment resistance $M_{j,Rd}$ of the joint, may be obtained with sufficient accuracy from 6.3.4.

(6) The stiffness ratio $\mu$ should be determined from the following:

- if $M_{j,Ed} \le 2/3\ M_{j,Rd}$:
  $$\mu = 1 \tag{6.28a}$$
- if $2/3\ M_{j,Rd} < M_{j,Ed} \le M_{j,Rd}$:
  $$\mu = (1,5\,M_{j,Ed} / M_{j,Rd})^\psi \tag{6.28b}$$

in which the coefficient $\psi$ is obtained from Table 6.8.

**Table 6.8: Value of the coefficient $\psi$**

| Type of connection | $\psi$ |
|---|---|
| Welded | 2,7 |
| Bolted end-plate | 2,7 |
| Bolted angle flange cleats | 3,1 |
| Base plate connections | 2,7 |

(7) The basic components that should be taken into account when calculating the stiffness of a welded beam-to-column joint and a joint with bolted angle flange cleats are given in Table 6.9. Similarly, the basic components for a bolted end-plate connection and a base plate are given in Table 6.10. In both of these tables the stiffness coefficients, $k_i$ ,for the basic components are defined in Table 6.11.

(8) For beam-to-column end plate joints the following procedure should be used for obtaining the joint stiffness. The equivalent stiffness coefficient, $k_{eq}$, and the equivalent lever arm, $z_{eq}$, of the joint should be obtained from 6.3.3. The stiffness of the joint should then be obtained from 6.3.1(4) based on the stiffness coefficients, $k_{eq}$ (for the joint), $k_i$ (for the column web in shear), and with the lever arm, $z$, taken equal to the equivalent lever arm of the joint, $z_{eq}$.

**Table 6.9: Joints with welded connections or bolted angle flange cleat connections**

| Beam-to-column joint with welded connections | Stiffness coefficients $k_i$ to be taken into account |
|---|---|
| Single-sided | $k_1; k_2; k_3$ |
| Double-sided – Moments equal and opposite | $k_2; k_3$ |
| Double-sided – Moments unequal | $k_1; k_2; k_3$ |
| **Beam-to-column joint with Bolted angle flange cleat connections** | **Stiffness coefficients $k_i$ to be taken into account** |
| Single-sided | $k_1; k_2; k_3; k_4; k_6; k_{10}; k_{11}^{*)}, k_{12}^{**)}$ |
| Double-sided – Moments equal and opposite | $k_2; k_3; k_4; k_6; k_{10}; k_{11}^{*)}, k_{12}^{**)}$ |
| Double-sided – Moments unequal | $k_1; k_2; k_3; k_4; k_6; k_{10}; k_{11}^{*)}, k_{12}^{**)}$ |
| ![[images/en1993_1_8_sch69.png]]<br>Moments equal and opposite &nbsp;&nbsp;&nbsp;&nbsp; Moments unequal | $^{*)}$ Two $k_{11}$ coefficients, one for each flange;<br>$^{**)}$ Four $k_{12}$ coefficients, one for each flange and one for each cleat. |

**Table 6.10: Joints with bolted end-plate connections and base plate connections**

| Beam-to-column joint with bolted end-plate connections | Number of bolt-rows in tension | Stiffness coefficients $k_i$ to be taken into account |
|---|---|---|
| Single-sided | One | $k_1; k_2; k_3; k_4; k_5; k_{10}$ |
| Single-sided | Two or more | $k_1; k_2; k_{eq}$ |
| Double sided – Moments equal and opposite | One | $k_2; k_3; k_4; k_5; k_{10}$ |
| Double sided – Moments equal and opposite | Two or more | $k_2; k_{eq}$ |
| Double sided – Moments unequal | One | $k_1; k_2; k_3; k_4; k_5; k_{10}$ |
| Double sided – Moments unequal | Two or more | $k_1; k_2; k_{eq}$ |
| **Beam splice with bolted end-plates** | **Number of bolt-rows in tension** | **Stiffness coefficients $k_i$ to be taken into account** |
| Double sided - Moments equal and opposite | One | $k_5[\text{left}]; k_5[\text{right}]; k_{10}$ |
| Double sided - Moments equal and opposite | Two or more | $k_{eq}$ |
| **Base plate connections** | **Number of bolt-rows in tension** | **Stiffness coefficients $k_i$ to be taken into account** |
| Base plate connections | One | $k_{13}; k_{15}; k_{16}$ |
| Base plate connections | Two or more | $k_{13}; k_{15}$ and $k_{16}$ for each bolt row |

### 6.3.2 Stiffness coefficients for basic joint components

(1) The stiffness coefficients for basic joint component should be determined using the expressions given in Table 6.11.

**Table 6.11: Stiffness coefficients for basic joint components**

| Component | Stiffness coefficient $k_i$ |
|---|---|
| *Column web panel in shear* | Unstiffened, single-sided joint, or a double-sided joint in which the beam depths are similar:<br>$k_1 = \dfrac{0,38 A_{vc}}{\beta z}$<br>stiffened: $k_1 = \infty$<br>$z$ is the lever arm from Figure 6.15;<br>$\beta$ is the transformation parameter from 5.3(7). |
| *Column web in compression* | unstiffened: $k_2 = \dfrac{0,7 b_{eff,c,wc} t_{wc}}{d_c}$<br>stiffened: $k_2 = \infty$<br>$b_{eff,c,wc}$ is the effective width from 6.2.6.2 |
| *Column web in tension* | stiffened or unstiffened bolted connection with a single bolt-row in tension or unstiffened welded connection:<br>$k_3 = \dfrac{0,7 b_{eff,t,wc} t_{wc}}{d_c}$<br>stiffened welded connection: $k_3 = \infty$<br>$b_{eff,t,wc}$ is the effective width of the column web in tension from 6.2.6.3. For a joint with a single bolt-row in tension, $b_{eff,t,wc}$ should be taken as equal to the smallest of the effective lengths $l_{eff}$ (individually or as part of a group of bolt-rows) given for this bolt-row in Table 6.4 (for an unstiffened column flange) or Table 6.5 (for a stiffened column flange). |
| *Column flange in bending* (for a single bolt-row in tension) | $k_4 = \dfrac{0,9 l_{eff} t_{fc}^3}{m^3}$<br>$l_{eff}$ is the smallest of the effective lengths (individually or as part of a bolt group) for this bolt-row given in Table 6.4 for an unstiffened column flange or Table 6.5 for a stiffened column flange;<br>$m$ is as defined in Figure 6.8. |
| *End-plate in bending* (for a single bolt-row in tension) | $k_5 = \dfrac{0,9 l_{eff} t_p^3}{m^3}$<br>$l_{eff}$ is the smallest of the effective lengths (individually or as part of a group of bolt-rows) given for this bolt-row in Table 6.6;<br>$m$ is generally as defined in Figure 6.11, but for a bolt-row located in the extended part of an extended end-plate $m = m_x$, where $m_x$ is as defined in Figure 6.10. |
| *Flange cleat in bending* | $k_6 = \dfrac{0,9 l_{eff} t_a^3}{m^3}$<br>$l_{eff}$ is the effective length of the flange cleat from Figure 6.12;<br>$m$ is as defined in Figure 6.13. |
| *Bolts in tension* (for a single bolt-row) | $k_{10} = 1,6 A_s / L_b$ &nbsp; preloaded or non-preloaded<br>$L_b$ is the bolt elongation length, taken as equal to the grip length (total thickness of material and washers), plus half the sum of the height of the bolt head and the height of the nut. |
| *Bolts in shear* | non-preloaded: $k_{11}$ (or $k_{17}$) $= \dfrac{16 n_b d^2 f_{ub}}{E d_{M16}}$<br>preloaded $^{*)}$: $k_{11} = \infty$<br>$d_{M16}$ is the nominal diameter of an M16 bolt;<br>$n_b$ is the number of bolt-rows in shear. |
| *Bolts in bearing* (for each component $j$ on which the bolts bear) | non-preloaded: $k_{12}$ (or $k_{18}$) $= \dfrac{24 n_b k_b k_t d f_u}{E}$<br>preloaded $^{*)}$: $k_{12} = \infty$<br>$k_b = k_{b1}$ but $k_b \le k_{b2}$<br>$k_{b1} = 0,25 e_b/d + 0,5$ but $k_{b1} \le 1,25$<br>$k_{b2} = 0,25 p_b/d + 0,375$ but $k_{b2} \le 1,25$<br>$k_t = 1,5 t_j / d_{M16}$ but $k_t \le 2,5$<br>$e_b$ is the distance from the bolt-row to the free edge of the plate in the direction of load transfer;<br>$f_u$ is the ultimate tensile strength of the steel on which the bolt bears;<br>$p_b$ is the spacing of the bolt-rows in the direction of load transfer;<br>$t_j$ is the thickness of that component. |
| *Concrete in compression* (including grout) | $k_{13} = \dfrac{E_c \sqrt{b_{eff} l_{eff}}}{1,275 E}$<br>$b_{eff}$ is the effective width of the T-stub flange, see 6.2.5(3);<br>$l_{eff}$ is the effective length of the T-stub flange, see 6.2.5(3). |
| *Plate in bending under compression* | $k_{14} = \infty$<br>This coefficient is already taken into consideration in the calculation of the stiffness coefficient $k_{13}$ |
| *Base plate in bending under tension* (for a single bolt row in tension) | with prying forces $^{**)}$: $k_{15} = \dfrac{0,85 l_{eff} t_p^3}{m^3}$<br>without prying forces $^{**)}$: $k_{15} = \dfrac{0,425 l_{eff} t_p^3}{m^3}$<br>$l_{eff}$ is the effective length of the T-stub flange, see 6.2.5(3);<br>$t_p$ is the thickness of the base plate;<br>$m$ is the distance according to Figure 6.8. |
| *Anchor bolts in tension* | with prying forces $^{**)}$: $k_{16} = 1,6 A_s / L_b$<br>without prying forces $^{**)}$: $k_{16} = 2,0 A_s / L_b$<br>$L_b$ is the anchor bolt elongation length, taken as equal to the sum of 8 times the nominal bolt diameter, the grout layer, the plate thickness, the washer and half of the height of the nut. |

$^{*)}$ provided that the bolts have been designed not to slip into bearing at the load level concerned

$^{**)}$ prying forces may develop, if $L_b \le \dfrac{8,8 m^3 A_s}{l_{eff} t^3}$

**NOTE 1:** When calculating $b_{eff}$ and $l_{eff}$ the distance $c$ should be taken as 1,25 times the base plate thickness.

**NOTE 2:** Backing plates should be assumed not to affect the rotational stiffness $S_j$ of the joint.

**NOTE 3:** For welds ($k_{19}$) the stiffness coefficient should be taken as equal to infinity. This component need not be taken into account when calculating the rotational stiffness $S_j$.

**NOTE 4:** For beam flange and web in compression ($k_7$), beam web in tension ($k_8$), plate in tension or compression ($k_9$), haunched beams ($k_{20}$), the stiffness coefficients should be taken as equal to infinity. These components need not be taken into account when calculating the rotational stiffness $S_j$.

**NOTE 5:** Where a supplementary web plate is used, the stiffness coefficients for the relevant basic joint components $k_1$ to $k_3$ should be increased as follows:

- $k_1$ for the column web panel in shear should be based on the increased shear area $A_{vc}$ from 6.2.6.1(6);
- $k_2$ for the column web in compression should be based on the effective thickness of the web from 6.2.6.2(6);
- $k_3$ for the column web in tension, should be based on the effective thickness of the web from 6.2.6.3(8).

### 6.3.3 End-plate joints with two or more bolt-rows in tension

#### 6.3.3.1 General method

(1) For end-plate joints with two or more bolt-rows in tension, the basic components related to all of these bolt-rows should be represented by a single equivalent stiffness coefficient $k_{eq}$ determined from:

$$k_{eq} = \frac{\sum_r k_{eff,r}\,h_r}{z_{eq}} \tag{6.29}$$

where:

$h_r$ is the distance between bolt-row $r$ and the centre of compression;

$k_{eff,r}$ is the effective stiffness coefficient for bolt-row $r$ taking into account the stiffness coefficients $k_i$ for the basic components listed in 6.3.3.1(4) or 6.3.3.1(5) as appropriate;

$z_{eq}$ is the equivalent lever arm, see 6.3.3.1(3).

(2) The effective stiffness coefficient $k_{eff,r}$ for bolt-row $r$ should be determined from:

$$k_{eff,r} = \frac{1}{\sum_i \dfrac{1}{k_{i,r}}} \tag{6.30}$$

where:

$k_{i,r}$ is the stiffness coefficient representing component $i$ relative to bolt-row $r$.

(3) The equivalent lever arm $z_{eq}$ should be determined from:

$$z_{eq} = \frac{\sum_r k_{eff,r}\,h_r^2}{\sum_r k_{eff,r}\,h_r} \tag{6.31}$$

(4) In the case of a beam-to-column joint with an end-plate connection, $k_{eq}$ should be based upon (and replace) the stiffness coefficients $k_i$ for:

- the column web in tension ($k_3$);
- the column flange in bending ($k_4$);
- the end-plate in bending ($k_5$);
- the bolts in tension ($k_{10}$).

(5) In the case of a beam splice with bolted end-plates, $k_{eq}$ should be based upon (and replace) the stiffness coefficients $k_i$ for:

- the end-plates in bending ($k_5$);
- the bolts in tension ($k_{10}$).

#### 6.3.3.2 Simplified method for extended end-plates with two bolt-rows in tension

(1) For extended end-plate connections with two bolt-rows in tension, (one in the extended part of the end-plate and one between the flanges of the beam, see Figure 6.20), a set of modified values may be used for the stiffness coefficients of the related basic components to allow for the combined contribution of both bolt-rows. Each of these modified values should be taken as twice the corresponding value for a single bolt-row in the extended part of the end-plate.

NOTE: This approximation leads to a slightly lower estimate of the rotational stiffness.

(2) When using this simplified method, the lever arm $z$ should be taken as equal to the distance from the centre of compression to a point midway between the two bolt-rows in tension, see Figure 6.20.

![[images/en1993_1_8_fig620.png]]

*Figure 6.20: Lever arm $z$ for simplified method*

### 6.3.4 Column bases

(1) The rotational stiffness, $S_j$, of a column base subject to combined axial force and bending moment should be calculated using the method given in Table 6.12. This method uses the following stiffness coefficients:

$k_{T,l}$ is the tension stiffness coefficient of the left hand side of the joint [AC2] and the inverse of it should be taken as equal to the sum of the inverses of the stiffness coefficients [AC2] $k_{15}$ and $k_{16}$ (given in Table 6.11) acting on the left hand side of the joint.

$k_{T,r}$ is the tension stiffness coefficient of the right hand side of the joint [AC2] and the inverse of it should be taken as equal to the sum of the inverses of the stiffness coefficients [AC2] $k_{15}$ and $k_{16}$ (given in Table 6.11) acting on the right hand side of the joint.

$k_{C,l}$ is the compression stiffness coefficient of the left hand side of the joint and should be taken as equal to the stiffness coefficient $k_{13}$ (given in Table 6.11) acting on the left hand side of the joint.

$k_{C,r}$ is the compression stiffness coefficient of the right hand side of the joint and should be taken as equal to the stiffness coefficient $k_{13}$ (given in Table 6.11) acting on the right hand side of the joint.

(2) For the calculation of $z_{T,l}$, $z_{C,l}$, $z_{T,r}$, $z_{C,r}$ see 6.2.8.1.

**Table 6.12: Rotational stiffness $S_j$ of column bases**

| Loading | Lever arm $z$ | Rotational stiffness $S_{j,ini}$ |
|---|---|---|
| Left side in tension<br>Right side in compression | $z = z_{T,l} + z_{C,r}$ | $N_{Ed} > 0$ and $e > z_{T,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $e \le -z_{C,r}$<br>$\dfrac{E z^2}{\mu(1/k_{T,l} + 1/k_{C,r})}\,\dfrac{e}{e + e_k}$ where $e_k = \dfrac{z_{C,r} k_{C,r} - z_{T,l} k_{T,l}}{k_{T,l} + k_{C,r}}$ |
| Left side in tension<br>Right side in tension | $z = z_{T,l} + z_{T,r}$ | $N_{Ed} > 0$ and $0 < e < z_{T,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} > 0$ and $-z_{T,r} < e \le 0$<br>$\dfrac{E z^2}{\mu(1/k_{T,l} + 1/k_{T,r})}\,\dfrac{e}{e + e_k}$ where $e_k = \dfrac{z_{T,r} k_{T,r} - z_{T,l} k_{T,l}}{k_{T,l} + k_{T,r}}$ |
| Left side in compression<br>Right side in tension | $z = z_{C,l} + z_{T,r}$ | $N_{Ed} > 0$ and $e \le -z_{T,r}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $e > z_{C,l}$<br>$\dfrac{E z^2}{\mu(1/k_{C,l} + 1/k_{T,r})}\,\dfrac{e}{e + e_k}$ where $e_k = \dfrac{z_{T,r} k_{T,r} - z_{C,l} k_{C,l}}{k_{C,l} + k_{T,r}}$ |
| Left side in compression<br>Right side in compression | $z = z_{C,l} + z_{C,r}$ | $N_{Ed} \le 0$ and $0 < e < z_{C,l}$ &nbsp;&nbsp; $\vert$ &nbsp;&nbsp; $N_{Ed} \le 0$ and $-z_{C,r} < e \le 0$<br>$\dfrac{E z^2}{\mu(1/k_{C,l} + 1/k_{C,r})}\,\dfrac{e}{e + e_k}$ where $e_k = \dfrac{z_{C,r} k_{C,r} - z_{C,l} k_{C,l}}{k_{C,l} + k_{C,r}}$ |

$M_{Ed} > 0$ is clockwise, $N_{Ed} > 0$ is tension, $\mu$ see 6.3.1(6).

$e = \dfrac{M_{Ed}}{N_{Ed}} = \dfrac{M_{Rd}}{N_{Rd}}$

## 6.4 Rotation capacity

### 6.4.1 General

[AC1] (1)P In the case of rigid plastic global analysis, a joint at a plastic hinge location shall have sufficient rotation capacity. [AC1]

(2) The rotation capacity of a bolted or welded joint should be determined using the provisions given in 6.4.2 or 6.4.3. The design methods given in these clauses are only valid for S235, S275 and S355 steel grades and for joints in which the design value of the axial force $N_{Ed}$ in the connected member does not exceed 5% of the design plastic resistance $N_{pl,Rd}$ of its cross-section.

(3) As an alternative to 6.4.2 and 6.4.3 the rotation capacity of a joint need not be checked provided that the design moment resistance $M_{j,Rd}$ of the joint is at least 1.2 times the design plastic moment resistance $M_{pl,Rd}$ of the cross section of the connected member.

(4) In cases not covered by 6.4.2 and 6.4.3 the rotation capacity may be determined by testing in accordance with EN 1990, Annex D. Alternatively, appropriate calculation models may be used, provided that they are based on the results of tests in accordance with EN 1990.

### 6.4.2 Bolted joints

(1) A beam-to-column joint in which the design moment resistance of the joint $M_{j,Rd}$ is governed by the design resistance of the column web panel in shear, may be assumed to have adequate rotation capacity for plastic global analysis, provided that [AC2] $d_{wc}/t_w \le 69\varepsilon$ [AC2]

(2) A joint with either a bolted end-plate or angle flange cleat connection may be assumed to have sufficient rotation capacity for plastic analysis, provided that both of the following conditions are satisfied:

a) the design moment resistance of the joint is governed by the design resistance of either:

- the column flange in bending or
- the beam end-plate or tension flange cleat in bending.

b) the thickness $t$ of either the column flange or the beam end-plate or tension flange cleat (not necessarily the same basic component as in (a)) satisfies:

$$t \le 0,36\,d\sqrt{f_{ub}/f_y} \tag{6.32}$$

where:

$f_y$ is the yield strength of the relevant basic component;
[AC2] $d$ is the nominal diameter of the bolt;
$f_{ub}$ is the ultimate tensile strength of the bolt material. [AC2]

(3) A joint with a bolted connection in which the design moment resistance $M_{j,Rd}$ is governed by the design resistance of its bolts in shear, should not be assumed to have sufficient rotation capacity for plastic global analysis.

### 6.4.3 Welded Joints

(1) The rotation capacity $\phi_{Cd}$ of a welded beam-to-column connection may be assumed to be not less that the value given by the following expression provided that its column web is stiffened in compression but unstiffened in tension, and its design moment resistance is not governed by the design shear resistance of the column web panel, see 6.4.2(1):

$$\phi_{Cd} = 0,025\,h_c/h_b \tag{6.33}$$

where:

$h_b$ is the depth of the beam;
$h_c$ is the depth of the column.

(2) An unstiffened welded beam-to-column joint designed in conformity with the provisions of this section, may be assumed to have a rotation capacity $\phi_{Cd}$ of at least 0,015 radians.

> Текст перенесен и сверен по растрам страниц PDF 62–102 (печатные с. 60–100); рисунки 6.1–6.20 и графические таблицы 6.1–6.7, 6.9–6.12 вырезаны из растра PDF 63–101 при 300 dpi (2026-12-24). [[_Состояние сверки EN 1993-1-8-2005|Состояние сверки]].
