## 7 Structural analysis

### 7.1 Structural modelling for analysis

(1) Analysis shall be based upon calculation models of the structure that are appropriate for cold-formed steel structures and the limit state under consideration. The method used for the analysis shall be consistent with the design assumptions.

(2) Finite Element analyses to determine elastic critical buckling loads, to verify ultimate limit states or serviceability limit states, or to conduct numerical simulations should be carried out according to EN 1993-1-14.

**NOTE** For the purpose of Finite Element analysis, the maximum acceptable plastic strain for cold-formed structures is $\varepsilon_{mp,cf} = 5$ %, unless the National Annex specifies a different value.

(3) Where the effects of the behaviour of joints on the distribution of internal forces and moments within a structure and on the overall deformations of the structure are significant (such as in the case of semi-continuous joints), they should be taken into account, see EN 1993-1-8.

**NOTE** For the analysis of member systems with semi-continuity provided by overlaps or sleeves, see 11.1.3.3. For the analysis of sheeting with overlaps, see 11.3.4. For the analysis of adjustable pallet racking systems, see EN 15512.

### 7.2 Global analysis

#### 7.2.1 Methods of global analysis for ultimate limit state design checks

(1) The method of global analysis (first- or second-order analysis with consideration of imperfections) should be compatible with the cross-section and member verification requirements in 8.1 and 8.2.

(2) The effects of local and distortional buckling on the stiffness of cold-formed members and structures shall be taken into account in the global analysis. These effects may be ignored in the global analysis when the effective cross-sectional area of each individual plane element, with or without stiffeners, is larger than 50 % of its gross sectional area.

(3) Second-order effects should be considered in the global elastic analysis of cold-formed steel structures in accordance with the provisions of EN 1993-1-1:2022, 7.2.1.

(4) Depending on the type of structure and the numerical modelling, imperfections and second-order effects should be considered using one of the following approaches:

a) entirely in the global analysis;

b) partially in the global analysis and partially by verification of the buckling resistance of individual members according to 8.2;

c) by verification of the buckling resistance of "Equivalent Members" according to 8.2, using appropriate buckling lengths in accordance with the global buckling modes of the structure.

**NOTE** Appropriate methods of Finite Element based global analysis corresponding to the different methods given in a) to c) are provided in EN 1993-1-14.

(5) Ultimate limit state design checks may be carried out using the general methods of global analysis M0, M1, M2, M3, M4, M5 and EM, as specified in EN 1993-1-1:2022, 7.2.2 (4) to (9), considering also torsional and flexural-torsional buckling modes.

(6) The applicability of analysis methods to cold-formed structures and the corresponding ultimate limit state design checks required for cold-formed steel structures according to this document are indicated in Table 7.1. Methods M0-M4 are recommended for the design of cold-formed steel structures.

**NOTE** Limitations on the use of Method EM can be set by the National Annex.

(7) The cases where second-order effects due to lateral-torsional buckling may be neglected in the global analysis and the subsequent verifications to be carried out are defined in EN 1993-1-1:2022, 7.2.1 (6).

(8) Second-order effects due to torsional buckling or torsional-flexural buckling of members subject to compression should be taken into account. They may be neglected in the global analysis and the subsequent verifications where torsional buckling and torsional-flexural buckling are prevented or do not occur.

#### 7.2.2 Imperfections

##### 7.2.2.1 General

(1) The structural analysis should appropriately incorporate the effects of imperfections, including the residual stresses and geometric imperfections of cold-formed steel structures (such as a lack of verticality, lack of straightness, lack of flatness, lack of fit and load eccentricities) which are larger than the essential tolerances of cold-formed steel structures according to EN 1090-4.

(2) Equivalent geometric imperfections should be used with values which reflect the combined effects of all types of imperfections, unless these effects are included in the cross-sectional or buckling resistance checks for members, see Table 7.1.

(3) General information about imperfections is provided in EN 1993-1-1:2022, 7.3.1 (3)(4).

##### 7.2.2.2 Sway imperfections

(1) Sway imperfections for the global analysis of frames should be taken from EN 1993-1-1:2022: 7.3.2, but using $\phi_0 = 1/200$ in all cases.

(2) The sway imperfection should apply in all relevant horizontal directions, but need only be considered in one direction at a time.

**Table 7.1 — Methods of structural analysis applicable to ultimate limit state design checks of cold-formed steel structures and members** *(PDF 49–50, печатные с. 45–46)*

| Method acc. To EN 1993-1-1:2022, 7.2.2 | Additional requirements for cold-formed steel sections | 1st/2nd order effects for global analysis | Imperfections to be considered in the global analysis | Design check according to Clause 8.1 or 8.2 |
| :--- | :--- | :--- | :--- | :--- |
| M0<br>7.2.2(4) | In-plane and out-of-plane buckling may be neglected | 1st order effects | None | 8.1: Cross-sectional resistance |
| M1<br>7.2.2(5) | In-plane buckling may be neglected, Out-of-plane buckling (Flexural, torsional, torsional-flexural or lateral-torsional buckling) shall not be neglected | 1st order effects | None | 8.1: Cross-sectional resistance and<br>8.2: Out-of-plane member buckling check |
| EM<br>7.2.2(9) | None | 1st order effects | None | 8.1: Cross-sectional resistance and<br>8.2: In-plane and out-of-plane member buckling check acc. to 8.2 based on an appropriate buckling length of "Equivalent Members" |
| M2<br>7.2.2(6) | None | 1st order effects | Sway imperfections | 8.1: Cross-sectional resistance and<br>8.2: In-plane and out-of-plane member buckling check |
| M3<br>7.2.2(7)a | None | 2nd order effects | Sway imperfections | 8.1: Cross-sectional resistance using $\gamma_{M1}$ and<br>8.2: In-plane and out-of-plane member buckling check |
| M4<br>7.2.2(7)b | None | 2nd order effects | Sway imperfections and in-plane member bow imperfections | 8.1: Cross-sectional resistance using $\gamma_{M1}$ and<br>8.2: Out-of-plane member buckling check |
| M5<br>7.2.2(8) | None | 2nd order effects | Sway imperfections and in-plane and out-of-plane member bow imperfections and torsional effects (torsional, torsional-flexural or lateral-torsional buckling modes) | 8.1: Verification of the cross-sectional resistance using $\gamma_{M1}$ or<br>Stress verification e.g. based on FE-analysis acc. to EN 1993-1-14 using $\gamma_{M1}$ |

**NOTE** When applying the member buckling check according to 8.2.5(2) to (5) the verification of the cross-sectional resistance is included.

##### 7.2.2.3 Equivalent bow imperfections of members

(1) For the purpose of carrying out a second-order analysis including member imperfections, the equivalent bow imperfections related to flexural buckling and torsional-flexural buckling $e_0$ may be determined from Formula (7.1):

$$ e_0 = \frac{M_{c,Rd}}{N_{c,Rd}}\left(\frac{1}{\chi} - \frac{\bar{\lambda}^2}{\gamma_{M1}}\right)\left(1-\chi^{\alpha_i}\right)^{\frac{1}{\beta_i}} \tag{7.1} $$

where

$\chi$ is the reduction factor according to the relevant buckling curve, see 8.2.2;

$M_{c,Rd}$ is the design value of the bending moment resistance of the cross-section about the relevant axis according to 8.1.4;

$N_{c,Rd}$ is the design value of the resistance to axial forces according to 8.1.3;

$\alpha_i$, $\beta_i$ are exponents according to Table 7.2, depending on the N-M interaction formulae used for the verification of the cross-sectional resistance: according to 8.1.8(1) or, alternatively, according to 8.1.8(4) with reference to 8.2.5. The N-M interaction selected in Table 7.2 shall be the same as that used in the subsequent verification of the cross-sectional resistance. When selecting the N-M interaction according to 8.1.8(4), the exponents $\alpha_i$, and $\beta_I$ (used in Formula (7.1), based on Table 7.2, and used in the N-M interaction for cross-sectional verification, calculated according to 8.1.8(4) with respect to 8.2.5, Table 8.9) shall be the same.

$\bar{\lambda}$ is the relative slenderness of the member:

$$ \bar{\lambda} = \sqrt{\frac{N_{c,Rk}}{N_{cr}}} \tag{7.2} $$

with:

$N_{cr}$ is the elastic critical buckling load of the member.

For asymmetric sections and for members with bending moments that change sign along the member length, two calculations are required for each buckling check, corresponding to the two opposite directions of imperfections.

**Table 7.2 — Exponents for calculating the equivalent bow imperfection $e_0$ according to Formula (7.1)** *(PDF 51, печатная с. 47)*

| Buckling about axis | Exponents $\alpha_i$, $\beta_i$:<br>Application of linear N-M interaction acc. to 8.1.8(1) | Exponents $\alpha_i$, $\beta_i$:<br>Application of linear N-M interaction acc. to 8.1.8(4) in accordance with 8.2.5, Table 8.9 | Exponents $\alpha_i$, $\beta_i$:<br>Application of N-M interaction acc. to 8.1.8(4) in accordance with NDP to 8.2.5, Table 8.9 |
| :--- | :---: | :---: | :--- |
| Major principal axis | $\alpha_i = 1$<br>$\beta_i = 1$ | $\alpha_i = 1$<br>$\beta_i = 1$ | $\alpha_i = \alpha_y$ but $\alpha_I \ge 1,0$<br>$\beta_i = \beta_y$ but $\beta_I \ge 1,0$<br>where $\alpha_y$ and $\beta_y$ should be calculated according to NDP to Table 8.9 with:<br>$\chi_y = 1,0$ and $\omega_{x,y} = 1,0$ |
| Minor principal axis | $\alpha_i = 1$<br>$\beta_i = 1$ | $\alpha_i = 1$<br>$\beta_i = 1$ | $\alpha_i = \alpha_z$ but $\alpha_I \ge 1,0$<br>$\beta_i = \delta_z$ but $\beta_I \ge 1,0$<br>where $\alpha_z$ and $\delta_z$ should be calculated according to NDP to Table 8.9 with:<br>$\chi_z = 1,0$ and $\omega_{x,z} = 1,0$ |

