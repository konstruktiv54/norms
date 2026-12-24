## 8 Ultimate limit states

### 8.1 Resistance of cross-sections

#### 8.1.1 General

(1) Cross-sectional resistances should be determined according to 8.1. The effects of local and distortional buckling should be taken into account by using the section properties of the effective cross-section, determined in accordance with 7.6.

(2) The global buckling resistance of members should be verified as specified in 8.2.

(3) In members with cross-sections that are susceptible to distortion, lateral bending of the flanges and the stability of the free compressed flanges should be considered, see 11.1.

(4) Design assisted by testing may be used instead of design by calculation to determine the cross-sectional or buckling resistance for a given type of loading.

**NOTE** Design assisted by testing is particularly likely to be beneficial for cross-sections incorporating plate elements with relatively high slenderness, for instance when aiming to determine the effects of inelastic behaviour, web crippling or shear lag.

#### 8.1.2 Axial tension

(1) The design value of the tensile force $N_{Ed}$ at each cross-section shall satisfy the criterion in Formula (8.1):

$$ \frac{N_{Ed}}{N_{t,Rd}} \le 1 \tag{8.1} $$

where

$N_{t,Rd}$ is the design value of the tensile resistance according to (2).

(2) The design value of the resistance of a cross-section for uniform tension $N_{t,Rd}$ should be calculated from Formula (8.2):

$$ N_{t,Rd} = \frac{A\,f_{ya}}{\gamma_{M0}} \qquad \text{but} \qquad N_{t,Rd} \le F_{n,Rd} \tag{8.2} $$

where

$A$ is the area of the gross cross-section;

$F_{n,Rd}$ is the net cross-section resistance, determined according to 10.3 for the relevant type of mechanical fastener;

$f_{ya}$ is the average yield strength, see 5.2.2.

(3) The design value of the resistance of an angle in uniform tension connected through one leg, or other types of sections connected through outstands, should be determined as specified in EN 1993-1-8:2024, 5.11.

#### 8.1.3 Axial compression

(1) The design value of the compressive force $N_{Ed}$ at each cross-section shall satisfy the criterion in Formula (8.3):

$$ \frac{N_{Ed}}{N_{c,Rd}} \le 1 \tag{8.3} $$

where

$N_{c,Rd}$ is the design value of the resistance of the cross-section for uniform compression according to (2).

(2) The design value of the resistance of a cross-section for uniform compression $N_{c,Rd}$ should be determined as follows:

— if $A_{eff} < A$:

$$ N_{c,Rd} = \frac{A_{eff}\,f_{yb}}{\gamma_{M0}} \tag{8.4} $$

— if $A_{eff} = A$:

$$ N_{c,Rd} = \frac{A\left(f_{yb} + 4\,(f_{ya} - f_{yb})\left(1 - (\bar{\lambda}_e/\bar{\lambda}_{e0})_{max}\right)\right)}{\gamma_{M0}} \le \frac{A\,f_{ya}}{\gamma_{M0}} \tag{8.5} $$

where

$A_{eff}$ is the area of the effective cross-section, accounting for local and distortional buckling in accordance with 7.6, while assuming a uniform compressive stress equal to $f_{yb}$, and in the case of trapezoidal sheeting, the area of the effective cross-section using the basic effective width $s_{eff,0}$ for all effective parts of the web between the stiffeners;

$A$ is the area of the gross cross-section;

$f_{ya}$ is the average yield strength, see 5.2.2;

$f_{yb}$ is the basic yield strength, see 5.2.2;

$(\bar{\lambda}_e/\bar{\lambda}_{e0})_{max}$ is the largest value of the slenderness ratio $\bar{\lambda}_e/\bar{\lambda}_{e0}$ over all plane elements comprising the cross-section. The slenderness values $\bar{\lambda}_e$ and $\bar{\lambda}_{e0}$ should be determined as follows, depending on the type of plane element:

— for internal compression elements:

$$ \bar{\lambda}_e = \bar{\lambda}_p \quad \text{and} \quad \bar{\lambda}_{e0} = 0,673, \quad \text{see 7.6.2}; \tag{8.6} $$

— for outstand compression elements:

$$ \bar{\lambda}_e = \bar{\lambda}_p \quad \text{and} \quad \bar{\lambda}_{e0} = 0,748, \quad \text{see 7.6.2}; \tag{8.7} $$

— for elements with edge or intermediate stiffeners:

$$ \bar{\lambda}_e = \bar{\lambda}_d \quad \text{and} \quad \bar{\lambda}_{e0} = 0,65, \quad \text{see 7.6.3}. \tag{8.8} $$

(3) The axial force in a member may be assumed to act at the centroid of its gross cross-section.

**NOTE** Further analysis can give a more accurate distribution of the internal forces.

(4) The design value of the compressive resistance of a cross-section, as calculated using 8.1.3(2), constitutes the resistance against an axial load acting at the centroid of the effective cross-section. If the centroid of the effective cross-section does not coincide with the centroid of the gross cross-section, the additional bending moments caused by the shifts $e_{Ny}$ and $e_{Nz}$ of the centroid (see Figure 8.1) should be taken into account, using the interaction formulae given in 8.1.8. When a shift of the neutral axis has a favourable effect on the cross-sectional resistance, this shift should be neglected, but only if the shift has been calculated at the yield stress and not with the actual compressive stresses under the acting loads.

![[images/en1993_3_fig81.png]]

*Figure 8.1 — Effective cross-section in compression* *(PDF 88, печатная с. 84)*

#### 8.1.4 Bending

##### 8.1.4.1 Elastic and elastic-plastic resistance with first yielding at the compression flange

(1) The design value of the bending moment $M_{Ed}$ at each cross-section shall satisfy the criterion in Formula (8.9):

$$ \frac{M_{Ed}}{M_{c,Rd}} \le 1 \tag{8.9} $$

where

$M_{c,Rd}$ is the design value of the bending moment resistance of the cross-section in bending according to (2).

(2) The design value of the bending moment resistance $M_{c,Rd}$ of a cross-section in bending about one principal axis should be determined as follows (see Figure 8.2):

— if $W_{eff} < W_{el}$

$$ M_{c,Rd} = \frac{W_{eff}\,f_{yb}}{\gamma_{M0}} \tag{8.10} $$

— if $W_{eff} = W_{el}$ and the conditions listed in (3) are satisfied:

$$ M_{c,Rd} = \frac{\left(W_{el}\,f_{yb} + 3\,(W_{pl}f_{ya} - W_{el}f_{yb})\left(1 - (\bar{\lambda}_e/\bar{\lambda}_{e0})_{max}\right)\right)}{\gamma_{M0}} \le \frac{W_{pl}\,f_{ya}}{\gamma_{M0}} \tag{8.11} $$

where

$W_{eff}$ is the elastic section modulus of the effective cross-section, accounting for local and distortional buckling in accordance with 7.6, see also (5);

$W_{el}$ is the elastic section modulus of the gross cross-section;

$W_{pl}$ is the plastic section modulus of the gross cross-section;

$f_{ya}$ is the average yield strength, see 5.2.2;

$f_{yb}$ is the basic yield strength, see 5.2.2;

$(\bar{\lambda}_e/\bar{\lambda}_{e0})_{max}$ is the largest value of the slenderness ratio $\bar{\lambda}_e/\bar{\lambda}_{e0}$ over all plane elements comprising the cross-section. The relative slenderness values $\bar{\lambda}_e$ and $\bar{\lambda}_{e0}$ should be determined as follows, depending on the type of plane element:

a) For plane elements with or without stiffeners, with the exception of webs of trapezoidal sheeting:

• for internal compression elements:

$$ \bar{\lambda}_e = \bar{\lambda}_p \quad \text{and} \quad \bar{\lambda}_{e0} = 0,5 + \sqrt{0,25 - 0,055\,(3 + \psi)} \tag{8.12} $$

where

$\psi$ is the stress ratio, see 7.6.2;

• for outstand compression elements:

$$ \bar{\lambda}_e = \bar{\lambda}_p \quad \text{and} \quad \bar{\lambda}_{e0} = 0,748, \quad \text{see 7.6.2}; \tag{8.13} $$

• for elements with edge or intermediate stiffeners:

$$ \bar{\lambda}_e = \bar{\lambda}_d \quad \text{and} \quad \bar{\lambda}_{e0} = 0,65, \quad \text{see 7.6.3}; \tag{8.14} $$

b) For webs of trapezoidal sheeting according to 7.6.4.3:

• for webs of trapezoidal sheeting without any stiffeners in the compression zone:

$$ \frac{\bar{\lambda}_e}{\bar{\lambda}_{e0}} = \frac{s_n}{s_{eff,1} + s_{eff,n}} \tag{8.15} $$

• for webs of trapezoidal sheeting with one or two intermediate stiffeners in the compression zone:

$$ \bar{\lambda}_e = \bar{\lambda}_d \quad \text{and} \quad \bar{\lambda}_{e0} = 0,65, \quad \text{see 7.6.2}; \tag{8.16} $$

with:

$$ \frac{\bar{\lambda}_e}{\bar{\lambda}_{e0}} = \frac{s_n}{s_{eff,1} + s_{eff,2}} \quad \text{for the portion of the web between the compression flange and the first stiffener} \tag{8.17} $$

$$ \frac{\bar{\lambda}_e}{\bar{\lambda}_{e0}} = \frac{s_n}{s_{eff,3} + s_{eff,n}} \quad \text{for the portion of the web between the neutral axis and the stiffener in a web with one stiffener in the compression zone} \tag{8.18} $$

$$ \frac{\bar{\lambda}_e}{\bar{\lambda}_{e0}} = \frac{s_n}{s_{eff,3} + s_{eff,4}} \quad \text{for the portion of the web between two stiffeners} \tag{8.19} $$

$$ \frac{\bar{\lambda}_e}{\bar{\lambda}_{e0}} = \frac{s_n}{s_{eff,5} + s_{eff,n}} \quad \text{for the portion of the web nearest to the neutral axis in a web with two stiffeners in the compression zone} \tag{8.20} $$

where

$s_n$ is the length indicated in Figure 7.10;

$s_{eff,1}$ to $s_{eff,n}$ are given by Formulae (7.54) to (7.59) and illustrated in Figure 7.10.

**NOTE** The bending moment resistance resulting from Formula (8.11) is plotted as a function of the relative slenderness in Figure 8.2.

![[images/en1993_3_fig82.png]]

*Figure 8.2 — Bending moment resistance as a function of slenderness* *(PDF 90, печатная с. 86)*

(3) Formula (8.11) may be applied provided that the following conditions are simultaneously satisfied:

a) The bending moment is applied about only one principal axis of the cross-section;

b) The member is not subject to torsion or to global buckling;

c) The angle $\phi$ between the web and the flange (see Figure 8.5) is larger than 60°.

(4) If $W_{eff} = W_{el}$ and the conditions in (3)b or (3)c are not fulfilled, the design value of the bending moment resistance of a cross-section in bending about one principal axis may be determined from Formula (8.21):

$$ M_{c,Rd} = \frac{W_{el}\,f_{ya}}{\gamma_{M0}} \tag{8.21} $$

(5) The section modulus $W_{eff}$ should be based on an effective cross-section that is subject only to a bending moment about the relevant principal axis, with a maximum stress $\sigma_{max,Ed}$ equal to $f_{yb}/\gamma_{M0}$, allowing for the effects of local and distortional buckling as specified in 7.6. Where shear lag is relevant, allowance should also be made for its effects.

(6) The stress ratio $\psi = \sigma_2/\sigma_1$ used to determine the effective portions of the web may be obtained by considering the effective area of the compression flange, but the area of the gross cross-section of the web, as illustrated in Figure 8.3.

![[images/en1993_3_fig83.png]]

*Figure 8.3 — Example of an effective cross-section for resistance to bending moments* *(PDF 91, печатная с. 87)*

(7) If yielding occurs first at the compressive edge of the cross-section, the value of $W_{eff}$ should be based on a linear stress distribution across the cross-section.

(8) For biaxial bending the criterion in Formula (8.22) may be satisfied:

$$ \frac{M_{y,Ed}}{M_{cy,Rd}} + \frac{M_{z,Ed}}{M_{cz,Rd}} \le 1 \tag{8.22} $$

where

$M_{y,Ed}$ is the design value of the bending moment about the major principal axis;

$M_{z,Ed}$ is the design value of the bending moment about the minor principal axis;

$M_{cy,Rd}$ is the design value of the bending moment resistance of the cross-section if subject only to a bending moment about the $y$-$y$ axis;

$M_{cz,Rd}$ is the design value of the bending moment resistance of the cross-section if subject only to a bending moment about the $z$-$z$ axis.

(9) Redistribution of the bending moments within the member due to plastification at internal supports may be accounted for in the global analysis, provided the following conditions are met:

— Any residual bending moment resistance at internal supports greater than zero shall be justified by the results from tests according to 12.

— The serviceability limit state provisions given in 9.2 shall be satisfied.

##### 8.1.4.2 Elastic and elastic-plastic resistance with first yielding at the tension flange

(1) The elastic design value of the bending moment resistance $M_{c,Rd}$ may be determined according to Formula (8.10), while the effective cross-section is determined based on the maximum design value of the compressive stress $\sigma_{com,Ed}$ on the compression side, see 7.6.

(2) Provided that the bending moment is applied about only one principal axis of the cross-section, and provided that yielding occurs first at the tension edge, the plastic reserve capacity in the tension zone may be utilized without any strain limit until the maximum compressive stress $\sigma_{com,Ed}$ reaches $f_{yb}/\gamma_{M0}$. The provisions in 8.1.4.2, (2) to (4), only apply to the case of pure bending. For combined axial load and bending, 8.1.7 or 8.1.8 should be used.

(3) The partially plastic section modulus of the effective cross-section $W_{pp,eff}$ should be based on a stress distribution which is bilinear in the tension zone but linear in the compression zone.

(4) In the absence of a more detailed analysis, the effective width $b_{eff}$ of an element subject to a stress gradient may be obtained according to 7.6.2, with $b_c$ determined from the bilinear stress distribution as indicated in Figure 8.4 and while assuming $\psi = -1$.

(5) 8.1.4.1(9) applies.

![[images/en1993_3_fig84.png]]

*Figure 8.4 — Depth of the compression zone for the determination of the effective widths* *(PDF 92, печатная с. 88)*

##### 8.1.4.3 Effects of shear lag

(1) The effects of shear lag should be taken into account according to EN 1993-1-5.

(2) The effects of shear lag may be neglected for sheeting and members satisfying the dimensional limits indicated in 7.4.

**NOTE** The effects of shear lag in liner trays have been taken into account in 11.2.2.2.

##### 8.1.4.4 Special provisions for curved sheeting and sections

(1) Curved sheeting or members may be designed while accounting for the arching effect.

(2) Curved sheeting designed without accounting for the arching effect shall only be used within the limits of the design thicknesses and the radii of curvature given in Table 8.1.

**Table 8.1 — Range of validity of curved sheeting design without accounting for the arching effect** *(PDF 92, печатная с. 88)*

| Type of profile | Design thickness (mm) | Radius of curvature $R$ (m) |
| :--- | :---: | :---: |
| Trapezoidal profile | 0,59 | $5,6 \le R \le 32,9$ |
|  | 0,96 | $6,4 \le R \le 25,8$ |
| Sinusoidal or similar sheeting | 0,59 | $4,3 \le R \le 11,5$ |
|  | 0,96 | $3,8 \le R \le 17,2$ |

For intermediate values of the design thickness, the limits of the radius of curvature $R$ may be interpolated.

(3) The design value of the bending moment resistance of curved sheeting without accounting for the arching effect may be determined on the basis of the design value of the bending moment resistance of the corresponding flat (i.e. not-curved) sheeting from Formula (8.23):

$$ \tilde{M}_{c,Rd} = 0,9 \cdot M_{c,Rd} \tag{8.23} $$

where

$\tilde{M}_{c,Rd}$ is the design value of the bending moment resistance of curved sheeting without accounting for the arching effect;

$M_{c,Rd}$ is the design value of the bending moment resistance of corresponding flat sheeting.

#### 8.1.5 Shear

(1) The design value of the shear force $V_{Ed}$ at each cross-section shall satisfy the criterion in Formula (8.24):

$$ \frac{V_{Ed}}{V_{b,Rd}} \le 1 \tag{8.24} $$

where

$V_{b,Rd}$ is the design value of the shear resistance of the cross-section in the plane of the web according to (2).

(2) The design value of the shear resistance $V_{b,Rd}$ in the plane of the web should be determined from Formula (8.25):

$$ V_{b,Rd} = \frac{\dfrac{h_w}{\sin\phi}\,t\,f_{bv}}{\gamma_{M0}} \tag{8.25} $$

where

$f_{bv}$ is the shear strength, accounting for shear buckling, according to Table 8.2;