> Примечание к сверке: в таблице оригинала (PDF 51) в формуле (7.1) и в тексте/таблице смешаны обозначения $\alpha_i$/$\beta_i$ и $\alpha_I$/$\beta_I$ (различаются начертанием индекса); сохранено как напечатано.

(2) As an alternative to (1) the equivalent bow imperfections for flexural bucking according to EN 1993-1-1:2022, 7.3.3.1 may be used.

(3) For imperfections related to lateral-torsional buckling an equivalent bow imperfection $e_{0,LT}$ about the weak axis of the profile according to Formula (7.1) may be assumed, without the need to simultaneously account for an initial twist.

(4) The equivalent bow imperfections should apply in all relevant horizontal directions, but need only be considered in one direction at a time.

##### 7.2.2.4 Imperfections based on elastic critical buckling modes of the structure

(1) As an alternative to 7.2.2.2 and 7.2.2.3, a combined equivalent bow and sway imperfection may be calculated according to Formula (7.1), based on the elastic critical buckling mode of the structure in accordance with EN 1993-1-1:2022, 7.3.6, and with $\lambda$ determined from EN 1993-1-1:2022, 7.3.6(1).

### 7.3 Structural modelling of cold-formed steel sections

#### 7.3.1 Influence of rounded corners

(1) For cold-formed steel sections, the notional flat widths $b_p$ of plane elements should be measured from the midpoints of the adjacent corners, as indicated in Table 7.3.

(2) The calculation of cross-sectional properties of cold-formed steel sections should be based on the nominal geometry of the cross-section.

**Table 7.3 — Notional widths $b_p$ of plane elements, accounting for corner radii** *(PDF 53, печатная с. 49)*

| Case | Scheme |
|---|---|
| (a) midpoint of corner or bend | ![[images/en1993_3_sch73_a.png]] |
| (b) notional flat width $b_p$ of plane flange elements | ![[images/en1993_3_sch73_b.png]]<br>with $c_1$, $c_2$: overall dimensions |
| (c) notional flat width $b_p$ of a web | ![[images/en1993_3_sch73_c.png]]<br>$(b_p =$ slant height $s_w$) |
| (d) notional flat width $b_p$ of plane elements adjacent to a fold | ![[images/en1993_3_sch73_d.png]] |
| (e) notional flat width $b_p$ of plane elements adjacent to a groove stiffener | ![[images/en1993_3_sch73_e.png]] |

where
— X is the point of intersection of the midlines
— P is the midpoint of the corner
— $r_m = r + t/2$
— $g_r = r_m\left(\tan\frac{\phi}{2} - \sin\frac{\phi}{2}\right)$

(3) Unless more accurate methods are used to determine the cross-sectional properties, the following approximate procedure may be used. The influence of the rounded corners on the cross-sectional resistance may be neglected if the internal radius $r \le 5t$ and $r \le 0,10 b_p$. The cross-section may then be assumed to consist of plane elements with sharp corners, in accordance with Figure 7.1, which indicates how $b_p$ is determined. For cross-sectional stiffness properties, e.g. $I_y$, $I_z$, $I_w$, the influence of rounded corners should always be taken into account.

![[images/en1993_3_fig71.png]]

a) actual cross-section  b) idealized cross-section

*Figure 7.1 — Approximate allowance for rounded corners* *(PDF 54, печатная с. 50)*

(4) The influence of the rounded corners on the cross-sectional properties may be taken into account by reducing the properties calculated for an equivalent cross-section with sharp corners, as indicated in Figure 7.1, using the following approximations according to Formulae (7.3) to (7.5):

$$ A \sim A_{sh}(1 - k_{ce}) \tag{7.3} $$

$$ I \sim I_{sh}(1 - 2k_{ce}) \tag{7.4} $$

$$ I_w \sim I_{w,sh}(1 - 4k_{ce}) \tag{7.5} $$

with

$$ k_{ce} = 0,43\,\frac{\sum_{j=1}^{n_{ce}} r_{ce,j}\,\frac{\phi_j}{90^\circ}}{\sum_{i=1}^{n_{pe}} b_{p,i}} \tag{7.6} $$

where

$A$ is the area of the gross cross-section;

$A_{sh}$ is the area of an equivalent cross-section with sharp corners;

$b_{p,i}$ is the notional flat width of plane element $i$ in an equivalent cross-section with sharp corners, measured to the points of intersection with the midlines of adjacent plane elements, see point X in Table 7.3.a;

$I$ is the moment of inertia of the gross cross-section;

$I_{sh}$ is the value of $I$ for an equivalent cross-section with sharp corners;

$I_w$ is the warping constant of the gross cross-section;

$I_{w,sh}$ is the value of $I_w$ for an equivalent cross-section with sharp corners;

$\phi_j$ is the angle between two plane elements, connected by curved element $j$, in degrees;

$n_{pe}$ is the number of plane elements;

$n_{ce}$ is the number of curved elements;

$r_{ce,j}$ is the internal radius of curved element $j$.

(5) The reductions given in (4) may also be applied when calculating the cross-sectional properties $A_{eff}$, $I_{y,eff}$, $I_{z,eff}$ and $I_{w,eff}$ of the effective cross-section, provided that the notional flat widths $b_p$ of the plane elements are measured to the points of intersection of their midlines.

(6) If the internal radius $r > 0,04 t E/f_y$, then the resistance of the cross-section should be determined by tests, unless more appropriate analysis are used according to EN 1993-1-14.

#### 7.3.2 Modelling for cross-sectional analysis

(1) Unless more accurate models are used according to EN 1993-1-14, the elements of a cross-section may be modelled for analysis as indicated in Table 7.4.

(2) The mutual influence of multiple stiffeners should be taken into account.

**Table 7.4 — Modelling of elements of a cross-section** *(PDF 55, печатная с. 51)*

| Type of element | Model | Type of element | Model |
|---|---|---|---|
| ![[images/en1993_3_sch74_r1c1.png]] | ![[images/en1993_3_sch74_r1c2.png]] | ![[images/en1993_3_sch74_r1c3.png]] | ![[images/en1993_3_sch74_r1c4.png]] |
| ![[images/en1993_3_sch74_r2c1.png]] | ![[images/en1993_3_sch74_r2c2.png]] | ![[images/en1993_3_sch74_r2c3.png]] | ![[images/en1993_3_sch74_r2c4.png]] |
| ![[images/en1993_3_sch74_r3c1.png]] | ![[images/en1993_3_sch74_r3c2.png]] | ![[images/en1993_3_sch74_r3c3.png]] | ![[images/en1993_3_sch74_r3c4.png]] |
| ![[images/en1993_3_sch74_r4c1.png]] | ![[images/en1993_3_sch74_r4c2.png]] | ![[images/en1993_3_sch74_r4c3.png]] | ![[images/en1993_3_sch74_r4c4.png]] |
| ![[images/en1993_3_sch74_r5c1.png]] | ![[images/en1993_3_sch74_r5c2.png]] | ![[images/en1993_3_sch74_r5c3.png]] | ![[images/en1993_3_sch74_r5c4.png]] |

(3) Unless otherwise justified, the edges designed for lateral overlapping of sheeting should not be considered in the determination of the resistance and the stiffness of the sheeting. These edges are shown as dotted lines in Figure 7.2.

![[images/en1993_3_fig72.png]]

*Figure 7.2 — Model of sheeting for the determination of resistance and stiffness* *(PDF 55, печатная с. 51)*

(4) Where the lip is not perpendicular to the flange, as illustrated for a double-fold lip in Figure 7.3, the equivalent size $c_{eq}$ of the lip should be determined from Formula (7.7) or (7.8):

$$ c_{eq} = \frac{c}{(\cos\phi)^{1/3}} \qquad \text{if } c_2 = 0 \qquad \text{(single-fold lip)} \tag{7.7} $$

where

$c$ is the width of the lip of the single-fold edge stiffener, measured perpendicular to the flange (see also Figure 7.3 for inclined double-fold lips).

$$ c_{1,eq} = c_1\left[\frac{c_1 + 4\,c_2\cos\phi}{\cos\phi\,(c_1 + c_2\cos\phi)}\right]^{1/3} \qquad \text{if } c_2 > 0 \qquad \text{(double-fold lip)} \tag{7.8} $$

where

$c_1$, $c_2$ are the overall widths of the components of a double-fold lip, as indicated in Figure 7.3.

![[images/en1993_3_fig73.png]]

NOTE $c_1$, $c_2$: overall dimensions

*Figure 7.3 — Inclined double-fold lip* *(PDF 56, печатная с. 52)*

### 7.4 Cross-sectional analysis — Geometric proportions and application range

(1) The provisions for design by calculation in this document should not be applied to cross-sections outside the ranges of the width-to-thickness ratios $b/t$, $h/t$, $c/t$, $c_1/t$ and $c_2/t$ given in Table 7.5. These limits define the ranges for which sufficient experience and verification by testing is currently available. Cross-sections with larger width-to-thickness ratios may also be used, provided that their resistances at the ultimate limit states and their behaviour at the serviceability limit states are verified by testing and/or by calculations, where the calculated results are confirmed by an appropriate number of tests.

**Table 7.5 — Maximum width-to-thickness ratios** *(PDF 57, печатная с. 53)*