$h_w$ is the depth of the web between the midlines of the flanges, see Table 7.3(c);

$\phi$ is the angle of the web relative to the flanges, see Figure 8.5.

The design value of the shear resistance perpendicular to the flanges should be determined from Formula (8.26):

$$ V_{w,Rd} = V_{b,Rd}\,\sin\phi \tag{8.26} $$

**Table 8.2 — Shear buckling strength $f_{bv}$** *(PDF 93, печатная с. 89)*

| Relative web slenderness | Web without stiffening at the support | Web with stiffening at the support $^a$ |
| :---: | :---: | :---: |
| $\bar{\lambda}_w \le 0,83$ | $0,58\,f_{yb}$ | $0,58\,f_{yb}$ |
| $0,83 < \bar{\lambda}_w < 1,4$ | $\dfrac{0,48\,f_{yb}}{\bar{\lambda}_w}$ | $\dfrac{0,48\,f_{yb}}{\bar{\lambda}_w}$ |
| $\bar{\lambda}_w \ge 1,4$ | $\dfrac{0,67\,f_{yb}}{\bar{\lambda}_w^2}$ | $\dfrac{0,48\,f_{yb}}{\bar{\lambda}_w}$ |

$^a$ Stiffening at the support, such as cleats, arranged to prevent distortion of the web and designed to resist the support reaction.

(3) The relative web slenderness $\bar{\lambda}_w$ should be determined as follows:

— for webs without longitudinal stiffeners:

$$ \bar{\lambda}_w = 0,346\,\frac{s_w}{t}\sqrt{\frac{f_{yb}}{E}} \tag{8.27} $$

— for webs with longitudinal stiffeners, see Figure 8.5:

$$ \bar{\lambda}_w = 0,346\,\frac{s_d}{t}\sqrt{\frac{5,34\,f_{yb}}{k_\tau\,E}} \quad \text{but} \quad \bar{\lambda}_w \ge 0,346\,\frac{s_p}{t}\sqrt{\frac{f_{yb}}{E}} \tag{8.28} $$

with

$$ k_\tau = 5,34 + \frac{2,10}{t}\left(\frac{\sum I_{st}}{s_d}\right)^{1/3} \tag{8.29} $$

where

$I_{st}$ is the moment of inertia of an individual longitudinal stiffener, as defined in 7.6.4.3(7), about the axis a-a, as indicated in Figure 8.5;

$s_d$ is the total developed slant height of the web, as indicated in Figure 8.5;

$s_p$ is the slant height of the widest plane element in the web, as indicated in Figure 8.5;

$s_w$ is the slant height of the web, as shown in Figure 8.5, defined by the distance between the midpoints of the corners, see Table 7.3(c).

![[images/en1993_3_fig85.png]]

(a) geometry  (b) web with one stiffener  (c) web with two stiffeners

*Figure 8.5 — Longitudinally stiffened web* *(PDF 94, печатная с. 90)*

#### 8.1.6 Resistance to transverse forces

##### 8.1.6.1 General

(1) To avoid crushing or crippling of a web subject to a support reaction or other transverse force applied through the flange, the design value of the transverse force $F_{Ed}$ shall satisfy the criterion in Formula (8.30):

$$ \frac{F_{Ed}}{R_{w,Rd}} \le 1 \tag{8.30} $$

where

$R_{w,Rd}$ is the design value of the resistance to transverse forces of the web.

(2) The design value of the resistance to transverse forces of a web $R_{w,Rd}$ should be obtained as follows:

a) for an unstiffened web:

• for a cross-section with a single web: see 8.1.6.2;

• for any other case, including sheeting: see 8.1.6.3;

b) for a stiffened web: see 8.1.6.4.

(3) Where the total load or support reaction is applied only through a cleat fastened to the web, the resistance of the web to the transverse force does not need to be considered.

##### 8.1.6.2 Cross-sections with a single unstiffened web

(1) For a cross-section with a single unstiffened web, as shown in the examples provided in Figure 8.6, the design value of the resistance of the web to transverse forces may be determined as specified in (6), provided that the cross-section satisfies the criteria given in Table 8.3.

![[images/en1993_3_fig86.png]]

**Key**
1 unstiffened C-section
2 stiffened C-section
3 stiffened Z-section
4 built-up I-sections
5 nested Z-sections (fastening between the two webs at the end of overlaps assumed)

*Figure 8.6 — Cross-sections with a single web — application range of 8.1.6.2* *(PDF 95, печатная с. 91)*

**Table 8.3 — Design of cross-sections with a single web — application range** *(PDF 96, печатная с. 92)*

| Fastening to support | $t$ [mm] | $f_y$ [N/mm²] | $r/t$ | $l_{sb}/t$ | $h/t$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **(1) Unstiffened C-sections (see Figure 8.6)** | | | | | |
| fastened | 0,6–6,0 | 250–600 | $\le 4$ | $\le 100$ | $\le 200$ |
| unfastened | 1,0–6,0 | 250–600 | $\le 4$ | $\le 100$ | $\le 200$ |
| **(2) Stiffened C-sections (see Figure 8.6)** | | | | | |
| fastened | 0,6–3,1 | 160–600 | $\le 10$ | $\le 170$ | $\le 270$ |
| unfastened | 0,6–3,1 | 160–600 | $\le 5$ | $\le 170$ | $\le 270$ |
| **(3) Stiffened Z-sections (see Figure 8.6)** | | | | | |
| fastened | 1,0–3,0 | 320–500 | $\le 10$ | $\le 100$ | $\le 200$ |
| unfastened | 1,5–3,0 | 320–500 | $\le 5$ | $\le 100$ | $\le 200$ |
| **(4) Built-up I-sections (see Figure 8.6)** | | | | | |
| fastened | 1,0–4,0 | 200–450 | $\le 5$ | $\le 100$ | $\le 270$ |
| unfastened | 1,0–4,0 | 200–450 | $\le 5$ | $\le 100$ | $\le 270$ |
| **(5) Nested Z-sections (see Figure 8.6)** | | | | | |
| fastened | 1,0–3,0 | 320–500 | $\le 10$ | $\le 100$ | $\le 200$ |
| unfastened | 1,0–3,0 | 320–500 | $\le 10$ | $\le 100$ | $\le 200$ |

(2) The nominal length of stiff bearing should meet the general limitation of $l_{sb} \le 200$ mm. For larger lengths of stiff bearing, the approach may be applied, but $l_{sb}$ should be reduced to 200 mm.

If the support consists of a single cold-formed steel member with a cross-section with one web, in absence of a detailed analysis, the effective bearing length of the support may be determined according to 8.1.6.3 (5).

(3) For larger values of $t$ or $f_{yb}$, the approach may be applied, but the values should be reduced to the maximum values given in Table 8.3.

(4) In members with an I-shaped cross-section built up from two channels, or with a similar cross-section in which two components are connected through their webs, the connections should be located as close to the flanges of the member as practical.

(5) If a cleat of sufficient stiffness is provided, the coefficients $k_{lsb}$ given for built-up I-sections may be used for either C-sections or Z-sections with (additionally) fastened or unfastened flanges, provided that the nominal length of stiff bearing $l_{sb}$ is taken as the minimum value of the length of stiff bearing and the width of the cleat from Formula (8.31), see Figure 8.7:

$$ l_{sb} = \min\{b_f; b_{cleat}\} \le 200\ \text{mm} \tag{8.31} $$

where

$b_f$ is the actual length of stiff bearing, typically the width of the flange, see Figure 8.7;

$b_{cleat}$ is the width of the cleat.

Sufficient stiffness of the cleat may be assumed if the criterion in Formula (8.32) is satisfied:

$$ t_{cleat} \ge t\sqrt[3]{\frac{2h}{l_{sb}}} \tag{8.32} $$

![[images/en1993_3_fig87.png]]

*Figure 8.7 — Nominal length of stiff bearing $l_{sb}$ for fastening to cleats* *(PDF 97, печатная с. 93)*

(6) For cross-sections which satisfy the criteria specified in Table 8.3, the design value of the resistance to transverse forces of a web $R_{w,Rd}$ should be determined from Formula (8.33):

$$ R_{w,Rd} = k_{0,sb}\cdot\frac{t^2\sqrt{E\,f_{yb}}}{\gamma_{M1}}\left(1 - k_{r,sb}\sqrt{\frac{r}{t}}\right)\left(1 + k_{l,sb}\sqrt{\frac{l_{sb}}{t}}\right)\left(1 - k_{h,sb}\sqrt{\frac{h}{t}}\right) \tag{8.33} $$