| Element of cross-section | Maximum value |
|---|---|
| ![[images/en1993_3_sch75_r1.png]] | $b/t \le 50$ |
| ![[images/en1993_3_sch75_r2.png]] | $b/t \le 60$<br>$c/t \le 50$ |
| ![[images/en1993_3_sch75_r3.png]] | $b/t \le 90$<br>$c_1/t \le 60$<br>$c_2/t \le 50$<br>with $c_1, c_2$:<br>overall dimensions |
| ![[images/en1993_3_sch75_r4.png]] | $b/t \le 500$ |
| ![[images/en1993_3_sch75_r5.png]] | $45^{\circ} \le \phi \le 90^{\circ}$<br>$h/t \le 500\sin\phi$ |

(2) In order to provide sufficient stiffness while avoiding primary buckling of the stiffener itself, the sizes of edge stiffeners should be within the ranges indicated by Formulae (7.9) to (7.11):

$$ 0,2 \le c/b \le 0,6 \tag{7.9} $$

$$ 0,2 \le c_1/b \le 0,6 \tag{7.10} $$

$$ 0,1 \le c_2/b \le 0,3 \tag{7.11} $$

where the dimensions $b$, $c$, $c_1$ and $c_2$ are as indicated in Table 7.5.

If $c/b < 0,2$ or $c_1/b < 0,2$ or $c_2/b < 0,1$ the lip should be ignored in the design calculations ($c = 0$ or $c_1 = c_2 = 0$).

(3) If the cross-sectional properties of the effective cross-section are determined by testing or by testing and subsequent simulations using Finite Element analysis, the limits in (1) and (2) do not apply.

**NOTE** For the application of Finite Element methods, see EN 1993-1-14.

### 7.5 Cross-sectional analysis — Flange curling

(1) The effects of flange curling on the load-bearing resistance may be ignored if the maximum curling displacement is less than 5 % of the depth of the cross-section. If curling is more significant, its effect on the load-bearing resistance, for instance caused by a decrease in the length of the lever arm of effective parts of the flanges, or by possible transverse bending of the web, should be accounted for.

For both members and profiled sheeting, the effect of flange curling on the resistance may be ignored, provided that $b/t \le 250\,h/b$ (see Figure 7.4).

**NOTE 1** Flange curling is characterized by an inward curvature towards the neutral plane and can occur, for instance, in wide flanges in a member subject to flexure, or in the flanges of an arched beam with the concave side in compression.

**NOTE 2** For liner trays the effect of flange curling is taken into account in 11.2.2.2.

(2) The calculation of the maximum curling displacement may be carried out according to Formulae (7.12) and (7.13). The Formulae apply to both compressive and tensile flanges, either with or without longitudinal stiffeners, but without closely spaced transverse stiffeners.

For a member which is straight prior to the application of the loading (see Figure 7.4):

$$ v_{curl} = 2\,\frac{\sigma_a^2\,b_{curl}^4}{E^2\,t^2\,z} \tag{7.12} $$

For an arched beam:

$$ v_{curl} = 2\,\frac{\sigma_a}{E}\,\frac{b_{curl}^4}{t^2\,r_{beam}} \tag{7.13} $$

where

$v_{curl}$ is the maximum displacement of the flange towards the neutral axis as a result of curling, see Figure 7.4;

$b_{curl}$ is half the distance between webs in box and hat sections, or the width of the portion of the flange projecting from the web, see Figure 7.4;

$t$ is the flange thickness;

$z$ is the distance from the flange to the neutral axis of the gross cross-section, see Figure 7.4;

$r_{beam}$ is the radius of curvature of the arched beam;

$\sigma_a$ is the mean stress in the flanges calculated on the basis of the gross cross-section. If the stress has previously been calculated using the effective cross-section, the mean stress may be obtained by multiplying the stress in the effective cross-section by the ratio of the area of the effective parts of the flange to the total area of the flange.

![[images/en1993_3_fig74.png]]

*Figure 7.4 — Flange curling* *(PDF 59, печатная с. 55)*

### 7.6 Cross-sectional analysis — Local and distortional buckling

#### 7.6.1 General

(1) The effects of local and distortional buckling should be taken into account when determining the resistance and stiffness of cold-formed steel members and sheeting.

(2) Local buckling effects should be considered according to (6)(7) and 7.6.2 by using the cross-sectional properties of the effective cross-section, calculated on the basis of the effective widths, see also EN 1993-1-5.

(3) In determining the resistance to local buckling, the yield strength $f_y$ should be taken as $f_{yb}$ when calculating effective widths of compressed elements according to EN 1993-1-5.

**NOTE** The cross-sectional resistance to local buckling is considered in 8.1.

(4) For serviceability verifications the effective width of a compression element should be based on the compressive stress $\sigma_{com,Ed,ser}$ in the element under the serviceability limit state loading.

(5) The effects of distortional buckling should be accounted for in cases such as those indicated in Figures 7.5 (a) to (e). Distortional buckling of elements with edge or intermediate stiffeners should be considered according to (6), (7) and 7.6.3.

![[images/en1993_3_fig75.png]]

a)  b)  c)  d)  e)

*Figure 7.5 — Examples of distortional buckling modes* *(PDF 59, печатная с. 55)*

(6) The effects of local and distortional buckling should be determined by performing a linear (see 7.6.1(7)) or non-linear buckling analysis (see EN 1993-1-14) using numerical methods, from stub column tests (see Annex A), or by using simplified procedures provided in 7.6.2 and EN 1993-1-5 for local buckling as well as in 7.6.3.1 for distortional buckling.

(7) Provided the elastic buckling load is obtained from a linear buckling analysis, the following procedure may be applied:

a) For half-wavelengths up to the nominal member length, calculate the critical elastic buckling load and identify the corresponding buckling modes, as illustrated in Figure 7.6.

b) Calculate the effective width(s) according to 7.6.2 of cross-sectional elements undergoing local buckling, based on the minimum elastic local buckling load, see Figure 7.7.

c) Calculate the reduced thickness according to 7.6.3.3 or 7.6.3.4 of all edge and intermediate stiffeners or other cross-sectional elements possibly undergoing distortional buckling, based on the minimum distortional buckling load, see Figure 7.7.

d) Calculate the overall buckling resistance according to 8.2 (pertaining to a flexural, torsional, torsional-flexural or lateral-torsional buckling mode) for the relevant buckling length, based on the effective cross-section obtained from b) and c).

(8) The following design procedure should be used to determine the cross-sectional properties of the effective cross-sections resulting from both local and distortional buckling:

a) Effective area $A_{eff}$:

The effective area $A_{eff}$ should be determined assuming that the cross-section is only subject to uniform stresses due to axial compression, accounting for local buckling according to 7.6.2 and distortional buckling of elements with stiffeners according to 7.6.3. For mono-symmetric or asymmetric cross-sections the possible shifts $e_{Ny}$ and $e_{Nz}$ of the centroid of the effective cross-section relative to the centroid of the gross cross-section can result in additional bending moments, which should be taken into account in determining the cross-sectional resistance (see 8.1 and Figure 8.1) and the buckling resistance of the member (see 8.2).

b) Effective section modulus $W_{eff}$:

The effective section modulus $W_{eff}$ should be determined assuming that the cross-section is only subject to bending. The following procedure applies:

1) The effective area of cross-sectional elements in compression (e.g. the flange of a C- or Z-section in major axis bending) may be determined accounting for local buckling according to 7.6.2 and distortional buckling of elements with stiffeners according to 7.6.3, using a stress ratio based on the gross cross-section.

2) The effective area of cross-sectional elements subject to a stress gradient (e.g. the web of a C- or Z-section in major axis bending) may be determined accounting for local buckling according to 7.6.2 and distortional buckling of elements with stiffeners according to 7.6.3, using a stress ratio $\psi$ based on a cross-section which is composed of the effective areas of the elements in uniform compression (e.g. the flange) obtained from the previous step a) and the gross cross-section area of the elements subject to a stress gradient (e.g. the web).

3) If the effective section modulus $W_{eff}$ of the cross-section has been calculated based on a maximum stress in the cross-section equal to the basic yield strength $f_{yb}$, the effective cross-section may be refined by recalculating the stress distribution based on the effective cross-section obtained in the previous step. A minimum number of two iterations should be used when applying this option.

If the effective cross-sectional properties have been calculated based on a maximum stress $\sigma_{com,Ed}$ in the cross-section which is less than $f_{yb}$ (see 7.6.2 (5) and 7.6.3.2 (2)) the effective cross-section should be refined by recalculating the stress distribution based on the effective cross-section obtained in the previous steps. The minimum number of iterations is two.

(9) As an alternative to 7.6.1(8), when verifying the cross-sectional resistance according to 8.1, a single effective cross-section may be determined, assuming that the cross-section is subject to combined uniform compression or tension resulting from an axial force $N_{Ed}$ and bending stresses due to a bending moment $M_{Ed}$, acting simultaneously. The possible shifts $e_{Ny}$ and $e_{Nz}$ of the centroid of the effective cross-section relative to the centroid of the gross cross-section can result in additional bending moments, which should be taken into account. This requires an iterative procedure.

In the verification of the member buckling resistance according to 8.2, this alternative procedure shall not be used.

(10) Numerical methods, e.g. Finite Element Methods (FEM), Finite Strip Methods (FSM) or Generalized Beam Theory (GBT), based on a linear elastic bifurcation analysis (LBA), may be used to determine the elastic buckling loads referred to in 7.6.1(7).

**NOTE** For Finite Element analysis of steel structures, see EN 1993-1-14.

![[images/en1993_3_fig76.png]]

**Key**
$l_{cr}$ half-wavelength
$N_{cr}$ buckling load
1 local buckling
2 distortional buckling
3 global buckling

*Figure 7.6 — Examples of elastic critical load for various buckling modes as a function of half-wavelength* *(PDF 61, печатная с. 57)*

![[images/en1993_3_fig77.png]]

**Key**
$L$ member length
$N$ load
1–2 elastic distortional buckling, represented by Garland curves with an increasing number of longitudinal half-waves
3 elastic overall buckling
4-5 elastic local buckling, represented by Garland curves with an increasing number of longitudinal half-waves
6 distortional buckling resistance
7 local buckling resistance
8 global buckling resistance
9 possible local-global interactive buckling

*Figure 7.7 — Examples of elastic buckling load and buckling resistance as a function of member length* *(PDF 62, печатная с. 58)*

#### 7.6.2 Plane elements without stiffeners

(1) The effective widths of unstiffened elements should be obtained from EN 1993-1-5, using the notional flat width $b_p$ for $\bar{b}$ and determining the reduction factors for local plate buckling based on the plate slenderness $\bar{\lambda}_p$ and the basic yield strength $f_{yb}$.

(2) The notional flat width $b_p$ of a plane element should be determined as specified in Table 7.3. In the case of plane elements in sloping webs, the appropriate slant height should be used.

(3) For outstand elements the mixed effective width/effective thickness method may be used which should be carried out as specified in Annex C.

(4) When applying the method prescribed in EN 1993-1-5 the following procedure may be used:

— The effective area of plane elements in uniform compression in a cross-section subject to a stress gradient (e.g. the flange of a C-section in major axis bending) may be determined from Tables 6.1 and 6.2 of EN 1993-1-5:2024, using a stress ratio $\psi$ based on the properties of the gross cross-section.

— The effective area of plane elements subject to a stress gradient (e.g. the web of a C-section subject to major axis bending) may be determined from Tables 6.1 and 6.2 of EN 1993-1-5:2024, using a stress ratio $\psi$ based on a cross-section which is composed of the effective area of the plane elements in uniform compression and the gross cross-section of the plane elements subject to a stress gradient.

**NOTE** For an iterative calculation of the effective cross-section, see 7.6.1(8).

— The simplified method given in 7.6.4 may be used in the case of webs of trapezoidal sheeting subject to a stress gradient.

(5) In accordance with EN 1993-1-5:2024, 6.4.1(6), the plate slenderness $\bar{\lambda}_p$ may be replaced by $\bar{\lambda}_{p,red}$, based on a compressive stress $\sigma_{com,Ed}$ (below the basic yield strength $f_{yb}/\gamma_{M0}$), using Formula (7.14):

$$ \bar{\lambda}_{p,red} = \bar{\lambda}_p\sqrt{\frac{\sigma_{com,Ed}}{f_{yb}/\gamma_{M0}}} \tag{7.14} $$

where

$\sigma_{com,Ed}$ is the design value of the compressive stress in the relevant plane element calculated by superimposing all simultaneous stresses, whereby each stress is calculated based on the effective cross-section for that particular type of loading.

**NOTE** In this document, $\sigma_{com,Ed}$ can be used in both the cross-sectional resistance check, accounting for both local and distortional buckling, and the member stability check, which results in a more specific definition for $\sigma_{com,Ed}$ compared to EN 1993-1-5.

This requires an iterative calculation of the effective cross-section according to 7.6.1(8).

(6) If a design is based on $\sigma_{com,Ed}$, the following procedure should be carried out:

— The effective area of each relevant element of the cross-section should be calculated based on the compressive stress $\sigma_{com,Ed}$ for that particular element, defined in 7.6.2, 7.6.3.2, 7.6.3.3 and 7.6.3.4.

— The cross-sectional resistance and the buckling resistance of members should be determined using 8.1 and 8.2, whereby

— all relevant cross-sectional resistances should be calculated based on the same value of the maximum compressive stress $\sigma_{com,Ed,max}$ in the effective cross-section and

— the maximum compressive stress $\sigma_{com,Ed,max}$ replaces $f_{yb}$ and $f_{ya}$ in 8.1 and 8.2, where relevant. The buckling resistances should be based on the buckling curves provided for $f_{yb}$.

### 7.6.3 Plane elements with edge or intermediate stiffeners

#### 7.6.3.1 Structural modelling for distortional buckling analysis

(1) The design of a compressed plane element with edge or intermediate stiffeners should be based on the assumption that the stiffened element with its stiffener behaves as a compressed member with continuous partial restraint, with a spring stiffness which depends on the boundary conditions and the flexural stiffness of the adjacent plane elements.

(2) The spring stiffness of a stiffener should be determined by applying a unit load $F_{unit}$ (per unit length) as illustrated in Table 7.6. The spring stiffness $K_{st}$ per unit length may be determined from Formula (7.15):

$$ K_{st} = F_{unit}/v_{st} \tag{7.15} $$

where

$F_{unit}$ is the unit load (per unit length) acting at the centroid of the assembly consisting of the effective parts of the stiffener and the adjacent effective areas of the stiffened plate, see Table 7.6;

$v_{st}$ is the deflection of the stiffener under the unit load $F_{unit}$.

(3) In determining the values of the rotational spring stiffnesses $C_\theta$, $C_{\theta,1}$ and $C_{\theta,2}$ from the geometry of the cross-section (see Table 7.6 (a)) account should be taken of the possible effects of other stiffeners which are present in the same element or in any other element of the cross-section which is subject to compression.

(4) For an edge stiffener the deflection $v_{st}$ should be determined from Formula (7.16):

$$ v_{st} = \theta\,b_p + \frac{F_{unit}\,b_{K1}^3}{3}\cdot\frac{12(1-\nu^2)}{E t^3} \tag{7.16} $$

with

$$ \theta = F_{unit}\,b_{K1}/C_\theta $$

(5) In the case of edge stiffeners of lipped C-sections and lipped Z-sections, $C_\theta$ should be determined with the unit loads $F_{unit}$ applied as shown in Table 7.6 (c). This results in Formula (7.17) for calculating the spring stiffness $K_{st,1}$ of the stiffener in flange 1:

$$ K_{st,1} = \frac{E t^3}{4(1-\nu^2)}\cdot\frac{1}{b_{K1}^2\,h_w + b_{K1}^3 + 0,5\,b_{K1}\,b_{K2}\,h_w\,k_{lf}} \tag{7.17} $$

where

$b_{K1}$ is the distance from the web-to-flange junction to the centroid of the effective cross-section of the edge stiffener (including the effective part $b_{e2}$ of the flange) of flange 1, see Table 7.6 (a);

$b_{K2}$ is the distance from the web-to-flange junction to the centroid of the effective cross-section of the edge stiffener (including the effective part of the flange) of flange 2;

$h_w$ is the depth of the web, measured between the midlines of the flanges;

$k_{lf}$ is a coefficient which accounts for the type of loading in the flanges, with:

$k_{lf} = 0$ if flange 2 is in tension (e.g. for a member bent about the $y$-$y$ axis);

$k_{lf} = A_{st2}/A_{st1}$ if flange 2 is in compression (e.g. for a column in axial compression);

$k_{lf} = 1$ for a symmetric section in compression.

$A_{st1}$, $A_{st2}$ are the effective areas of the edge stiffeners (including the effective part $b_{e2}$ of the flange, see Table 7.6 (b) of flange 1 and flange 2, respectively).

**Table 7.6 — Determination of spring stiffness** *(PDF 65, печатная с. 61)*

**(a) Actual system**

![[images/en1993_3_sch76_a.png]]

**(b) Equivalent system**

![[images/en1993_3_sch76_b.png]]

**(c) Examplarily calculation of $v_{st}$ for C- and Z-sections**

| Axial compression or minor axis bending | Major axis bending | Axial compression | Major or minor axis bending |
|---|---|---|---|
| ![[images/en1993_3_sch76_c1.png]] | ![[images/en1993_3_sch76_c2.png]] | ![[images/en1993_3_sch76_c3.png]] | ![[images/en1993_3_sch76_c4.png]] |

(6) As a conservative alternative, the values of the rotational spring stiffnesses of an intermediate stiffener, $C_{\theta,1}$ and $C_{\theta,2}$, may be taken as equal to zero, and the deflection $v_{st}$ may be obtained from Formula (7.18):

$$ v_{st} = \frac{F_{unit}\,b_{K1}^2\,b_{K2}^2}{3(b_{K1} + b_{K2})}\cdot\frac{12(1-\nu^2)}{E t^3} \tag{7.18} $$

where

$F_{unit}$ is the unit load (per unit length) as specified in (2);

$b_{K1}$, $b_{K2}$ are the distances as specified in (5), see Table 7.6.

#### 7.6.3.2 Distortional buckling resistance

(1) The reduction factor $\chi_d$ to determine the distortional buckling resistance should be obtained from the relative slenderness $\bar{\lambda}_d$ as given by Formulae (7.19) to (7.21):

$$ \chi_d = 1,0 \quad \text{if} \quad \bar{\lambda}_d \le 0,65 \tag{7.19} $$

$$ \chi_d = 1,47 - 0,723\,\bar{\lambda}_d \quad \text{if} \quad 0,65 \le \bar{\lambda}_d < 1,38 \tag{7.20} $$

$$ \chi_d = \frac{0,66}{\bar{\lambda}_d} \quad \text{if} \quad \bar{\lambda}_d \ge 1,38 \tag{7.21} $$

with

$$ \bar{\lambda}_d = \sqrt{\frac{f_{yb}}{\sigma_{cr,st}}} \tag{7.22} $$

where

$\sigma_{cr,st}$ is the elastic critical buckling stress of the stiffener(s), determined from 7.6.3.3, 7.6.3.4 or 7.6.4.2.

(2) The relative slenderness $\bar{\lambda}_d$ according to Formula (7.22) may be replaced by $\bar{\lambda}_{d,red}$, based on the compressive stress $\sigma_{com,Ed}$ using Formula (7.23):