where

$k_{0,sb}$, $k_{r,sb}$, $k_{l,sb}$, $k_{h,sb}$ are coefficients specified in Table 8.4 depending on the loading conditions listed in Table 8.5;

$t$ is the design thickness;

$E$ is the elastic modulus;

$f_{yb}$ is the basic yield strength;

$h$ is the overall depth of the cross-section, see Figure 8.7;

$r$ is the internal radius of the corners;

$l_{sb}$ is the nominal length of stiff bearing. If two transverse forces equal in magnitude act on opposite sides of the web, but are distributed over unequal bearing lengths, the smaller value of $l_{sb}$ should be used.

**NOTE** For details of the fastenings of sections to support, see Figure 8.8.

**Table 8.4 — Coefficients $k_{i,sb}$ for calculating the resistance to transverse forces** *(PDF 98, печатная с. 94)*

| No | Loading condition | Fastening to support | $k_{0,sb}$ | $k_{r,sb}$ | $k_{l,sb}$ | $k_{h,sb}$ |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| **(1) Unstiffened C-sections (see Figure 8.6)** | | | | | | |
| 1 | EOF | fastened | 0,157 | 0,074 | 0,231 | 0,024 |
|  |  | unfastened | 0,085 | 0,188 | 0,640 | 0,044 |
| 2 | IOF | fastened | 0,193 | 0,045 | 0,219 | 0,000 |
|  |  | unfastened | 0,222 | 0,002 | 0,120 | 0,000 |
| 3 | ETF | fastened | 0,075 | 0,092 | 0,278 | 0,026 |
|  |  | unfastened | 0,075 | 0,092 | 0,278 | 0,026 |
| 4 | ITF | fastened | 0,263 | 0,076 | 0,126 | 0,037 |
|  |  | unfastened | 0,263 | 0,076 | 0,126 | 0,037 |
| **(2) Stiffened C-sections (see Figure 8.6)** | | | | | | |
| 1 | EOF | fastened | 0,266 | 0,165 | 0,155 | 0,032 |
|  |  | unfastened | 0,251 | 0,211 | 0,148 | 0,039 |
| 2 | IOF | fastened | 0,627 | 0,151 | 0,098 | 0,036 |
|  |  | unfastened | 0,594 | 0,143 | 0,049 | 0,033 |
| 3 | ETF | fastened | 0,200 | 0,109 | 0,142 | 0,046 |
|  |  | unfastened | 0,291 | 0,383 | 0,095 | 0,041 |
| 4 | ITF | fastened | 0,558 | 0,102 | 0,053 | 0,028 |
|  |  | unfastened | 1,202 | 0,232 | 0,000 | 0,051 |
| **(3) Stiffened Z-sections (see Figure 8.6)** | | | | | | |
| 1 | EOF | fastened | 0,162 | 0,094 | 0,239 | 0,029 |
|  |  | unfastened | 0,120 | 0,000 | 0,024 | 0,008 |
| 2 | IOF | fastened | 0,324 | 0,094 | 0,239 | 0,029 |
|  |  | unfastened | 0,240 | 0,000 | 0,024 | 0,008 |
| 3 | ETF | fastened | 0,308 | 0,000 | 0,075 | 0,049 |
|  |  | unfastened | – | – | – | – |
| 4 | ITF | fastened | 0,606 | 0,061 | 0,082 | 0,035 |
|  |  | unfastened | – | – | – | – |
| **(4) Built-up I-sections (see Figure 8.6)** | | | | | | |
| 1 | EOF | fastened or unfastened | 0,179 | 0 | 0,225 | 0 |
| 2 | IOF | fastened or unfastened | 0,580 | 0,163 | 0,066 | 0 |
| 3 | ETF | fastened or unfastened | 0,439 | 0,292 | 0,0528 | 0,0344 |
| 4 | ITF | fastened or unfastened | 0,768 | 0,179 | 0,0699 | 0,0335 |
| **(5) Nested Z-sections (see Figure 8.6)** | | | | | | |
| 1 | IOF | fastened or unfastened | 0,235 | 0,200 | 0,187 | 0 |

**Table 8.5 — Loading conditions** *(PDF 99, печатная с. 95)*

| No | Loading condition | Loading pattern | Criterion |
|---|---|---|---|
| 1 | EOF – end one-flange loading | ![[images/en1993_3_sch85_r1.png]] | $l_{end} \le 1{,}5\,h$ |
| 2 | IOF – internal one-flange loading | ![[images/en1993_3_sch85_r2.png]] | $l_{end} > 1{,}5\,h$ |
| 3 | ETF – end two-flange loading | ![[images/en1993_3_sch85_r3.png]] | $l_{end} \le 1{,}5\,h$<br>$l_{spac} \le 1{,}5\,h$ |
| 4 | ITF – internal two-flange loading | ![[images/en1993_3_sch85_r4.png]] | $l_{end} > 1{,}5\,h$<br>$l_{spac} \le 1{,}5\,h$ |

![[images/en1993_3_fig88.png]]

*Figure 8.8 — Fastening of sections to support* *(PDF 99, печатная с. 95)*

##### 8.1.6.3 Cross-sections with two or more unstiffened webs

(1) For cross-sections containing two or more webs, including sheeting (see Figure 8.9), the design value of resistance to transverse forces of an unstiffened web should be determined as specified in (2), provided that both of the following conditions are satisfied:

— the sum of the bearing length $l_{sb}$ and the clear distance $l_{end}$ from the end of the bearing length to a free end should be at least 40 mm, i.e. $l_{sb} + l_{end} \ge 40$ mm;

— clear distance $l_{end}$ from the end of the bearing length to a free end is at least 40 mm, see Table 8.6;

— the cross-section satisfies the following criteria:

$$ r/t \le 10 \tag{8.34} $$

$$ h/t \le 200\,\sin\phi \tag{8.35} $$

$$ 45^\circ \le \phi \le 90^\circ \tag{8.36} $$

where

$h$ is the depth of the web;

$r$ is the internal radius of the corners;

$\phi$ is the angle of the web relative to the flanges [degrees].

![[images/en1993_3_fig89.png]]

*Figure 8.9 — Examples of cross-sections with two or more webs* *(PDF 100, печатная с. 96)*

(2) If the conditions in (1) are satisfied, then the design value of the resistance to transverse forces $R_{w,Rd}$ of each web of the cross-section should be determined from Formula (8.37):

$$ R_{w,Rd} = K_1\,\frac{t^2\sqrt{E\,f_{yb}}}{\gamma_{M1}}\left(1 - 0,1\sqrt{\frac{r}{t}}\right)\left(0,5 + \sqrt{\frac{0,02\,l_{bl}}{t}}\right)\left(2,4 + \left(\frac{\Phi}{90}\right)^2\right) \tag{8.37} $$

where

$l_{bl}$ is the effective bearing length, dependent on the relevant loading category, as specified in (3), and the nominal length of stiff bearing, as specified in (4);

$K_1$ is a coefficient dependent on the relevant loading category, as specified in (3).

(3) The values of $l_{bl}$ and $K_1$ should be obtained from (5) and (6), respectively. A distinction should be made between two loading categories (1 and 2) based on the clear distance $l_{spac}$ between the local load and the nearest support, or the clear distance $l_{end}$ from the support reaction or local load to a free end, see Table 8.6. Category 1 covers cases where the load acts in close proximity to a support or free edge, while Category 2 covers the complementary cases.

(4) The nominal length of stiff bearing $l_{sb}$ is the actual length over which the transverse forces are applied, e.g. the width of the top flange of the supporting member. The following exceptions apply:

— When the support consists of a round tube, a value of 10 mm should be used for the nominal length of stiff bearing $l_{sb}$.

— When the supporting member consists of two cold-formed steel sections with one web each (in a back-to-back configuration) $l_{sb}$ may be taken as two times the value of the single section.

(5) The value of the effective bearing length $l_{bl}$ should be taken as follows:

a) for Category 1:

• If the support consists of cold-formed steel members:

$$ l_{bl} = 10\ \text{mm} \tag{8.38} $$

• If the support consists of other types of members:

$$ l_{bl} = 10\ \text{mm} \quad \text{if } l_{end} + l_{sb} < h \tag{8.39} $$

$$ l_{bl} = 10 + \frac{(l_{end} + l_{sb} - h)(l_{sb} - 10)}{h/2 + l_{sb}}\ [\text{mm}] \quad \text{if } l_{end} + l_{sb} \ge h, \text{ but } l_{end} < 1,5h \tag{8.40} $$