$$ \bar{\lambda}_{d,red} = \bar{\lambda}_d\sqrt{\frac{\sigma_{com,Ed}}{f_{yb}/\gamma_{M0}}} \tag{7.23} $$

where

$\sigma_{com,Ed}$ is the maximum design value of the compressive stress at the centroid of the stiffener, calculated based on the relevant effective cross-section in accordance with 7.6.2(5).

This requires an iterative calculation of the effective cross-section according to 7.6.1(8).

(3) If a design based on $\sigma_{com,Ed}$ is carried out, the procedure provided in 7.6.2 (6) should be followed.

(4) Alternatively, the elastic critical buckling stress $\sigma_{cr,st}$ may be obtained from an elastic first-order buckling analysis using numerical methods (see 7.6.1(7) and (10)).

(5) In the case of a plane element with both edge and intermediate stiffeners, and in the absence of a more accurate method, the effect of the intermediate stiffener(s) may be neglected.

#### 7.6.3.3 Plane elements with edge stiffeners — local-distortional buckling interaction

(1) The following procedure may be applied to an edge stiffener if the requirements in 7.4 are met and the angle between the stiffener and the plane element is between 45° and 135°.

![[images/en1993_3_fig78.png]]

a) single-fold edge stiffener  b) double-fold edge stiffener

*Figure 7.8 — Edge stiffeners* *(PDF 67, печатная с. 63)*

(2) The cross-section of an edge stiffener should be taken as comprising the effective portions of the stiffener (i.e. the effective portions of element $c$, or elements $c_1$ and $c_2$, as shown in Figure 7.8) and the adjacent effective portion of the plane element $b_p$.

(3) The procedure, which is illustrated in Table 7.7, should be carried out in steps as follows:

**Step 1: Local buckling of plane elements**

Obtain an initial effective cross-section of the stiffener, determining the effective widths under the assumption that the stiffener provides full restraint, see (4) and (5);

**Step 2: Distortional buckling**

Use the initial effective cross-section of the stiffener to determine the reduction factor for distortional buckling, accounting for the effects of the continuous spring restraint, see (6), (7), (8) and (9);

**Step 3: Refine the effective cross-section of the edge stiffener (optional)**

This step is optional and may be omitted. Iterate to refine the value of the reduction factor for distortional buckling, see (10);

**Step 4: Adopt an effective cross-section of the edge stiffener, see (11)**

(4) The initial values of the effective widths $b_{e1}$ and $b_{e2}$ of the plane element, shown in Figure 7.8, should be determined from 7.6.2, assuming that the plane element $b_p$ is doubly supported, see Table 6.1 in EN 1993-1-5:2024.

(5) The initial values of the effective widths of the edge stiffener shown in Figure 7.8 should be obtained as follows:

a) for a single-fold edge stiffener (see Figure 7.8 a):

$$ c_{eff} = \rho\,b_{p,c} \tag{7.24} $$

where

$\rho$ is the reduction factor for local buckling obtained from 7.6.2, except that the value of the buckling factor $k_\sigma$ should be determined as follows:

$$ k_\sigma = 0,5 \quad \text{if } b_{p,c}/b_p \le 0,35 \tag{7.25} $$

$$ k_\sigma = 0,5 + 0,83\sqrt[3]{(b_{p,c}/b_p - 0,35)^2} \quad \text{if } 0,35 < b_{p,c}/b_p \le 0,6 \tag{7.26} $$

b) for a double-fold edge stiffener (see Figure 7.8 b):

$$ c_{1,eff} = \rho\,b_{p,c1} \tag{7.27} $$

where

$\rho$ is the reduction factor for local buckling obtained from 7.6.2, using the buckling factor $k_\sigma$ for a doubly supported element obtained from Table 6.1 in EN 1993-1-5:2024;

and:

$$ c_{2,eff} = \rho\,b_{p,c2} \tag{7.28} $$

where

$\rho$ is the reduction factor for local buckling obtained from 7.6.2, using the buckling factor $k_\sigma$ for an outstand element obtained from Table 6.2 in EN 1993-1-5:2024.

(6) In the calculation of the area $A_{st}$ and the moment of inertia $I_{st}$ of the effective cross-section of the edge stiffener, the rounded corners shall be accounted for using the same principles as used for the calculation of the effective cross-section according to 7.3.1, see Figure 7.8.

(7) The elastic critical buckling stress $\sigma_{cr,st}$ of an edge stiffener should be determined from Formula (7.29):

$$ \sigma_{cr,st} = \frac{2\sqrt{K_{st}\,E\,I_{st}}}{A_{st}} \tag{7.29} $$

where

$K_{st}$ is the spring stiffness of the edge stiffener per unit length, see 7.6.3.1(2);

$I_{st}$ is the moment of inertia of the effective cross-section of the edge stiffener about its centroidal axis a-a, see Figure 7.8.

(8) Alternatively, the elastic critical buckling stress $\sigma_{cr,st}$ may be obtained from an elastic first-order buckling analysis using numerical methods, see 7.6.1(7)(10).

(9) The reduction factor $\chi_d$ for the distortional buckling resistance of an edge stiffener should be obtained from 7.6.3.2, based on $\sigma_{cr,st}$.

(10) Optionally, provided that $\chi_d < 1$, the effective cross-section of the edge stiffener may be refined iteratively, repeating the procedure from Step 1 of Table 7.7 with modified values of $\rho$ based on a reduced stress given by Formula (7.30):

$$ \sigma_{com,Ed,n,red} = \chi_{d,(n-1)}\,f_{yb}/\gamma_{M0} \tag{7.30} $$

where

$n$ is the number of the iterative cycle.

This results in a reduced plate slenderness for all plane elements comprising the stiffener given by Formula (7.31):

$$ \bar{\lambda}_{p,n,red} = \bar{\lambda}_p\sqrt{\chi_{d\,(n-1)}} \tag{7.31} $$

If the local-distortional buckling design according to 7.6.2 and 7.6.3.2 is based on the compressive stress $\sigma_{com,Ed}$, $f_{yb}$ in Formula (7.30) should be replaced by $\sigma_{com,Ed}$.

(11) The reduced thickness $t_{red}$ of all parts of the edge stiffener (i.e. for a single-fold edge stiffener: $b_{e2,n}$, $c_{eff,n}$; for a double-fold edge stiffener: $b_{e2,n}$, $c_{1,e1,n}$, $c_{1,e2,n}$, $c_{2,eff,n}$) should be taken from Formula (7.32):

$$ t_{red} = \chi_d \cdot t \tag{7.32} $$

**Table 7.7 — Compressive resistance of a flange with an edge stiffener according to (3)** *(PDF 70, печатная с. 66)*

| Scheme | Procedure |
|---|---|
| ![[images/en1993_3_sch77_gross.png]] | Gross cross-section and boundary conditions according to (1) and (2) |
| ![[images/en1993_3_sch77_step1.png]] | **Step 1: Local buckling of plane elements**<br>Calculate the effective cross-section ($b_{e1}$, $b_{e2}$, $c_{eff}$) according to (4) and (5) for $K_{st} = \infty$ |
| ![[images/en1993_3_sch77_step2.png]] | **Step 2: Distortional buckling**<br>a) Calculate the elastic critical buckling stress $\sigma_{cr,st}$ according to (6),(7) or (8), using the area of the effective cross-section of the edge stiffener $A_{st}$ determined in step 1<br>b) Calculate the reduction factor $\chi_d$ for distortional buckling according to (9), based on $\sigma_{cr,st}$ |
| ![[images/en1993_3_sch77_step3.png]] | **Step 3: Refine the effective cross-section of the edge stiffener (optional)**<br>Optionally, provided that $\chi_d < 1$, repeat step 1 by recalculating the effective width of the edge stiffener ($b_{e2}$, $c_{eff}$) with a reduced compressive stress $\sigma_{com,Ed,n,red}$ according to (10), using $\chi_d$ from the previous iteration and continuing until $\chi_{d,n} \approx \chi_{d,(n-1)}$, but $\chi_{d,n} \le \chi_{d,(n-1)}$. |
| ![[images/en1993_3_sch77_step4.png]] | **Step 4: Adopt an effective cross-section of the edge stiffener**<br>Calculate a reduced thickness $t_{red}$ of the edge stiffener ($b_{e2}$, $c_{eff}$) based on $\chi_{d,n}$ according to (11) |

$^a$ If the local-distortional buckling design according to 7.6.2 and 7.6.3.2 is based on the compressive stress $\sigma_{com,Ed}$, $f_{yb}$ should be replaced by $\sigma_{com,Ed}$.

#### 7.6.3.4 Plane elements with intermediate stiffeners — local-distortional buckling interaction

(1) The following procedure may be applied to one or two identical intermediate stiffeners formed by grooves or folds, provided that the effective widths of all plane elements are calculated according to 7.6.2.

(2) The cross-section of an intermediate stiffener should be taken as comprising the stiffener itself plus the adjacent effective portions $b_{1e,1}$ and $b_{2,e1}$ of the stiffened plane elements, as shown in Figure 7.9.

![[images/en1993_3_fig79.png]]

*Figure 7.9 — Intermediate stiffeners* *(PDF 71, печатная с. 67)*

(3) The procedure, which is illustrated in Table 7.8, should be carried out in steps as follows:

**Step 1: Local buckling of plane elements**

Obtain an initial effective cross-section of the stiffener, determining the effective widths under the assumption that the stiffener provides full restraint, see (4)

**Step 2: Distortional buckling**

Use the initial effective cross-section of the stiffener to determine the reduction factor for distortional buckling, accounting for the effects of the continuous spring restraint, see (5), (6), (7), (8);

**Step 3: Refine the effective cross-section of the intermediate stiffener (optional)**

This step is optional and may be omitted. Iterate to refine the value of the reduction factor for distortional buckling, see (9);

**Step 4: Adopt an effective cross-section of the intermediate stiffener, see (10).**