where

$l_{end}$ is the clear distance from the end of the bearing length to a free end [in mm];

$l_{sb}$ is the nominal length of stiff bearing [in mm];

$h$ is the depth of the web [in mm].

b) for Category 2:

• If the support consists of a single cold-formed steel member with a cross-section with one web:

$$ l_{bl} = \min\{17,5\,t_{supp} - 6\ \text{mm};\ 50\ \text{mm};\ l_{sb}\} \tag{8.41} $$

where

$t_{supp}$ is the design thickness of the flange of the supporting member;

$l_{sb}$ is the nominal length of stiff bearing.

• If the support consists of a single cold-formed steel member with a cross-section with one web subject to torsion:

$$ l_{bl} = 10\ \text{mm} \tag{8.42} $$

**NOTE** The section can be considered subject to torsion when its shear centre is outside either the area under the top flange (e.g. in a channel or C-section) or the area above the support (for the cases where the loads act at the top or bottom of the member, respectively) and torsion is not restrained by other structural elements.

• If the support consists of other types of members:

$$ l_{bl} = l_{sb} \tag{8.43} $$

where

$l_{sb}$ is the nominal length of stiff bearing.

The maximum design value of the effective bearing length is $l_{bl} = 200$ mm.

**Table 8.6 — Loads and support reactions — Loading categories for cross-sections with two or more webs** *(PDF 102, печатная с. 98)*

| Loading pattern | Loading category and criterion |
|---|---|
| ![[images/en1993_3_sch86_r1.png]] | Category 1:<br>— load applied with a clear distance $l_{spac} \le 1{,}5\,h$ to the nearest support; |
| ![[images/en1993_3_sch86_r2.png]] | Category 1:<br>— load applied with a clear distance $l_{end} \le 1{,}5\,h$ to a free end; |
| ![[images/en1993_3_sch86_r3.png]] | Category 1:<br>— end support reaction with a clear distance $l_{end} \le 1{,}5\,h$ to a free end. |
| ![[images/en1993_3_sch86_r4.png]] | Category 2:<br>— load applied with a clear distance $l_{spac} > 1{,}5\,h$ to the nearest support; |
| ![[images/en1993_3_sch86_r5.png]] | Category 2:<br>— load applied with a clear distance $l_{end} > 1{,}5\,h$ to a free end; |
| ![[images/en1993_3_sch86_r6.png]] | Category 2:<br>— end support reaction with a clear distance $l_{end} > 1{,}5\,h$ to a free end; |
| ![[images/en1993_3_sch86_r7.png]] | Category 2:<br>— internal support reaction with no localized loading applied within a distance of $1{,}5\,h$. |

(6) The value of the coefficient $K_1$ should be determined as follows:

a) for Category 1:

• For sheeting with opposite loading:

$$ K_1 = 0,075 \tag{8.44} $$

• for sheeting near a clear end:

$$ K_1 = 0,18\sqrt{\frac{l_{end} + l_{sb}}{1,5\,h}} \le 0,15 \tag{8.45} $$

• for liner trays and hat sections:

$$ K_1 = 0,057 \tag{8.46} $$

b) for Category 2:

• for sheeting:

$$ K_1 = 0,15 \tag{8.47} $$

• for liner trays and hat sections:

$$ K_1 = 0,115 \tag{8.48} $$

##### 8.1.6.4 Stiffened webs

(1) The design value of resistance to transverse forces of a stiffened web may be determined as specified in (2) for cross-sections with longitudinal web stiffeners which are folded in such a way that the two web folds are on opposite sides of the line connecting the end points of the web. These end points should be determined as the points of intersection of the midline of the web with the midlines of the flanges, as shown in Figure 8.10. In addition, for (2) to be valid the condition in Formula (8.49) should be satisfied:

$$ 2 \le \frac{e_{w,max}}{t} < 12 \tag{8.49} $$

where

$e_{w,max}$ is the larger eccentricity of the folds relative to the line connecting the end points of the web.

(2) For cross-sections satisfying the conditions specified in (1), the design value of resistance to transverse forces of a stiffened web may be determined by multiplying the design value of resistance of a corresponding unstiffened web, obtained from 8.1.6.2 or 8.1.6.3 as appropriate, by the factor $k_{st,w}$ taken from Formula (8.50):

$$ k_{st,w} = 1,45 - 0,05\,\frac{e_{w,max}}{t} \quad \text{but} \quad k_{st,w} \le 0,95 + 35000\,t^2\,\frac{e_{w,min}}{(b_{df}^2\,s_{pF})} \tag{8.50} $$

where

$b_{df}$ is the developed width of the flange, see Figure 8.10;

$e_{w,min}$ is the smaller eccentricity of the folds relative to the line connecting the end points of the web;

$s_{pF}$ is the slant height of the plane web element nearest to the flange where the transverse forces are applied, see Figure 8.10.

![[images/en1993_3_fig810.png]]

*Figure 8.10 — Stiffened webs* *(PDF 104, печатная с. 100)*

##### 8.1.6.5 Line load or point load on trapezoidal sheeting

(1) To verify the resistance to transverse forces in the case of point loads or line loads on trapezoidal sheeting, the nature of the load distribution (here to be understood as the distribution of load perpendicular to the span) should be taken into account, a distinction being made between the direct loading of one or two adjacent ribs (direct load distribution) and indirect load distribution (i.e. loading via load-bearing intermediate systems).

(2) In the case of direct load distribution without intermediate systems the proportion of load carried by each rib in the design check should be determined according to 11.3.1.

(3) If the load is distributed by hot-rolled steel, cold-formed steel, timber or concrete members, the distribution system should be designed to distribute the loading effectively.

#### 8.1.7 Combined tension and bending

(1) Cross-sections subject to combined axial tension $N_{Ed}$ and bending moments $M_{y,Ed}$ and $M_{z,Ed}$ should satisfy the criterion in Formula (8.51):

$$ \frac{N_{Ed}}{N_{t,Rd}} + \frac{M_{y,Ed}}{M_{cy,Rd,ten}} + \frac{M_{z,Ed}}{M_{cz,Rd,ten}} \le 1 \tag{8.51} $$

where

$N_{t,Rd}$ is the design value of the resistance of the cross-section in uniform tension, see 8.1.2;

$M_{cy,Rd,ten}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the tension side, if subject only to bending moment about the $y$-$y$ axis, see 8.1.4;

$M_{cz,Rd,ten}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the tension side, if subject only to a bending moment about the $z$-z axis, see 8.1.4.

(2) If $M_{cy,Rd,com} \le M_{cy,Rd,ten}$ or $M_{cz,Rd,com} \le M_{cz,Rd,ten}$, the criterion in Formula (8.52) should also be satisfied:

$$ \frac{M_{y,Ed}}{M_{cy,Rd,com}} + \frac{M_{z,Ed}}{M_{cz,Rd,com}} - \frac{N_{Ed}}{N_{t,Rd}} \le 1 \tag{8.52} $$

where

$M_{cy,Rd,com}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the compression side, if subject only to a bending moment about the $y$-$y$ axis, see 8.1.4;

$M_{cz,Rd,com}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the compression side, if subject only to a bending moment about the $z$-$z$ axis, see 8.1.4.

#### 8.1.8 Combined compression and bending

(1) Cross-sections subject to combined axial compression $N_{Ed}$ and bending moments $M_{y,Ed}$ and $M_{z,Ed}$ should satisfy the criterion in Formula (8.53):

$$ \frac{N_{Ed}}{N_{c,Rd}} + \frac{M_{y,Ed} + \Delta M_{y,Ed}}{M_{cy,Rd,com}} + \frac{M_{z,Ed} + \Delta M_{z,Ed}}{M_{cz,Rd,com}} \le 1 \tag{8.53} $$

where

$N_{c,Rd}$ is the design value of the resistance of the cross-section in uniform compression, see 8.1.3;

$M_{cy,Rd,com}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the compression side, if subject only to a bending moment about the $y$-$y$ axis, see 8.1.7(2);

$M_{cz,Rd,com}$ is the design value of the bending moment resistance of the cross-section using the section modulus for the compression side, if subject only to a bending moment about the $z$-$z$ axis, see 8.1.7(2).

(2) The additional bending moments $\Delta M_{y,Ed}$ and $\Delta M_{z,Ed}$ due to shifts of the centroidal axes of the effective cross-section should be taken as:

$$ \Delta M_{y,Ed} = N_{Ed} \cdot e_{Ny} \tag{8.54} $$

$$ \Delta M_{z,Ed} = N_{Ed} \cdot e_{Nz} \tag{8.55} $$

where

$e_{Ny}$ and $e_{Nz}$ are the shifts of the $y$-$y$ and $z$-$z$ centroidal axes of the effective cross-section in uniform compression, see 8.1.3(4).

(3) If $M_{cy,Rd,ten} \le M_{cy,Rd,com}$ or $M_{cz,Rd,ten} \le M_{cz,Rd,com}$, the criterion in Formula (8.56) should also be satisfied:

$$ \frac{M_{y,Ed} + \Delta M_{y,Ed}}{M_{cy,Rd,ten}} + \frac{M_{z,Ed} + \Delta M_{z,Ed}}{M_{cz,Rd,ten}} - \frac{N_{Ed}}{N_{c,Rd}} \le 1 \tag{8.56} $$

where

$M_{cy,Rd,ten}$, $M_{cz,Rd,ten}$ are the design values of the bending moment resistances defined in 8.1.7(1).

(4) Alternatively, the provisions in 8.2.5 and Formulae (8.73) to (8.75) may be used, as relevant, with $\chi_y = \chi_z = \chi_{LT} = 1,0$ and $\omega_{x,y} = \omega_{x,z} = \omega_{x,LT} = 1,0$.

#### 8.1.9 Combined axial force, bending moment and shear force

(1) For I-shaped and similar cross-sections subject to the combined actions of an axial force $N_{Ed}$, a major axis bending moment $M_{y,Ed}$ and a shear force $V_{Ed}$ the design value of resistance need not be reduced to account for the presence of the shear force if $V_{Ed} \le 0,5\,V_{w,Rd}$.

If $V_{Ed} > 0,5\,V_{w,Rd}$ the criterion in Formula (8.57) should be satisfied:

$$ \frac{N_{Ed}}{N_{Rd}} + \frac{M_{y,Ed} + \Delta M_{y,Ed}}{M_{cy,Rd}} + \left(1 - \frac{M_{f,Rd}}{M_{pl,Rd}}\right)\left(\frac{2\,V_{Ed}}{V_{w,Rd}} - 1\right)^2 \le 1 \tag{8.57} $$

where

$\Delta M_{y,Ed}$ is the additional bending moment resulting from the shift of the centroid of the effective cross-section relative to the centroid of the gross cross-section, see 8.1.8;

$N_{Rd}$ is the design value of the resistance of the cross-section in uniform tension or compression, as applicable, see 8.1.2 or 8.1.3;

$M_{cy,Rd}$ is the design value of the bending moment resistance of the cross-section for bending about the major principal axis, see 8.1.4;

$V_{w,Rd}$ is the design value of the shear resistance of the web, see 8.1.5(2);

$M_{pl,Rd}$ is the plastic design bending moment resistance of the cross-section consisting of the effective areas of the flanges and the gross area of the web;

$M_{f,Rd}$ is the design value of the bending moment resistance of the cross-section consisting of the effective areas of the flanges only.

For members and sheeting with more than one web $V_{w,Rd}$ is the sum of the design value of resistances of the webs.

#### 8.1.10 Combined axial force, bending moment, shear force and torsion

(1) The longitudinal stresses due to the axial force $N_{Ed}$ and the bending moments $M_{y,Ed}$ and $M_{z,Ed}$ should be based on the respective effective cross-sections, calculated as specified in 8.1.2 to 8.1.4. If the centroid of the effective cross-section does not coincide with the centroid of the gross cross-section, the additional bending moments caused by the axial force and the shifts $e_{Ny}$ and $e_{Nz}$ of the centroidal axes should be taken into account, see Figure 8.1 and 8.1.8).

(2) Where loads are applied eccentrically to the shear centre of the cross-section, the shear centre to be used in determining the effects of the torsional moment should be taken as that of the gross cross-section.

(3) The shear stresses due to transverse shear forces, the shear stresses due to uniform (St.-Venant) torsion and the longitudinal stresses and shear stresses due to warping torsion should all be based on the properties of the gross cross-section.

(4) In cross-sections subject to torsion the criteria in Formulae (8.58) to (8.60) (which are based on the yield strength $f_y$, according to 5.2.2) should be satisfied:

$$ \frac{\sigma_{tot,Ed}}{\dfrac{f_y}{\gamma_{M0}}} \le 1 \tag{8.58} $$

$$ \frac{\tau_{tot,Ed}}{\dfrac{f_{bv}}{\gamma_{M0}}} \le 1 \tag{8.59} $$

$$ \frac{\sqrt{\sigma_{tot,Ed}^2 + \tau_{tot,Ed}^2\left(\dfrac{f_y}{f_{bv}}\right)^2}}{\dfrac{f_y}{\gamma_{M0}}} \le 1,1 \tag{8.60} $$

where

$\sigma_{tot,Ed}$ is the design value of the total longitudinal stress resulting from all simultaneous stress resultants, see (3)(5);

$\tau_{tot,Ed}$ is the design value of the total shear stress resulting from all simultaneous stress resultants, calculated based on the gross cross-section, see (5);

$f_{bv}$ is the shear buckling strength accounting for shear buckling acc. to 8.1.5.

(5) The design values of total longitudinal stress $\sigma_{tot,Ed}$ and the total shear stress $\tau_{tot,Ed}$ should be determined as follows:

$$ \sigma_{tot,Ed} = \sigma_{N,Ed} + \sigma_{My,Ed} + \sigma_{Mz,Ed} + \sigma_{w,Ed} \tag{8.61} $$

$$ \tau_{tot,Ed} = \tau_{Vy,Ed} + \tau_{Vz,Ed} + \tau_{t,Ed} + \tau_{w,Ed} \tag{8.62} $$

where

$\sigma_{My,Ed}$ is the design value of the longitudinal stress due to the bending moment $M_{y,Ed}$ and the additional bending moment $\Delta M_{y,Ed}$ caused by the axial force and the shift of the centroid of the effective cross-section, see 8.1.8 (based on the effective cross-section);

$\sigma_{Mz,Ed}$ is the design value of the longitudinal stress due to the bending moment $M_{z,Ed}$ and the additional bending moment $\Delta M_{z,Ed}$ caused by the axial forces and the shift of the centroid of the effective cross-section, see 8.1.8 (based on the effective cross-section);

$\sigma_{N,Ed}$ is the design value of the longitudinal stress due to the axial force $N_{Ed}$ (based on the effective cross-section);

$\sigma_{w,Ed}$ is the design value of the longitudinal stress due to warping torsion (based on the gross cross-section);

$\tau_{Vy,Ed}$ is the design value of the shear stress due to the transverse shear force $V_{y,Ed}$ (based on the gross cross-section);

$\tau_{Vz,Ed}$ is the design value of the shear stress due to the transverse shear force $V_{z,Ed}$ (based on the gross cross-section);

$\tau_{t,Ed}$ is the design value of the shear stress due to uniform (St.-Venant) torsion (based on the gross cross-section);

$\tau_{w,Ed}$ is the design value of the shear stress due to warping torsion (based on the gross cross-section).

#### 8.1.11 Combined bending moment and localized transverse load or support reaction

(1) Cross-sections subject to the combined actions of a bending moment $M_{Ed}$ and a localized transverse force or support reaction $F_{Ed}$ should satisfy the criteria in Formulae (8.63) to (8.65):

$$ \frac{M_{Ed}}{M_{c,Rd}} \le 1 \tag{8.63} $$

$$ \frac{F_{Ed}}{R_{w,Rd}} \le 1 \tag{8.64} $$

$$ \frac{M_{Ed}}{M_0} + \frac{F_{Ed}}{R_0} \le 1 \tag{8.65} $$

with

$$ M_0 = 1,25\,M_{c,Rd} \tag{8.66} $$

$$ R_0 = 1,25\,R_{w,Rd} \tag{8.67} $$

where

$M_{c,Rd}$ is the design value of the bending moment resistance of the cross-section, see 8.1.4.1(1);

$R_{w,Rd}$ is the design value of the resistance of the web to transverse forces, see 8.1.6.

**NOTE** Formulae (8.63) to (8.67) are graphically presented in Figure 8.11.

(2) For members and sheeting with more than one web $R_{w,Rd}$ is the sum of the design values of the resistances to transverse forces of the individual webs.

![[images/en1993_3_fig811.png]]

*Figure 8.11 — Resistance to combined bending moment and localized transverse load or support reaction* *(PDF 108, печатная с. 104)*

### 8.2 Buckling resistance of members