(4) The initial values of the effective widths $b_{1,e2}$ and $b_{2,e1}$, shown in Figure 7.9, should be determined from 7.6.2, assuming that the plane elements $b_{p,1}$ and $b_{p,2}$ are doubly supported, see Table 6.1 in EN 1993-1-5:2024.

(5) In the calculation of the area $A_{st}$ and the moment of inertia $I_{st}$ of the effective cross-section of the intermediate stiffener, the rounded corners shall be accounted for using the same principles as used for the calculation of the effective cross-section according to 7.3.1, see Figure 7.9.

(6) The elastic critical buckling stress $\sigma_{cr,st}$ of an intermediate stiffener should be determined from Formula (7.33):

$$ \sigma_{cr,st} = \frac{2\sqrt{K_{st}\,E\,I_{st}}}{A_{st}} \tag{7.33} $$

where

$K_{st}$ is the spring stiffness of the intermediate stiffener per unit length, see 7.6.3.1(2);

$I_{st}$ is the moment of inertia of the effective cross-section of the intermediate stiffener about its centroidal axis a-a, see Figure 7.9.

(7) Alternatively, the elastic critical buckling stress $\sigma_{cr,st}$ may be obtained from an elastic first-order buckling analysis using numerical methods, see 7.6.1(7)(10).

(8) The reduction factor $\chi_d$ for the distortional buckling resistance of an intermediate stiffener should be obtained from 7.6.3.2, based on $\sigma_{cr,st}$.

(9) Optionally, provided that $\chi_d < 1$, the effective cross-section of the intermediate stiffener may be refined iteratively, repeating the procedure from Step 1 of Table 7.8 with modified values of $\rho$ based on a reduced stress taken from Formula (7.34):

$$ \sigma_{com,Ed,n,red} = \chi_{d,(n-1)}\,f_{yb}/\gamma_{M0} \tag{7.34} $$

where

$n$ is the number of the iterative cycle.

This results in a reduced plate slenderness for all plane elements comprising the stiffener given by Formula (7.35):

$$ \bar{\lambda}_{p,n,red} = \bar{\lambda}_p\sqrt{\chi_{d\,(n-1)}} \tag{7.35} $$

If the local-distortional buckling design according to 7.6.2 and 7.6.3.2 is based on the compressive stress $\sigma_{com,Ed}$, $f_{yb}$ in Formula (7.34) should be replaced by $\sigma_{com,Ed}$.

(10) The reduced thickness $t_{red}$ of all parts of the intermediate stiffener ($b_{1,e2,n}$, $b_{2,e1,n}$, $b_{st}$) should be taken from Formula (7.36):

$$ t_{red} = \chi_d \cdot t \tag{7.36} $$

**Table 7.8 — Compressive resistance of a plane element with an intermediate stiffener according to (3)** *(PDF 73, печатная с. 69)*

| Scheme | Procedure |
|---|---|
| ![[images/en1993_3_sch78_gross.png]] | Gross cross-section and boundary conditions according to (1) and (2) |
| ![[images/en1993_3_sch78_step1.png]] | **Step 1: Local buckling of plane elements**<br>Calculate the effective cross-section ($b_{1e1}$, $b_{1e2}$, $b_{2e1}$, $b_{2e2}$) according to (4) for $K_{st} = \infty$ |
| ![[images/en1993_3_sch78_step2.png]] | **Step 2: Distortional buckling**<br>a) Calculate the elastic critical buckling stress $\sigma_{cr,st}$ according to (5), (6) or (7), using the area $A_{st}$ of the effective cross-section of the intermediate stiffener determined in step 1<br>b) Calculate the reduction factor $\chi_d$ for distortional buckling according to (8), based on $\sigma_{cr,st}$ |
| ![[images/en1993_3_sch78_step3.png]] | **Step 3: Refine the effective cross-section of the intermediate stiffener (optional)**<br>Optionally, provided that $\chi_d < 1$, repeat step 1 by recalculating the effective width of the intermediate stiffener ($b_{1,e2}$, $b_{2,e1}$) with a reduced compressive stress $\sigma_{com,Ed,n,red}$ according to (9), using $\chi_d$ from the previous iteration and continuing until $\chi_{d,n} \approx \chi_{d,(n-1)}$, but $\chi_{d,n} \le \chi_{d,(n-1)}$. |
| ![[images/en1993_3_sch78_step4.png]] | **Step 4: Adopt an effective cross-section of the intermediate stiffener**<br>Calculate a reduced thickness $t_{red}$ of the intermediate stiffener ($b_{1e2}$, $b_{2e1}$) based on $\chi_{d,n}$ according to (10) |

$^a$ If the local-distortional buckling design according to 7.6.2 and 7.6.3.2 is based on the compressive stress $\sigma_{com,Ed}$, $f_{yb}$ should be replaced by $\sigma_{com,Ed}$.

#### 7.6.4 Special provisions for trapezoidal sheeting

##### 7.6.4.1 General

(1) The provisions in 7.6.4 should be used for trapezoidal sheeting, in combination with the general procedure in 7.6.3.4 for flanges with intermediate stiffeners.

(2) Interaction between buckling of intermediate flange stiffeners and intermediate web stiffeners should also be taken into account, using the method given in 7.6.4.4.

##### 7.6.4.2 Flanges with intermediate stiffeners

(1) For a flange with an intermediate stiffener subject to uniform compression, the effective cross-section should be assumed to consist of two strips of width $0,5b_{eff}$ (for calculating $A_{st}$) or $20t$ (for calculating $I_{st}$) adjacent to the stiffener; see Table 7.9.

If the constituent plane elements of a large $U$-shaped stiffener are not fully effective, the stiffener should be considered as a single stiffener with reduced widths according to Table 7.9.

**NOTE** The stiffener width used to calculate the moment of inertia $I_{st}$ according to Table 7.9 can be larger than the flange width.

(2) For one central flange stiffener the elastic critical buckling stress $\sigma_{cr,st}$ should be obtained from Formula (7.37):

$$ \sigma_{cr,st} = \frac{4,2\,k_{\theta w}E}{A_{st}}\sqrt{\frac{I_{st}\,t^3}{4b_p^2\,(2b_p + 3b_{st,d})}} \tag{7.37} $$

where

$b_p$ is the notional flat width of the plane element, as shown in Table 7.9;

$b_{st,d}$ is the developed width of the stiffener, measured along the midline of the stiffener, see Table 7.9;

$A_{st}$, $I_{st}$ are the cross-sectional area and the moment of inertia of the effective cross-section of the stiffener according to Table 7.9;

$k_{\theta w}$ is a coefficient which accounts for the partial rotational restraint of the stiffened flange by the webs or other adjacent elements, see (5) and (6). When calculating the effective cross-section in axial compression: $k_{\theta w} = 1,0$.

Formula (7.37) may be used for a wide groove, provided that the flat part of the stiffener is reduced for plate buckling and $b_p$ in Formula (7.37) is replaced by the larger of $b_p$ and $0,25\,(3b_p + b_{st})$, see Table 7.9. A similar method may be used for flanges with two or more wide grooves.

(3) For two symmetrically placed flange stiffeners, the elastic critical buckling stress $\sigma_{cr,st}$ should be obtained from Formula (7.38):

$$ \sigma_{cr,st} = \frac{4,2\,k_{\theta w}E}{A_{st}}\sqrt{\frac{I_{st}\,t^3}{8b_{tot,2}^2\,(3b_{tot,1} - 4b_{tot,2})}} \tag{7.38} $$

with

$$ b_{tot,1} = 2b_{p,1} + b_{p,2} + 2b_{st,d} \tag{7.39} $$

$$ b_{tot,2} = b_{p,1} + 0,5\,b_{st} \tag{7.40} $$

where

$b_{p,1}$ is the notional flat width of an outer plane element, as shown in Table 7.9;

$b_{p,2}$ is the notional flat width of the central plane element, as shown in Table 7.9;

$b_{st}$ is the overall width of the stiffener, measured parallel to the midline of the compression flange, see Table 7.9;

$b_{st,d}$ is the developed width of the stiffener, measured along the midline of the stiffener, see Table 7.9;

$A_{st}$, $I_{st}$ are the cross-sectional area and the moment of inertia of the effective cross-section of the stiffener according to Table 7.9.

**Table 7.9 — Compression flange with one, two or multiple stiffeners** *(PDF 75–76, печатные с. 71–72)*

| Case | Scheme |
|---|---|
| **Compression flange with one or two stiffeners — one stiffener** | |
| (a) geometry | ![[images/en1993_3_sch79_one_a.png]] |
| (b) stiffener width $b_{st}$ | ![[images/en1993_3_sch79_one_b.png]] |
| (c) cross-section for calculating the effective area $A_{st}$ | ![[images/en1993_3_sch79_one_c.png]] |
| (d) cross-section for calculating the effective moment of inertia $I_{st}$ | ![[images/en1993_3_sch79_one_d.png]] |
| **Compression flange with one or two stiffeners — two stiffeners** | |
| (a) geometry | ![[images/en1993_3_sch79_two_a.png]] |
| (b) stiffener width $b_{st}$ | ![[images/en1993_3_sch79_two_b.png]] |
| (c) cross-section for calculating the effective area $A_{st}$ | ![[images/en1993_3_sch79_two_c.png]] |
| (d) cross-section for calculating the effective moment of inertia $I_{st}$ | ![[images/en1993_3_sch79_two_d.png]] |
| **Compression flange with multiple stiffeners** | |
| (a) geometry and centroidal axis $a$-$a$; (b) developed flange width $b_{st,d,mult}$ | ![[images/en1993_3_sch79_multi.png]] |

(4) For a flange with three or more similar stiffeners the effective area of the entire flange should be obtained from Formula (7.41):

$$ A_{eff} = \rho\,b_{st,d,mult}\,t \tag{7.41} $$

where

$\rho$ is the reduction factor for local buckling according to EN 1993-1-5:2024, 6.4.1 (1)-(5), using a relative slenderness $\bar{\lambda}_p$ based on the elastic buckling stress $\sigma_{cr,st}$.

with

$$ \sigma_{cr,st} = 1,8\,E\sqrt{\frac{I_{st}\,t}{b_{st,mult}^2\,b_{st,d,mult}^3} + 3,6\,\frac{E t^2}{b_{st,mult}^2}} \tag{7.42} $$

where

$I_{st}$ is the sum of the moments of inertia of the stiffeners about the centroidal axis a-a of the effective cross-section of the stiffeners, neglecting the contributions of the plate elements parallel to axis a-a about their own centroidal axis, see Table 7.9;

$b_{st,mult}$ is the width of a compression flange containing multiple stiffeners, measured parallel to the midline of the compression flange, see Table 7.9;

$b_{st,d,mult}$ is the developed width of a compression flange containing multiple stiffeners, measured along the midline of the stiffeners, see Table 7.9.

(5) The value of $k_{\theta w}$ may be calculated from the buckling half-wavelength $l_{cr,f}$ of the compression flange as given by Formulae (7.43) and (7.44):

$$ k_{\theta w} = k_{\theta w0} \quad \text{if } l_{cr,f}/s_w \ge 2 \tag{7.43} $$

$$ k_{\theta w} = k_{\theta w0} - (k_{\theta w0} - 1)\left[\frac{2\,l_{cr,f}}{s_w} - \left(\frac{l_{cr,f}}{s_w}\right)^2\right] \quad \text{if } l_{cr,f}/s_w < 2 \tag{7.44} $$

where

$s_w$ is the slant height of the web, see Table 7.3(c);

$l_{cr,f}$ is the buckling half-wavelength of the compression flange according to (7);

$k_{\theta w}$, $k_{\theta w0}$ are coefficients accounting for local buckling of the webs in trapezoidal sheeting, see (7).

(6) Alternatively, the coefficient of rotational restraint $k_{\theta w}$ may conservatively be taken as 1,0, which corresponds to a pin-jointed condition.

(7) The values of $l_{cr,f}$ and $k_{\theta w0}$ may be determined as follows:

a) for a compression flange with one intermediate stiffener, see Table 7.9:

$$ l_{cr,f} = 3,07\sqrt[4]{\frac{I_{st}\,b_p^2\,(2b_p + 3b_{st,d})}{t^3}} \tag{7.45} $$

$$ k_{\theta w0} = \sqrt{\frac{s_w + 2b_{tot,3}}{s_w + 0,5b_{tot,3}}} \tag{7.46} $$

with

$$ b_{tot,3} = 2b_p + b_{st,d} \tag{7.47} $$

b) for a compression flange with two intermediate stiffeners, see Table 7.9:

$$ l_{cr,f} = 3,65\sqrt[4]{\frac{I_{st}\,b_{tot,2}^2\,(3b_{tot,1} - 4b_{tot,2})}{t^3}} \tag{7.48} $$

$$ k_{\theta w0} = \sqrt{\frac{(2b_{tot,1} + s_w)(3b_{tot,1} - 4b_{tot,2})}{b_{tot,2}(4b_{tot,1} - 6b_{tot,2}) + s_w(3b_{tot,1} - 4b_{tot,2})}} \tag{7.49} $$

where

$b_{tot,1}$, $b_{tot,2}$ are the portions of the width according to (3).

(8) If the webs are unstiffened, the reduction factor $\chi_d$ should be obtained directly from $\sigma_{cr,st}$ using the method given in 7.6.3.2.

(9) If the webs are stiffened by intermediate stiffeners, the reduction factor $\chi_d$ should be obtained using the method given in 7.6.3.2, but while using the modified elastic critical buckling stress $\sigma_{cr,mod}$ given in 7.6.4.4.

(10) In accordance with the general design provisions in 7.6.3.4 for local-distortional buckling interaction of plane elements with intermediate stiffeners, the design of flanges with one or two intermediate stiffeners results in a reduced thickness $t_{red}$ of all parts of the intermediate stiffeners (see Table 7.9 c) as given by Formula (7.50):

$$ t_{red} = \chi_d \cdot t \tag{7.50} $$

(11) The cross-sectional properties of the stiffeners at the serviceability limit states should be based on the design thickness $t$.

##### 7.6.4.3 Webs with up to two intermediate stiffeners

(1) The effective cross-section of the compression zone of a web (or another element of a cross-section which is subject to a stress gradient) with up to two intermediate stiffeners should be assumed to consist of the reduced effective areas $A_{st,red}$ of the intermediate stiffeners, a strip adjacent to the compression flange and a strip adjacent to the centroidal axis of the effective cross-section, as illustrated in Figure 7.10.

(2) The effective cross-section of a web, as shown in Figure 7.10, should include:

a) a strip of width $s_{eff,1}$ adjacent to the compression flange;

b) the reduced effective area $A_{st,red}$ of each web stiffener, with a maximum of two;

c) a strip of width $s_{eff,n}$ adjacent to the effective centroidal axis;

d) the part of the web in tension.

![[images/en1993_3_fig710.png]]

(a) without stiffener  (b) one stiffener

(c) two stiffeners

*Figure 7.10 — Effective cross-sections of webs of trapezoidal sheeting* *(PDF 79, печатная с. 75)*

(3) The effective areas of the web stiffeners should be obtained from Formulae (7.51) and (7.52):

a) for a single stiffener, or for the stiffener closer to the compression flange:

$$ A_{st,a} = t\,(s_{eff,2} + s_{eff,3} + s_{st,a}) \tag{7.51} $$

b) for a second stiffener:

$$ A_{st,b} = t\,(s_{eff,4} + s_{eff,5} + s_{st,b}) \tag{7.52} $$

where

$s_{eff,1}$ to $s_{eff,n}$, $s_{st,a}$ and $s_{st,b}$ are the dimensions shown in Figure 7.10.

(4) The initial location of the effective centroidal axis should be based on the effective cross-sections of the flanges and the gross cross-sections of the webs. The basic effective width $s_{eff,0}$ should be obtained from Formula (7.53):

$$ s_{eff,0} = 0,76\,t\sqrt{\frac{E}{f_{yb}/\gamma_{M0}}} \tag{7.53} $$

where

$f_{yb}$, $E$ are the material properties of the steel, see 5.1.

(5) If the web is not fully effective, the dimensions $s_{eff,1}$ to $s_{eff,n}$ should be determined from Formulae (7.54) to (7.59) as follows:

$$ s_{eff,1} = s_{eff,0} \tag{7.54} $$

$$ s_{eff,2} = s_{eff,0}\left(1 + 0,5\,\frac{h_a}{h_c}\right) \tag{7.55} $$

$$ s_{eff,3} = s_{eff,0}\left(1 + 0,5\,\frac{(h_a + h_{st,a})}{h_c}\right) \tag{7.56} $$

$$ s_{eff,4} = s_{eff,0}\left(1 + 0,5\,\frac{h_b}{h_c}\right) \tag{7.57} $$

$$ s_{eff,5} = s_{eff,0}\left(1 + 0,5\,\frac{(h_b + h_{st,b})}{h_c}\right) \tag{7.58} $$

$$ s_{eff,n} = 1,5\,s_{eff,0} \tag{7.59} $$

where

$h_c$ is the distance from the neutral axis of the effective cross-section of the trapezoidal sheeting to the midline of the compression flange, see Figure 7.10;

$h_a$, $h_b$, $h_{st,a}$ and $h_{st,b}$ are dimensions defined in Figure 7.10.

(6) The dimensions $s_{eff,1}$ to $s_{eff,n}$ should initially be determined from (5) and then revised if the relevant plane element is found to be fully effective, using Formulae (7.60) to (7.69):

a) in an unstiffened web, if $s_{eff,1} + s_{eff,n} \ge s_n$ the entire web is effective, so revise as follows:

$$ s_{eff,1} = 0,4\,s_n \tag{7.60} $$

$$ s_{eff,n} = 0,6\,s_n \tag{7.61} $$

b) in a stiffened web, if $s_{eff,1} + s_{eff,2} \ge s_a$ the whole width $s_a$ is effective, so revise as follows:

$$ s_{eff,1} = s_a\,\frac{1}{\left(2 + 0,5\,\dfrac{h_a}{h_c}\right)} \tag{7.62} $$

$$ s_{eff,2} = s_a\,\frac{\left(1 + 0,5\,\dfrac{h_a}{h_c}\right)}{\left(2 + 0,5\,\dfrac{h_a}{h_c}\right)} \tag{7.63} $$

c) in a web with one stiffener, if $s_{eff,3} + s_{eff,n} \ge s_n$ the whole width $s_n$ is effective, so revise as follows:

$$ s_{eff,3} = s_n\,\frac{\left(1 + 0,5\,\dfrac{(h_a + h_{st,a})}{h_c}\right)}{\left(2,5 + 0,5\,\dfrac{(h_a + h_{st,a})}{h_c}\right)} \tag{7.64} $$

$$ s_{eff,n} = s_n\,\frac{1,5}{\left(2,5 + 0,5\,\dfrac{(h_a + h_{st,a})}{h_c}\right)} \tag{7.65} $$

d) in a web with two stiffeners:

• if $s_{eff,3} + s_{eff,4} \ge s_b$ the whole width $s_b$ is effective, so revise as follows:

$$ s_{eff,3} = s_b\,\frac{\left(1 + 0,5\,\dfrac{(h_a + h_{st,a})}{h_c}\right)}{\left(2 + 0,5\,\dfrac{(h_a + h_{st,a} + h_b)}{h_c}\right)} \tag{7.66} $$