#### 8.2.1 General

(1) In members with cross-sections that are susceptible to cross-sectional distortion, account should be taken of possible lateral buckling of compression flanges and lateral bending of flanges generally.

(2) The effects of local and distortional buckling should be taken into account as specified in 7.6.

#### 8.2.2 Flexural buckling of members and sheeting subject to compression

(1) The design value of the buckling resistance $N_{b,Rd}$ for flexural buckling should be obtained from EN 1993-1-1 using the appropriate buckling curve from Table 8.7 according to the type of cross-section, axis of buckling and yield strength, see (3).

(2) The buckling curve for a cross-section not included in Table 8.7 may be obtained by analogy.

(3) The design value of the buckling resistance of a cold-formed cross-section should be determined based on either:

— the relative slenderness for flexural buckling according to EN 1993-1-1 in combination with the average yield strength $f_{ya}$ after cold-forming, determined as specified in 5.2.2, provided that $A_{eff} = A$, see 5.2.2(4);

— the relative slenderness for flexural buckling according to EN 1993-1-1 in combination with the basic yield strength $f_{yb}$ in all other cases, see 5.2.2(1).

#### 8.2.3 Torsional buckling and torsional-flexural buckling of members subject to compression

(1) For members with doubly symmetric or point-symmetric cross-sections (e.g. Z-sections with equal flanges), account should be taken of the possibility that the resistance of the member to torsional buckling might be less than its resistance to flexural buckling.

(2) For members with mono-symmetric cross-sections (see Figure 8.12) account should be taken of the possibility that the resistance of the member to torsional-flexural buckling might be less than its resistance to flexural buckling.

![[images/en1993_3_fig812.png]]

*Figure 8.12 — Mono-symmetric cross-sections susceptible to torsional-flexural buckling* *(PDF 109, печатная с. 105)*

(3) Members with an asymmetric cross-section should be designed for torsional-flexural buckling.

(4) The design value of the buckling resistance $N_{b,Rd}$ for torsional or torsional-flexural buckling may be obtained from EN 1993-1-1:2022, 8.3.1.1, using the relevant buckling curve for buckling about the $z$-$z$ axis obtained from Table 8.7.

**Table 8.7 — Appropriate buckling curve for various types of cross-sections** *(PDF 110, печатная с. 106)*

| Type of cross-section | Buckling about axis | Buckling curve |
|---|---|---|
| ![[images/en1993_3_sch87_r1.png]] | any<br><br>any | b<br>if $f_{yb}$ is used<br><br>c<br>if $f_{ya}$ is used |
| ![[images/en1993_3_sch87_r2.png]] | $y$-$y$<br>$z$-$z$ | a<br>b |
| ![[images/en1993_3_sch87_r3.png]] | any | b |
| ![[images/en1993_3_sch87_r4.png]]<br>or other cross-section | any | c |

(5) The elastic critical buckling load $N_{cr,T}$ for torsional buckling of a member subject to compression may be determined from Formula (8.68):

$$ N_{cr,T} = \frac{1}{i_0^2}\left(G I_T + \frac{\pi^2 E I_w}{l_{cr,T}^2}\right) \tag{8.68} $$

with

$$ i_0^2 = i_y^2 + i_z^2 + y_0^2 + z_0^2 \tag{8.69} $$

where

$G$ is the shear modulus;

$I_T$ is the torsional constant of the gross cross-section;

$I_w$ is the warping constant of the gross cross-section;

$i_y$ is the radius of gyration of the gross cross-section about the $y$-$y$ axis;

$i_z$ is the radius of gyration of the gross cross-section about the $z$-$z$ axis;

$l_{cr,T}$ is the buckling length of the member for torsional buckling;

$y_0$, $z_0$ are the shear centre co-ordinates with respect to the centroid of the gross cross-section.

(6) For doubly or point-symmetric cross-sections ($y_0 = z_0 = 0$), the elastic critical buckling load $N_{cr}$ may be determined from Formula (8.70):

$$ N_{cr} = N_{cr,i} \tag{8.70} $$

where

$N_{cr,i}$ is the minimum of $N_{cr,y}$, $N_{cr,z}$ and $N_{cr,T}$.

(7) For cross-sections that are symmetric about the $y$-$y$ axis ($z_0 = 0$), the elastic critical buckling load $N_{cr,TF}$ for torsional-flexural buckling may be determined from Formula (8.71):

$$ N_{cr,TF} = \frac{N_{cr,y}}{2\beta}\left(1 + \frac{N_{cr,T}}{N_{cr,y}} - \sqrt{\left(1 - \frac{N_{cr,T}}{N_{cr,y}}\right)^2 + 4\left(\frac{y_0}{i_0}\right)^2\frac{N_{cr,T}}{N_{cr,y}}}\right) \tag{8.71} $$

with

$$ \beta = 1 - \left(\frac{y_0}{i_0}\right)^2 \tag{8.72} $$

where

$N_{cr,y}$ is the elastic critical buckling load for flexural buckling about the $y$-$y$ axis;

$N_{cr,T}$ is the elastic critical buckling load for torsional buckling, see (5);

$y_0$, $i_0$ are defined in (5).

**NOTE** Elastic critical buckling laods for steel cross-sections can also be determined using CEN/TR 1993-1-103.

(8) The critical buckling length $l_{cr,T}$ for torsional or flexural-torsional buckling should be determined taking into account the degree of torsional and warping restraint present at each end of the length $L_T$.

(9) The value of $l_{cr,T}/L_T$ may be taken as follows:

— 1,0 for connections which provide partial restraint against torsion and warping, see Table 8.8;

— 0,7 for connections which provide significant restraint against torsion and warping, see Table 8.8.

**Table 8.8 — Torsional and warping restraint provided by connections** *(PDF 112, печатная с. 108)*

| Case | Scheme |
|---|---|
| (a) Connections which provide partial restraint against torsion and warping | ![[images/en1993_3_sch88_a.png]] |
| (b) Connections which provide significant restraint against torsion and warping<br>Hollow sections or sections with bolts passing through two webs per member: | ![[images/en1993_3_sch88_b.png]] |

**Key**

1 column to be considered
2 web of connected member

#### 8.2.4 Lateral-torsional buckling of members subject to bending

(1) The design value of the buckling resistance of a member in bending which is susceptible to lateral-torsional buckling should be determined according to EN 1993-1-1:2022, 8.3.2, using buckling curve $b$.

(2) This method should not be used for sections in which the principal axes of the effective cross-section have significantly rotated compared to those of the gross cross-section.

#### 8.2.5 Bending and axial compression

(1) The design value of resistance against combined axial force and bending moment may be obtained from a second-order analysis of the member as specified in EN 1993-1-1, based on the properties of the effective cross-section obtained from 7.6. See also 7.2.

(2) As an alternative to (1) the criteria in Formulae (8.73) and (8.74) should be satisfied in each cross-section along the member:

For major principal axis buckling:

$$ \left(\omega_{x,y}\frac{N_{Ed}}{\chi_y N_{c,Rd}}\right)^{\alpha_y} + \left(\omega_{x,LT}\frac{M_{y,Ed} + \Delta M_{y,Ed}}{\chi_{LT} M_{cy,Rd}}\right)^{\beta_y} + \left(\frac{M_{z,Ed} + \Delta M_{z,Ed}}{M_{cz,Rd}}\right)^{\delta_y} \le 1 \tag{8.73} $$

For minor principal axis buckling:

$$ \left(\omega_{x,z}\frac{N_{Ed}}{\chi_z N_{c,Rd}}\right)^{\alpha_z} + \left(\omega_{x,LT}\frac{M_{y,Ed} + \Delta M_{y,Ed}}{\chi_{LT} M_{cy,Rd}}\right)^{\beta_z} + \left(\frac{M_{z,Ed} + \Delta M_{z,Ed}}{M_{cz,Rd}}\right)^{\delta_z} \le 1 \tag{8.74} $$

where

$N_{Ed}$ is the design value of the compressive force;

$M_{y,Ed}$, $M_{z,Ed}$ are the design values of the bending moments about the $y$-$y$ axis and the $z$-$z$ axis along the members or, conservatively, the maximum design values of both bending moments (see NOTE 1);

— For beam-columns with pinned ends and for members not subject to global sway buckling, $M_{Ed}$ is the first order bending moment;

— For members subject to global sway buckling, $M_{Ed}$ is the second order bending moment;

$\Delta M_{y,Ed}$ and $\Delta M_{z,Ed}$ are the design values of the additional bending moments $\Delta M_{y,Ed}$ and $\Delta M_{z,Ed}$ due to shifts of the centroidal axes of the effective cross-section, if $A_{eff} < A$, see 8.1.8 (2) (for members with fixed ends: $\Delta M_{Ed} = 0$);

$\chi_y$, $\chi_z$ are the reduction factors for flexural buckling according to 8.2.2. In the case of torsional-flexural buckling, the relevant reduction factor for flexural buckling $\chi_y$ or $\chi_z$ should be replaced with $\chi_{TF}$ according to 8.2.3;

$\chi_{LT}$ is the reduction factor for lateral-torsional buckling according to 8.2.4;

$N_{c,Rd}$ is the axial design value of the resistance of the cross-section according to 8.1.3;

$M_{cy,Rd}$, $M_{cz,Rd}$ are the design values of bending moment resistances of the cross-section about the $y$-$y$ axis and the $z$-$z$ axis, respectively, according to 8.1.4;

$\alpha_y$, $\alpha_z$, $\beta_y$, $\beta_z$, $\delta_y$, $\delta_z$ are exponents in the interaction formulae, determined according to Table 8.9;

$\omega_{x,y}$, $\omega_{x,z}$, $\omega_{x,LT}$ are the interpolation factors according to Table 8.10. They depend on the location of the cross-section under consideration and account for the relevant buckling mode and axial force or bending moment.

**NOTE 1** Formulae (8.73) and (8.74) reduce to a single stability check for members, if, conservatively, the maximum design values of the compressive force $N_{Ed}$ and the maximum design values of the bending moments $M_{y,Ed}$, $M_{z,Ed}$ are used in combination with the conservative values of the interpolation factors $\omega_{x,i} = 1,0$ according to Table 8.10.

**NOTE 2** The interaction Formulae (8.73) and (8.74) can also be used for hot-rolled and welded members.

**NOTE 3** For cold-formed I-shaped members (e.g. two back-to-back channels) the interaction formula of EN 1993-1-1 can be used.

(3) For asymmetrical sections both the tension and the compression side of bending edges should be checked using the appropriate design values of resistances. If the resistance on the tension side is less than the resistance on the compression side the criterion in Formula (8.75) should also be satisfied, depending on the relevant bending axis:

$$ \left(\omega_{x,i}\frac{N_{Ed}}{\chi_i N_{c,Rd}} - \frac{N_{Ed}}{N_{c,Rd}}\right)^{\alpha_i} - \frac{N_{Ed}}{N_{c,Rd}} + \left(\frac{M_{y,Ed} + \Delta M_{y,Ed}}{M_{cy,Rd}}\right)^{\beta_i} + \left(\frac{M_{z,Ed} + \Delta M_{z,Ed}}{M_{cz,Rd}}\right)^{\delta_i} \le 1 \tag{8.75} $$

where

$$ M_{cy,Rd} = M_{cy,Rd,ten}, \ \text{see 8.1.7} \tag{8.76} $$

$$ M_{cz,Rd} = M_{cz,Rd,ten}, \ \text{see 8.1.7} \tag{8.77} $$

$i = y$ or $z$, depending on the relevant buckling axis.

(4) In the case of global sway buckling, when using the global analysis method EM (see Table 7.1) the interpolation factors $\omega_{x,i}$ should be taken equal to 1,0 unless the elastically sway buckled shape is calculated and the distance $x_s$ from the relevant cross-section to the simple support or a point of contraflexure can be determined, see Figure 8.13.

(5) The $y$-$y$ and $z$-$z$ axis are principal axes. In case of lateral-torsional buckling due to minor axis bending, the criteria (8.73) and (8.74) should also be checked with swapped axes $y$-$y$ and $z$-$z$.

**Table 8.9 — Exponents to be used in the interaction Formulae (8.73) and (8.74)** *(PDF 114, печатная с. 110)*

| Exponents | General provisions (NDP) | Conservative |
| :---: | :---: | :---: |
| $\alpha_y$$^a$<br>$\beta_y$$^a$<br>$\delta_y$$^a$ | $\chi_y/\omega_{x,y}$<br>but $\alpha_y$, $\beta_y$, $\gamma_y \ge 0,85$ | 0,85 |
| $\alpha_z$$^a$<br>$\beta_z$$^a$<br>$\delta_z$$^a$ | $\chi_z/\omega_{x,z}$<br>but $\alpha_z$, $\beta_z$, $\gamma_z \ge 0,85$ | 0,85 |

$^a$ In the case of torsional-flexural buckling, the relevant reduction factor for flexural buckling $\chi_y$ or $\chi_z$ should be replaced with $\chi_{TF}$

> Примечание к сверке: в Table 8.9 (PDF 114) в обозначениях стоят $\delta_y$/$\delta_z$, а в условии напечатано $\gamma_y$/$\gamma_z$; сохранено как напечатано.

**NOTE** The general provisions for the exponents of cold-formed sections are given in the second column of Table 8.9-unless the National Annex specifies different values.

**Table 8.10 — Interpolation factors $\omega_{x,y}$, $\omega_{x,z}$ and $\omega_{x,LT}$** *(PDF 115, печатная с. 111)*

| Factor | For a specific cross-section location along a uniform member and special loading cases |  | Conservative for all cross-section locations and for all loading cases |
| :---: | :--- | :---: | :---: |
| $\omega_{x,y}$ | Constant or equivalent axial force $N$ $^{a,b,c}$ | $\chi_y + (1 - \chi_y)\sin\dfrac{\pi x_s}{l_{cr,y}}$ | 1,0 |
| $\omega_{x,z}$ | Constant or equivalent axial force $N$ $^{a,b,c}$ | $\chi_z + (1 - \chi_z)\sin\dfrac{\pi x_s}{l_{cr,z}}$ | 1,0 |
| $\omega_{x,LT}$ | Constant or equivalent bending moment $M_y$ $^{b,c}$ | $\chi_{LT} + (1 - \chi_{LT})\sin\dfrac{\pi x_s}{l_{cr,LT}}$ | 1,0 |

where

$l_{cr,y}$, $l_{cr,z}$, $l_{cr,LT}$ are the buckling lengths for the relevant buckling mode;

$x_s$ ($= x_A$ or $x_B$) is the distance from the cross-section under consideration to a simple support or a point of contraflexure in the elastically buckled shape of the relevant mode based on the sinusoidal buckling shape, see Figure 8.13 for examples.

For mono-axial bending end moments without transverse forces ($|M_{Ed,2}| < M_{Ed,1}$, always assuming a positive sign for the value of $M_{Ed,1}$ in this condition), the distance $x_s$ to the design section may be obtained from:

$$ \cos\left(\frac{\pi x_s}{l_{cr}}\right) = \frac{(M_{Ed,1} - M_{Ed,2})}{M_{c,Rd}}\cdot\frac{N_{c,Rd}}{N_{Ed}}\cdot\frac{1}{\pi\left(\dfrac{1}{\chi} - 1\right)} \quad \text{but } x_s \ge 0 $$

$^a$ In the case of torsional-flexural buckling, the relevant reduction factor for flexural buckling $\chi_y$ or $\chi_z$ should be replaced with $\chi_{TF}$

$^b$ In the case of an axial force $N$ or a bending moment $M_y$ which is not constant along the member length the interpolation factors $\omega_{x,y}$, $\omega_{x,z}$ or $\omega_{x,LT}$ should conservatively be taken equal to 1,0 near the locations of the maximum axial force $N$ or bending moment $M_y$, or, alternatively taken equal to 1,0 at the locations of the maximum stresses obtained from an appropriate analysis accounting for member imperfections.

$^c$ In this case "equivalent" means: a shape of normal force and bending moment diagram which results in a nearly sinusoidal buckling shape (e.g. a parabolic bending moment diagram)

**NOTE** In these examples cross-sections A and B (marked with transverse line) are the subjects of the design check.

![[images/en1993_3_fig813.png]]

*Figure 8.13 — Buckling length $l_{cr}$ and definition of $x_s$ ($= x_A$ or $x_B$)* *(PDF 115, печатная с. 111)*

#### 8.2.6 Bending and axial tension

(1) The Formulae for members subject to combined bending and axial compression in 8.2.5 are applicable replacing $N_{c,Rd}$ by $N_{t,Rd}$ according to 8.1.2 and implementing $\chi_y = \chi_z = \chi_{TF} = 1,0$.

> Текст перенесен и сверен по растрам страниц PDF 86–115 (печатные с. 82–111) и PDF 116 (печатная с. 112, п. 8.2.6) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