$$ s_{eff,4} = s_b\,\frac{\left(1 + 0,5\,\dfrac{h_b}{h_c}\right)}{\left(2 + 0,5\,\dfrac{(h_a + h_{st,a} + h_b)}{h_c}\right)} \tag{7.67} $$

• if $s_{eff,5} + s_{eff,n} \ge s_n$ the whole width $s_n$ is effective, so revise as follows:

$$ s_{eff,5} = s_n\,\frac{\left(1 + 0,5\,\dfrac{(h_b + h_{st,b})}{h_c}\right)}{\left(2,5 + 0,5\,\dfrac{(h_b + h_{st,b})}{h_c}\right)} \tag{7.68} $$

$$ s_{eff,n} = s_n\,\frac{1,5}{\left(2,5 + \dfrac{0,5\,(h_b + h_{st,b})}{h_c}\right)} \tag{7.69} $$

(7) For a single stiffener, or for the stiffener closer to the compression flange in webs with two stiffeners, the elastic critical buckling stress $\sigma_{cr,st,a}$ should be determined from Formula (7.70) using:

$$ \sigma_{cr,st,a} = \frac{1,05\,k_{\theta f}E}{A_{st,a}\,s_{tot,2}\,(s_{tot,1} - s_{tot,2})}\sqrt{I_{st,a}\,t^3\,s_{tot,1}} \tag{7.70} $$

where

$s_{tot,1}$ is given as follows:

— for a single stiffener:

$$ s_{tot,1} = 0,9\,(s_a + s_{st,a} + s_c) \tag{7.71} $$

— for the stiffener closer to the compression flange in webs with two stiffeners:

$$ s_{tot,1} = s_a + s_{st,a} + s_b + 0,5\,(s_{st,b} + s_c) \tag{7.72} $$

$$ s_{tot,2} = s_{tot,1} - s_a - 0,5\,s_{st,a} \tag{7.73} $$

and where

$k_{\theta f}$ is a coefficient which accounts for the partial rotational restraint of the stiffened webs by the flanges, see (8);

$I_{st,a}$ is the moment of inertia of the effective cross-section comprising the fold width $s_{st,a}$ and two adjacent strips, each of width $20t$, about its own centroidal axis parallel to the plane web elements, see Table 7.10. In calculating $I_{st,a}$ the possible difference in slope between the plane web elements on both sides of the stiffener may be neglected;

$s_c$ as defined in Figure 7.10;

$A_{st,a}$ as defined in (3).

**NOTE** The width of the stiffener used to calculate the moment of inertia $I_{st,a}$ according to Table 7.10 can be larger than the depth of the web.

(8) In the absence of a more detailed investigation, the coefficient of rotational restraint $k_{\theta f}$ may conservatively be taken as 1,0, which corresponds to a pin-jointed condition.

**Table 7.10 — Web stiffeners in trapezoidal sheeting** *(PDF 82, печатная с. 78)*

| Case | Scheme |
|---|---|
| (a) geometry | ![[images/en1993_3_sch710_a.png]] |
| (b) cross-section for calculating the effective area $A_{st,a}$ | ![[images/en1993_3_sch710_b.png]] |
| (c) cross-section for calculating the effective moment of inertia $I_{st,a}$ | ![[images/en1993_3_sch710_c.png]] |

(9) If the flanges are unstiffened, the reduction factor $\chi_d$ should be obtained directly from $\sigma_{cr,st,a}$ using the method given in 7.6.3.2.

(10) If the flanges are also stiffened, the reduction factor $\chi_d$ should be obtained using the method given in 7.6.3.2, but while using the modified elastic critical buckling stress $\sigma_{cr,mod}$ given in 7.6.4.4.

(11) For a single web stiffener in compression, or for the web stiffener closer to the compression flange in webs with two stiffeners, the reduced effective area $A_{st,a,red}$ should be determined from Formula (7.74):

$$ A_{st,a,red} = \frac{\chi_d\,A_{st,a}}{1 - (h_a + 0,5\,h_{st,a})/h_c} \qquad \text{but} \qquad A_{st,a,red} \le A_{st,a} \tag{7.74} $$

(12) For a single stiffener in tension, the reduced effective area $A_{st,a,red}$ should be taken equal to $A_{st,a}$.

(13) For webs with two stiffeners, the reduced effective area $A_{st,b,red}$ of the second stiffener should be taken equal to $A_{st,b}$.

(14) In determining the effective section properties, the reduced effective area $A_{st,a,red}$ should be represented by a reduced thickness $t_{red} = \chi_d\,t$ for all elements included in $A_{st,a}$.

(15) The effective section properties of the stiffeners at the serviceability limit states should be based on the design thickness $t$.

(16) Optionally, the effective section properties of the web of trapezoidal sheeting at the serviceability limit states may be refined iteratively by basing the location of the effective centroidal axis on the effective cross-sections of the webs determined in the previous iteration and the effective cross-sections of the flanges determined using the reduced thickness $t_{red}$ for all the elements included in the flange stiffener areas $A_{st}$. This iteration should be based on an increased basic effective width $s_{eff,0}$ obtained from Formula (7.75):

$$ s_{eff,0} = 0,95\,t\sqrt{\frac{E}{\sigma_{com,Ed,ser}\cdot\gamma_{M0}}} \tag{7.75} $$

where

$\sigma_{com,Ed,ser}$ is the compressive stress at the centroid of the stiffener, calculated on the basis of the effective cross-section under the serviceability limit state loading. As a simplifying assumption $\sigma_{com,Ed,ser} = f_{yb}/1,5$ may be used.

##### 7.6.4.4 Sheeting with both flange stiffeners and web stiffeners

(1) In the case of sheeting with intermediate stiffeners in both the flanges and the webs (see Figure 7.11) interaction between distortional buckling of the flange stiffeners and the web stiffeners should be accounted for by using a modified elastic critical buckling stress $\sigma_{cr,mod}$ for both types of stiffeners, obtained from Formula (7.76):

$$ \sigma_{cr,mod} = \frac{\sigma_{cr,st}}{\sqrt[4]{1 + \left(k_{ls}\,\dfrac{\sigma_{cr,st}}{\sigma_{cr,st,a}}\right)^4}} \tag{7.76} $$

where

$\sigma_{cr,st}$ is the elastic critical buckling stress of an intermediate flange stiffener, as specified in 7.6.4.2(2) for a flange with a single stiffener or in 7.6.4.2(3) for a flange with two stiffeners;

$\sigma_{cr,st,a}$ is the elastic critical buckling stress of a single web stiffener, or the stiffener closer to the compression flange in webs with two stiffeners, see 7.6.4.3(7);

$A_{st}$ is the area of the effective cross-section of an intermediate flange stiffener;

$A_{st,a}$ is the area of the effective cross-section of an intermediate web stiffener, see 7.6.4.3(3);

$k_{ls}$ is a coefficient which accounts for the type of loading on trapezoidal sheeting as follows:

$$ k_{ls} = 1 - (h_a + 0,5\,h_{st,a})/h_c \quad \text{for sheeting in bending;} \tag{7.77} $$

$$ k_{ls} = 1 \quad \text{for sheeting in axial compression;} $$

where:

$h_a$, $h_{st,a}$ and $h_c$ are the dimensions indicated in Figure 7.10.

(2) The section properties of the effective cross-section of the stiffeners at the serviceability limit state should be based on the design thickness $t$.

![[images/en1993_3_fig711.png]]

*Figure 7.11 — Trapezoidal sheeting with flange stiffeners and web stiffeners* *(PDF 84, печатная с. 80)*

#### 7.6.5 Special provisions for sinusoidal and similar sheeting

(1) In the case of sinusoidal and similar sheeting, shell buckling shall be taken into account according to EN 1993-1-6. The verification may be performed for the equivalent cross-section of a circular cylinder in bending, inscribed in the corrugation. The tolerance quality class should be taken as class C.

(2) Under distributed loads shell buckling needs not be considered and the bending moment resistance of the gross cross-section may be utilized if the condition in Formula (7.78) or (7.80) is met:

— for the elastic bending moment resistance with first yielding at the extreme compression fibre:

$$ \frac{2\cdot R}{t} \le 90\cdot\varepsilon_b^2 \tag{7.78} $$

with

$$ \varepsilon_b = \sqrt{\frac{235}{f_{yb}}} \tag{7.79} $$

— for the plastic bending moment resistance:

$$ \frac{2\cdot R}{t} \le 70\cdot\varepsilon_a^2 \tag{7.80} $$

with

$$ \varepsilon_a = \sqrt{\frac{235}{f_{ya}}} \tag{7.81} $$

where

$R$ and $t$ are the dimensions indicated in Figure 7.12.

![[images/en1993_3_fig712.png]]

*Figure 7.12 — Sinusoidal and similar sheeting* *(PDF 85, печатная с. 81)*

(3) For sheeting under distributed loading with cross-sections in which the stress at the extreme compression fibre, assuming an elastic stress distribution, can reach the yield strength, the simplified Formulae (7.82) and (7.83) may be adopted for calculating the moment of inertia and the section modulus:

$$ I_y = 0,13\,t\,h^2 \tag{7.82} $$

$$ W_y = 0,26\,t\,h \tag{7.83} $$

provided the cross-section satisfies the following criteria:

$t \ge 0,55$ mm

$18\ \text{mm} \le h \le 46\ \text{mm}$

$76\ \text{mm} \le p \le 150\ \text{mm}$

### 7.7 Cross-sectional analysis — Local buckling between fasteners

(1) Local buckling between fasteners should be checked in members composed of plates and mechanical fasteners, see Table 5.3 of EN 1993-1-8:2024.

> Текст перенесен и сверен по растрам страниц PDF 48–85 (печатные с. 44–81) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
