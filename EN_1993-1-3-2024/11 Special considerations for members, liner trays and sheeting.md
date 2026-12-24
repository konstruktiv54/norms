## 11 Special considerations for members, liner trays and sheeting

### 11.1 Members restrained by sheeting, liner trays or sandwich panels

#### 11.1.1 General

(1) The provisions in 11.1 may be applied to members with a $Z$-, $C$-, $\Sigma$-, $U$- or Hat cross-section.

(2) These provisions may be used for beams with or without anti-sag bars and single-span, continuous, sleeved or overlapped beams.

(3) These provisions may also be applied to cold-formed steel members used as purlins, side rails, floor beams and other types of members that are similarly restrained by sheeting, liner trays or sandwich panels.

(4) Side rails may be designed on the basis that wind pressure has an effect similar to gravity loading on members, and that wind suction acts in a way similar to uplift loading on members.

(5) Full continuous lateral restraint can be supplied by profiled steel sheeting, liner trays or sandwich panels with sufficient stiffness, continuously connected to the flange of the member. In the case of profiled sheeting these connections should be made through the troughs of the sheets. The member may be regarded as laterally restrained at the connection with profiled steel sheeting, liner trays or sandwich panels if the conditions in 11.4.1 are fulfilled. In other cases (e.g. sheeting fixed to the member through the crest) the degree of lateral restraint should either be validated by experience or determined from tests.

**NOTE** For guidance on testing, see Clause 12 and Annex A.

(6) Unless alternative support arrangements are justified from the results of tests the member should have support details, such as cleats, that prevent lateral displacement and rotation at its supports. The effects of forces in the plane of the sheeting, liner trays or sandwich panels that are transmitted to the supports of the member should be taken into account in the design of the support details. Where cleats are used, the transverse bending of the web due to the lateral load transferred by the sheeting may be neglected. In a cleat connection verification of the member for web crippling may be omitted if a gap between the support and the bottom flange of the member is provided and maintained during member deflections.

(7) The behaviour of a laterally restrained member may be modelled as outlined for purlins in Table 11.1. The connection of the member to the sheeting, liner trays or sandwich panel may be assumed to partially restrain twist of the member. This partial torsional restraint may be represented by a rotational spring with a spring stiffness $C_D$. The stresses in the free flange, not directly connected to the sheeting, liner trays or sandwich panels, should then be calculated by superposing the effects of in-plane bending and the effects of torsion, including lateral bending due to cross-sectional distortion. The rotational restraint provided by the sheeting, liner trays or sandwich panel should be determined following 11.4.2.

(8) Where the free flange of a single span member is in compression under uplift loading, allowance should also be made for the additional stresses due to torsion and distortion.

#### 11.1.2 Calculation methods

(1) Unless a second order analysis is carried out, the method given in 11.1.3 and 11.1.4 should be used to allow for the tendency of the free flange to move laterally (thus inducing additional stresses) by treating it as a member subject to a lateral load $q_{h,Ed} = k_h q_{Ed}$, see Table 11.1. The axis convention is provided in 3.3.4. Specifications in accordance with the design provisions in 11.1 are given in Figure 11.2.

(2) In the method described in 11.1.3 and 11.1.4, the influence of the rotational spring introduced in 11.1.1(7) is replaced by an equivalent lateral linear spring with stiffness $K$. The free flange may be treated as a compression member subject to a non-uniform axial force, with a continuous lateral spring support with stiffness $K$. The effects of cross-sectional distortion should be accounted for in determining $K$.

(3) If the free flange is subject to compression resulting from bending in the plane of the web (for example, due to uplift loading on a single span purlin), the resistance of the free flange to lateral buckling should also be verified.

(4) For a more precise calculation, a numerical analysis may be carried out, using values of the rotational spring stiffness $C_D$ obtained from 11.4.2. Allowance should be made for the effects of a bow imperfection $e_o$ in the free flange, as defined in 7.2.2.3. The imperfection should have the shape of the critical buckling mode, determined from an elastic first order buckling analysis (see 7.1(2)).

(5) A numerical analysis using the rotational spring stiffness $C_D$ obtained from 11.4.2 may also be used if lateral restraint is not present or if its effectiveness cannot be proved. The numerical analysis should take into account the bi-axial bending, pure St.-Venant torsion and warping torsion.

**Table 11.1 — Modelling laterally braced members rotationally restrained by sheeting, liner trays or sandwich panels** *(PDF 134, печатная с. 130)*

| Case | Scheme |
|---|---|
| a) Z- and C-section purlin with upper flange connected to sheeting, liner trays or sandwich panels<br>(left: Gravity loading; right: Uplift loading) | ![[images/en1993_3_sch111_a.png]] |
| b) Total deformation decomposed into two parts<br>In-plane bending + torsion and lateral bending | ![[images/en1993_3_sch111_b.png]] |
| c) Model of laterally braced purlin with rotational spring stiffness $C_D$ from sheeting, liner trays or sandwich panels | ![[images/en1993_3_sch111_c.png]] |
| d) Simplified model with the rotational spring stiffness $C_D$ replaced by a lateral spring with stiffness $K$ | ![[images/en1993_3_sch111_d.png]] |
| e) Free flange of purlin, modelled as a member on an elastic foundation under lateral loading, representing the effects of torsion and lateral bending (including cross-section distortion) | ![[images/en1993_3_sch111_e.png]] |

#### 11.1.3 Design criteria

##### 11.1.3.1 General

(1) Members should satisfy the criteria for cross-sectional resistance given in 11.1.4.1 and, where the free flange is in compression, the criteria for stability of the free flange given in 11.1.4.2.

##### 11.1.3.2 Members with full continuity over supports

(1) The bending moment distribution in a member which is physically continuous over two or more spans without overlaps or sleeves may either be obtained by calculation or based on the results of tests.

(2) If the bending moments are obtained by calculation they may be determined using elastic global analysis.

(3) Alternatively, a more realistic bending moment distribution may be obtained by accounting for inelastic moment-rotation behaviour of the member over the internal support(s), whereby the moment-rotation behaviour is determined from testing in accordance with Clause 12 and A.6.

(4) If the moment-rotation behaviour at a support location is determined with the assistance of testing, the design value of the bending moment resistance $M_{supp,Rd}$ corresponding to a given value of the distributed load $q_{Ed}$ applied to the member should be obtained from the intersection of two curves (see Figure 11.1):

— the moment-rotation curve at the support, obtained by testing in accordance with Clause 12 and A.6 (see Figure A.9);

— the theoretical relationship between the support bending moment $M_{supp,Ed}$ and the corresponding plastic hinge rotation $\theta_{Ed}$ in the member over the support determined from the elasto-plastic analysis of the full member under a loading $q_{Ed}$ with a perfectly plastic hinge above the support.

In the case of a member with two equal spans under a uniformly distributed load this relationship is given by:

$$ \theta_{Ed} = \frac{L}{12EI_{eff}}\left(q_{Ed}L^2 - 8M_{supp,Ed}\right) \tag{11.1} $$

$$ M_{span,Ed} = \frac{\left(q_{Ed}L^2 - 2M_{supp,Rd}\right)^2}{8q_{Ed}L^2} \tag{11.2} $$

where

$I_{eff}$ is the effective moment of inertia of the member for the bending moment $M_{span,Ed}$;

$L$ is the span of the member;

$M_{span,Ed}$ is the design value of the maximum bending moment in the span of the member.

For other cases, a relationship equivalent to Formula (11.1) should be determined by appropriate analysis.

![[images/en1993_3_fig111.png]]

*Figure 11.1 — Determination of bending moment resistance at support* *(PDF 136, печатная с. 132)*

(5) For member subjected to gravity loading additional consideration should be given to the state of stress in the free flange and the lateral stability of the free flange around the support, since these issues are not fully accounted for in the internal support test according to A.6.2. If the free flange is continuous over the support and if the distance between the support and the nearest anti-sag bar is larger than 0,5$L,$ the cross-sectional resistance at the support should be verified according to 11.1.4.1 and the buckling resistance at the support should be verified according to 11.1.4.2, taking into account the additional lateral load $q_{h,Ed}$. Alternatively, full-scale tests on two- or multi-span members may be used to investigate the stress state and stability of that free flange around the mid-support.

(6) The maximum span bending moment $M_{span,Ed}$ should be calculated from the value of the support bending moment using the conditions of static equilibrium. The maximum span bending moment $M_{span,Ed}$ in the member should satisfy the criteria for cross-sectional resistance given in 11.1.4.1 and, for a member under uplift loading, the criteria for stability of the free flange given in 11.1.4.2. Alternatively, these criteria may be evaluated by testing. A single span test may be used with a span comparable to the distance between the points of contraflexure in the span.

(7) Unless the test procedure in A.6 is employed, the member should be designed for a combination of a bending moment and a reaction force at the support. If the support reaction is a tensile force, this check may be omitted.

(8) Unless the test procedure in A.6 is employed, the member should be designed for a combination of a bending moment and a shear force at the support.

##### 11.1.3.3 Members with semi-continuity provided by overlaps or sleeves

(1) Tests should be carried out to determine:

— the flexural stiffness of the overlapped or sleeved part of the member system;

— the — generally non-linear — moment-rotation behaviour of the overlapped or sleeved part. If linear behaviour is assumed in the calculations, both minimum and maximum values of the rotational stiffness should be considered (see A.9.3). The redistribution of bending moments may only be applied if failure occurs at the support and if lateral displacements are prevented at the support (e.g. by a cleat plate)

— the resistance of the overlapped or sleeved part to a combination of a support reaction and a bending moment;

— the resistance to combined shear force and bending moment.

Alternatively, these characteristics may be determined by numerical methods with a model validated by a sufficient number of tests.

##### 11.1.3.4 Serviceability criteria

(1) The serviceability criteria relevant to members should be satisfied.

#### 11.1.4 Design resistance

##### 11.1.4.1 Resistance of cross-sections

(1) The cross-sectional resistance of a members subject to axial force and transverse load should be verified as indicated in Figure 11.2 by superposing the stresses resulting from:

— the bending moment in the plane of the web $M_{y',Ed}$;

— the axial force $N_{Ed}$;

— the equivalent lateral load $q_{h,Ed}$ acting on the free flange, causing lateral bending of the free flange, see (3).

(2) The maximum design value of the stresses in the cross-section should satisfy the criteria in Formulae (11.3) and (11.4):

— in the restrained flange:

$$ \frac{\sigma_{max,Ed}}{f_y/\gamma_{M0}} = \frac{N_{Ed}}{A_{eff}f_y/\gamma_{M0}} + \frac{M_{y',Ed}}{W_{eff,y'}f_y/\gamma_{M0}} \le 1 \tag{11.3} $$

— in the free flange:

$$ \frac{\sigma_{max,Ed}}{f_y/\gamma_{M0}} = \frac{N_{Ed}}{A_{eff}f_y/\gamma_{M0}} + \frac{M_{y',Ed}}{W_{eff,y'}f_y/\gamma_{M0}} + \frac{M_{fz',Ed}}{W_{fz'}f_y/\gamma_{M0}} \le 1 \tag{11.4} $$

where

$A_{eff}$ is the area of the effective cross-section in uniform compression;

$f_y$ is the yield strength as defined in 5.2.2;

$M_{fz',Ed}$ is the design value of the bending moment in the free flange due to the lateral load $q_{h,Ed}$, see Formula (11.5);

$W_{eff,y'}$ is the section modulus of the effective cross-section in bending about the $y'-y'$ axis;

$W_{fz'}$ is the elastic section modulus of the cross-section consisting of the gross cross-section of the free flange and the contributing part of the web, for bending about its own centroidal axis $z'$-$z'$ axis; unless a more sophisticated analysis is carried out the contributing part of the web may be taken equal to 1/5 of the depth of the web in the case of C- and Z-sections and 1/6 of the depth of the web in the case of Σ-section, measured from the web-flange intersection, see Figure 11.2;

![[images/en1993_3_fig112.png]]

*Figure 11.2 — Superposition of stresses* *(PDF 138, печатная с. 134)*

(3) The equivalent lateral load $q_{h,Ed}$ acting on the free flange, representing the effects of torsion and lateral bending in the cross-section, should be obtained from Formula (11.5):

$$ q_{h,Ed} = k_h\,q_{Ed} \tag{11.5} $$

(4) The coefficient $k_h$ should be obtained as indicated in Table 11.2 for common types of cross-section. Otherwise, it should be justified by appropriate analysis.

**Table 11.2 — Conversion of torsion and lateral bending effects into an equivalent lateral load $k_h q_{Ed}$** *(PDF 139, печатная с. 135)*

| Case | Scheme and formula |
|---|---|
| $k_{h0}$ coefficient for lateral load on free flange<br>($k_{h0}$ corresponds to loading applied at the shear centre) | |
| (a) Point-symmetric Z-section | ![[images/en1993_3_sch112_top_a.png]]<br>$k_{h0} = \dfrac{h_w t\left(b_f^2 + 2c_1 b_f - 2c_1^2 b_f/h_w\right)}{4 I_{y'}}$ |
| (b) Z-, C- or $\Sigma$-sections | ![[images/en1993_3_sch112_top_b.png]]<br>$k_{h0} = \dfrac{I_{yz'} g_s}{I_{y'} h_w}$ |
| **Equivalent lateral load factor $k_h$** | |
| (a) Gravity loading — Z-, C- or $\Sigma$-sections | ![[images/en1993_3_sch112_gravity.png]]<br>$k_h = k_{h0}$ (left); &nbsp; $k_h = k_{h0} + a_s/h_w$ (middle); &nbsp; $k_h = k_{h0} + a_s/h_w^{***}$ (right) |
| (b) Uplift loading — Z-, C- or $\Sigma$-sections | ![[images/en1993_3_sch112_uplift.png]]<br>$k_h = k_{h0} - a_s/h_w^{*}$ (left); &nbsp; $k_h = k_{h0} + a_s/h_w^{**}$ (middle); &nbsp; $k_h = k_{h0} + a_s/h_w^{**}$ (right) |

with:

$g_s$ is the distance from the loaded flange to the shear centre (measured in $z'$-direction)

$a_s$ is the distance from the load $q_{Ed}$ to the shear centre (measured in $y'$-direction)

$I'$ is the moment of inertia of the cross-section about the relevant $y'$-$y'$ or $z'$-$z'$ axis

\* If $a_s/h_w > k_{h0}$ then the load $k_h q_{Ed}$ is acting in the opposite direction.

\*\* The position of the load $q_{Ed}$ is limited to locations between the edges of the top flange.

\*\*\* If the shear centre is located to the right of the load $q_{Ed}$ then the equivalent lateral load is acting in the opposite direction.

**Key**

1 shear centre

(5) The lateral bending moment $M_{fz',Ed}$ may be determined from Formula (11.6), except for a member with the free flange in tension, where, due to the positive influence of flange curling and second-order effects, the lateral bending moment $M_{fz',Ed}$ may be taken equal to zero:

$$ M_{fz',Ed} = \kappa_R\,M_{0,fz',Ed} \tag{11.6} $$

where

$M_{0,fz',Ed}$ is the initial lateral bending moment in the free flange without any spring support;

$\kappa_R$ is a correction factor accounting for the effective spring support.

(6) The initial lateral bending moment in the free flange $M_{0,fz',Ed}$ may be determined from Table 11.3 for the critical locations in the span, at the supports, at the anti-sag bars and between the anti-sag bars.

(7) The correction factor $\kappa_R$ for the relevant location and boundary conditions may be determined from Table 11.3, using a value of the coefficient $k_{ss}$ given by Formula (11.7):

$$ k_{ss} = \frac{K\,L_a^4}{\pi^4 E I_{fz'}} \tag{11.7} $$

where

$I_{fz'}$ is the moment of inertia of the cross-section consisting of the gross cross-section of the free flange and the contributing part of the web, for bending about the $z'$-$z'$ axis, see 11.1.4.1(2); when numerical analysis is carried out, see 11.1.2(5);

$K$ is the lateral spring stiffness per unit length, see 11.1.5;

$L_a$ is the distance between anti-sag bars or, if none are present, the span $L$ of the member.

Alternatively, the theory of memberon an elastic Winkler foundation may be used to determine $\kappa_R$.

**Table 11.3 — Values of initial bending moment $M_{0,fz',Ed}$ and correction factor $\kappa_R$ (range of validity limited to $k_{ss} \le 40$)** *(PDF 140, печатная с. 136)*

| System | Location | $M_{0,fz',Ed}$ | $\kappa_R$ |
|---|---|---|---|
| ![[images/en1993_3_sch113_r1.png]] | m | $\dfrac{1}{8}\,q_{h,Ed} L_a^2$ | $\kappa_R = \dfrac{1 - 0{,}0225\,k_{ss}}{1 + 1{,}013\,k_{ss}}$ |
| ![[images/en1993_3_sch113_r2.png]] | m | $\dfrac{9}{128}\,q_{h,Ed} L_a^2$ | $\kappa_R = \dfrac{1 - 0{,}0141\,k_{ss}}{1 + 0{,}416\,k_{ss}}$ |
| ![[images/en1993_3_sch113_r2.png]] | e | $-\dfrac{1}{8}\,q_{h,Ed} L_a^2$ | $\kappa_R = \dfrac{1 + 0{,}0314\,k_{ss}}{1 + 0{,}396\,k_{ss}}$ |
| ![[images/en1993_3_sch113_r3.png]] | m | $\dfrac{1}{24}\,q_{h,Ed} L_a^2$ | $\kappa_R = \dfrac{1 - 0{,}0125\,k_{ss}}{1 + 0{,}198\,k_{ss}}$ |
| ![[images/en1993_3_sch113_r3.png]] | e | $-\dfrac{1}{12}\,q_{h,Ed} L_a^2$ | $\kappa_R = \dfrac{1 + 0{,}0178\,k_{ss}}{1 + 0{,}191\,k_{ss}}$ |

**Key**

1 anti-sag bar or support

##### 11.1.4.2 Buckling resistance of the free flange

(1) If the free flange is subjected to compression, its buckling resistance should be verified using the criterion in Formula (11.8):

$$ \frac{1}{\chi_{fz'}f_{yb}/\gamma_{M1}}\left(\frac{N_{Ed}}{A_{eff}} + \frac{M_{y',Ed}}{W_{eff,y'}}\right) + \frac{M_{fz',Ed}}{W_{fz'}f_{yb}/\gamma_{M1}} \le 1 \tag{11.8} $$

where

$\chi_{fz'}$ is the reduction factor for lateral-torsional buckling (flexural buckling of the free flange).

with

$$ \chi_{fz'} = \frac{1}{\varphi_{fz'} + \sqrt{\varphi_{fz'}^2 - 0,75\bar{\lambda}_{fz'}^2}} \le \min\left(1; \frac{1}{\bar{\lambda}_{fz'}^2}\right) \tag{11.9} $$

$$ \varphi_{fz'} = 0,5\left(1 + 0,34\,(\bar{\lambda}_{fz'} - 0,4) + 0,75\bar{\lambda}_{fz'}^2\right) \tag{11.10} $$

In case a member is subjected to an axial compressive force $N_{Ed} >$ 0,04 $N_{cr,y'}$, flexural buckling of the member about the axis $y'-y'$ of the cross-section should also be checked according to 8.2.5, Formula (8.71), under consideration of $N_{Ed}$, $M_{y,Ed} = M_{y',Ed}$ and $M_{z,Ed} = M_{fz',Ed}$, replacing the principal axes $y-y$ and $z-z$ by the centroidal axis $y'$-$y'$ and the centroidal axis $z'$-$z'$ of the free flange plus the contributing part of the web (see 11.1.4.1(2)), and using $\chi_y = \chi_{y'}$, $\chi_{LT} = \chi_{fz'}$ and $\omega_{x,LT} = 1,0.$

(2) The relative slenderness $\lambda_{fz'}$ for flexural buckling of the free flange should be determined from Formula (11.11):

$$ \bar{\lambda}_{fz'} = \frac{l_{fz'}}{i_{fz'}\lambda_1} \tag{11.11} $$

with

$$ \lambda_1 = \pi\sqrt{\frac{E}{f_{yb}}} \tag{11.12} $$

where

$l_{fz'}$ is the buckling length of the free flange, determined from (3);

$i_{fz'}$ is the radius of gyration of the cross-section, consisting of the gross cross-section of the free flange and the contributing part of the web, for bending about the $z'$-$z'$ axis, see 11.1.4.1(2).

(3) The buckling length should be determined by appropriate analysis. Provided that 0 $\le k_{ss} \le 200,$ the buckling length of a free flange with varying compressive stress over the span length $L$ (as shown in Figures 11.3 and 11.4) may be obtained from Formula (11.13):

$$ l_{fz'} = \eta_1 L_a\left(1 + \eta_2\,k_{ss}^{\eta_3}\right)^{\eta_4} \tag{11.13} $$

where

$L_a$ is the distance between anti-sag bars or, if none are present, the span $L$ of the member;

$k_{ss}$ is as given in 11.1.4.1(7);

$\eta_1$ to $\eta_4$ are coefficients which depend on the number of anti-sag bars and are given in Table 11.4 for gravity loading and Table 11.5 for uplift loading.

Tables 11.4 and 11.5 are only valid for:

— equal spans;

— equal distances between anti-sag bars (if present);

— uniformly distributed transverse loading on members and without axial load;

— systems without overlaps or sleeves, or members with sleeves and overlaps, provided that the connection system may be considered as fully continuous with constant moment of inertia

— members without anti-sag bars, or members with anti-sag bars which, if present, provide full lateral restraint to the free flange at the anti-sag bar locations.

Alternatively, with the exception of cantilevers, the following values from Formulae (11.14) and (11.15) may be used:

— for gravity loading:

$$ \eta_1 = 0,75 \quad \text{and} \quad \eta_2 = \eta_3 = \eta_4 = 0; \tag{11.14} $$

— for uplift loading

$$ \eta_1 = 0,95 \quad \text{and} \quad \eta_2 = \eta_3 = \eta_4 = 0. \tag{11.15} $$

In overlapped or sleeved connections, the buckling length of the free flange should account for the potential effect of lack of full continuity on the bending moment distribution in the members.

![[images/en1993_3_fig113.png]]

*Figure 11.3 — Varying compressive stress in the free flange for gravity load cases* *(PDF 142, печатная с. 138)*

![[images/en1993_3_fig114.png]]

*Figure 11.4 — Varying compressive stress in the free flange for uplift load cases* *(PDF 143, печатная с. 139)*

**Table 11.4 — Coefficients $\eta_i$ for gravity loading with 0, 1, 2, 3 or 4 anti-sag bars** *(PDF 143, печатная с. 139)*

| Location | Number of anti-sag bars | $\eta_1$ | $\eta_2$ | $\eta_3$ | $\eta_4$ |
|---|---|---|---|---|---|
| End span | 0 | 0,414 | 1,72 | 1,11 | −0,178 |
| Intermediate span | 0 | 0,657 | 8,17 | 2,22 | −0,107 |
| End span | 1 | 0,515 | 1,26 | 0,868 | −0,242 |
| Intermediate span | 1 | 0,596 | 2,33 | 1,15 | −0,192 |
| End and intermediate span | 2 | 0,596 | 2,33 | 1,15 | −0,192 |
| End and intermediate span | 3 and 4 | 0,694 | 5,45 | 1,27 | −0,168 |

**Table 11.5 — Coefficients $\eta_i$ for uplift loading with 0, 1, 2, 3 or 4 anti-sag bars** *(PDF 143, печатная с. 139)*

| Location | Number of anti-sag bars | $\eta_1$ | $\eta_2$ | $\eta_3$ | $\eta_4$ |
|---|---|---|---|---|---|
| Simple span | 0 | 0,694 | 5,45 | 1,27 | −0,168 |
| End span | 0 | 0,515 | 1,26 | 0,868 | −0,242 |
| Intermediate span | 0 | 0,306 | 0,232 | 0,742 | −0,279 |
| Simple and end spans | 1 | 0,800 | 6,75 | 1,49 | −0,155 |
| Intermediate span | 1 | 0,515 | 1,26 | 0,868 | −0,242 |
| Simple span | 2 | 0,902 | 8,55 | 2,18 | −0,111 |
| End and intermediate spans | 2 | 0,800 | 6,75 | 1,49 | −0,155 |
| Simple and end spans | 3 and 4 | 0,902 | 8,55 | 2,18 | −0,111 |
| Intermediate span | 3 and 4 | 0,800 | 6,75 | 1,49 | −0,155 |

#### 11.1.5 Lateral spring stiffness provided to the free flange of a member

(1) The partial lateral support provided to the free flange of a member by the sheeting, liner trays or sandwich panels should be modelled as a lateral spring acting at the free flange, see Table 11.1. The total lateral stiffness $K$ per unit length should be determined from Formula (11.16):

$$ \frac{1}{K} = \frac{1}{K_A} + \frac{1}{K_B} + \frac{1}{K_C} \tag{11.16} $$

where

$K_A$ is the lateral stiffness resulting from the rotational stiffness of the joint between the sheeting, liner trays or sandwich panels and the member;

$K_B$ is the lateral stiffness resulting from the distortion of the cross-section of the member;

$K_C$ is the lateral stiffness resulting from the flexural stiffness of the sheeting.

(2) The term $1/K_C$ in Formula (11.16) may be neglected.

(3) The value of K should be obtained from Formula (11.17):

$$ \frac{1}{K} = \frac{h_w^2}{C_D} = \frac{h_w^2}{C_{D,A}} + \frac{h_w^2}{C_{D,B}} + \frac{h_w^2}{C_{D,C}} \tag{11.17} $$

where

$C_{D,A}$, $C_{D,B}$, $C_{D,C}$ are the rotational stiffnesses according to 11.4.2;

$h_w$ is the depth of the web of the cross-section, measured between the midlines of the flanges, see Figure 11.5.

(4) The rotational stiffness $C_{D,B}$ resulting from the distortion of the cross-section of a member may be determined from Formula (11.18):

$$ \frac{h_w^2}{C_{D,B}} = \frac{4h_w^2(1-\nu^2)(h_d + b_{mod})}{E t^3} \tag{11.18} $$

where the dimension $b_{mod}$ is determined as follows:

— for cases where the equivalent lateral force $q_{h,Ed}$ tends to bring the member into contact with the sheeting at the member web-flange junction:

$$ b_{mod} = a_{fp} \tag{11.19} $$

— for cases where the equivalent lateral force $q_{h,Ed}$ tends to bring the member into contact with the sheeting at the tip of the member flange or the flange-lip junction:

$$ b_{mod} = 2a_{fp} + b \tag{11.20} $$

where

$t$ is the thickness of the member;

$a_{fp}$ is the distance from the sheet-to-member fastener to the member web, see Figure 11.5;

$b$ is the width of the member flange connected to the sheeting, see Figure 11.5;

$h_w$ is the depth of the web of the member, measured between the midlines of the flanges, see Figure 11.5;

$h_d$ is the developed length of the member web, measured between the midlines of the flanges, see Figure 11.5.

![[images/en1993_3_fig115.png]]

*Figure 11.5 — Member and attached sheeting* *(PDF 145, печатная с. 141)*

#### 11.1.6 Forces in sheet-to-member fasteners and reaction forces

(1) Fasteners fixing the sheeting to the member should be checked for a combination of a shear force $q_s e$, perpendicular to the member axis, and a tensile force $q_t e,$ where $q_s$ and $q_t$ may be calculated using Table 11.6 and $e$ is the pitch of the fasteners. The shear force due to stabilizing effects, see EN1993-1-1, should be added to the shear force $q_s e$. Furthermore, the shear force due to diaphragm action, acting in the longitudinal direction of the member, should be vectorially added to $q_s e$.

**Table 11.6 — Shear force and tensile force in the fastener** *(PDF 146, печатная с. 142)*

| Member and loading | Shear force per unit length $q_s$ | Tensile force per unit length $q_t$ |
|---|---|---|
| Z-member, gravity loading | $(1 + \xi)\,k_h q_{Ed}$<br>may be taken as 0 | $0$ |
| Z-member, uplift loading | $(1 + \xi)\,k_h q_{Ed}$ | $\left\vert \xi\,k_h q_{Ed}\,h/a_{fp} \right\vert + q_{Ed}$<br>with $(a_{fp} \cong b/2)$ |
| C-member, gravity loading | $(1 - \xi)\,k_h q_{Ed}$ | $\xi\,k_h q_{Ed}\,h/a_{fp}$ |
| C-member, uplift loading | $(1 - \xi)\,k_h q_{Ed}$ | $\xi\,k_h q_{Ed}\,h/(b - a_{fp}) + q_{Ed}$ |

with

$\xi$ &nbsp; factor according to (4)

$k_h$ &nbsp; equivalent lateral load factor according to Table 11.2

$a_{fp}$ &nbsp; see Figure 11.5

(2) The fasteners fixing the member to the supports should be checked for the reaction force $R_w$ in the plane of the web and the transverse reaction forces $F_{R1}$ and $F_{R2}$ in the planes of the flanges, see Figure 11.6. The forces $F_{R1}$ and $F_{R2}$ may be calculated using Table 11.7. The force $F_{R2}$ should also include loads parallel to the roof for sloped roofs. $F_{R2}$ should be transferred from the sheeting to the top flange of the member and further down on to the rafter (main beam) through the member/rafter connection (e.g. support cleat). The reaction forces at an inner support of a continuous member may be taken as 2,2 times the values given in Table 11.7.

**NOTE** 1 For sloped roofs vertical loads are resolved into a component perpendicular to the roof, acting as transvers loading on the members, and a component acting in the plane of the roof.

**NOTE** 2 If $F_{R1}$ is positive there is no tensile force in the fastener.

![[images/en1993_3_fig116.png]]

*Figure 11.6 — Reaction forces at support* *(PDF 146, печатная с. 142)*

**Table 11.7 — Reaction force at support for simply supported members** *(PDF 147, печатная с. 143)*

| Member and loading | Reaction force on bottom flange $F_{R1}$ | Reaction force on top flange $F_{R2}$ |
|---|---|---|
| Z-member, gravity loading | $(1 - \zeta)\,k_h q_{Ed} L/2$ | $(1 + \zeta)\,k_h q_{Ed} L/2$ |
| Z-member, uplift loading | $-(1 - \zeta)\,k_h q_{Ed} L/2$ | $-(1 + \zeta)\,k_h q_{Ed} L/2$ |
| C-member, gravity loading | $(1 - \zeta)\,k_h q_{Ed} L/2$ | $-(1 - \zeta)\,k_h q_{Ed} L/2$ |
| C-member, uplift loading | $-(1 - \zeta)\,k_h q_{Ed} L/2$ | $(1 - \zeta)\,k_h q_{Ed} L/2$ |

with

$\zeta$ &nbsp; factor according to (3)

$k_h$ &nbsp; equivalent lateral load factor according to Table 11.2

$L$ &nbsp; member length

$$ \zeta = 1 - \sqrt[3]{\kappa_R^2} \tag{11.21} $$

where

$\kappa_R$ is a correction factor given in Table 11.3.

(4) The factor $\xi$ may be taken from Formula (11.22):

$$ \xi = 0,67\,\zeta \tag{11.22} $$

### 11.2 Liner trays restrained by sheeting

#### 11.2.1 General

(1) The two narrow flanges of liner trays should be laterally restrained by attached profiled steel sheeting, members or other similar components.

**NOTE** Liner trays are large channel-type sections with two webs, two narrow flanges on one side and one wide flange on the other side, as generally shown in Figure 11.7.

![[images/en1993_3_fig117.png]]

*Figure 11.7 — Typical geometry for liner trays* *(PDF 148, печатная с. 144)*

(2) The resistance of the webs of liner trays to shear forces and to local transverse forces should be obtained using 8.1.5 to 8.1.11, but using the design value of $M_{lt,c,Rd}$ given by (3) or (4).

(3) The design value of the bending moment resistance $M_{lt,c,Rd}$ of a liner tray may be obtained using 11.2.2 provided that:

— the geometric properties are within the range given in Table 11.8;

— the depth $h_{lt,u}$ of the corrugations of the wide flange does not exceed $h/8$, where $h$ is the overall depth of the liner tray.

**Table 11.8 — Range of validity of provisions in 11.2.2** *(PDF 148, печатная с. 144)*

| Range of validity |
|---|
| $0{,}75\ \text{mm} \le t_{nom} \le 1{,}5\ \text{mm}$ |
| $30\ \text{mm} \le b_f \le 60\ \text{mm}$ |
| $60\ \text{mm} \le h \le 200\ \text{mm}$ |
| $300\ \text{mm} \le b_{lt} \le 600\ \text{mm}$ |
| $I_{lt,a}/b_{lt} \le 10\ \text{mm}^4/\text{mm}$ |
| $p_{1,lt} \le 2000\ \text{mm}$ |

(4) Alternatively, the bending moment resistance of a liner tray may be determined by testing, provided that it is ensured that the local behaviour of the liner tray is not affected by the testing equipment.

**NOTE** Appropriate testing procedures are given in Annex A.

#### 11.2.2 Bending moment resistance

##### 11.2.2.1 Wide flange in compression

(1) The bending moment resistance of a liner tray with its wide flange in compression should be determined using the step-by-step procedure outlined in Figure 11.8:

— Step 1: Determine the effective areas of all compression elements of the cross-section, based on values of the stress ratio $\psi = \sigma_2/\sigma_1$ obtained using the effective widths of the compression flanges but the area of the gross cross-section of the webs, see 7.6;

— Step 2: Find the centroid of the effective cross-section and obtain the design value of the bending moment resistance $M_{lt,c,Rd}$ from Formula (11.23):

$$ M_{lt,c,Rd} = 0,8\,W_{eff,min}\,\frac{f_{yb}}{\gamma_{M0}} \tag{11.23} $$

with

$$ W_{eff,min} = I_{y,eff}/z_c \quad \text{but} \quad W_{eff,min} \le I_{y,eff}/z_t; \tag{11.24} $$

where

$z_c$ and $z_t$ are as indicated in Figure 11.8.

![[images/en1993_3_fig118.png]]

*Figure 11.8 — Determination of bending moment resistance — wide flange in compression* *(PDF 150, печатная с. 146)*

##### 11.2.2.2 Wide flange in tension

(1) The bending moment resistance of a liner tray with its wide flange in tension should be determined using the step-by-step procedure outlined in Figure 11.9:

— Step 1: Locate the centroid of the gross cross-section;

— Step 2: Obtain the effective width of the wide flange $b_{lt,eff,curl}$ allowing for possible flange curling, from Formula (11.25):

$$ b_{lt,eff,curl} = \frac{53,3\cdot10^{10}\,e_{lt,0}^2\,t^3\,t_{lt,eq}}{h\,L\,b_{lt}^3} \tag{11.25} $$

where

$b_{lt}$ is the overall width of the wide flange;

$e_{lt,0}$ is the distance from the centroidal axis of the gross cross-section to the midline of the narrow flanges;

$h$ is the overall depth of the liner tray;

$L$ is the span of the liner tray;

$t_{lt,eq}$ is the equivalent thickness of the wide flange, given by:

$$ t_{lt,eq} = (12\,I_{lt,a}/b_{lt})^{1/3} \tag{11.26} $$

$I_{lt,a}$ is the moment of inertia of the wide flange about its own centroidal axis a-a parallel to the wide flange, as illustrated in Figure 11.7.

— Step 3: Determine the effective areas of all compression elements, based on values of the stress ratio $\psi = \sigma_2/\sigma_1$ obtained using the effective widths of the flanges but the area of the gross cross-section of the webs, see 7.6;

— Step 4: Find the centroid of the effective cross-section and obtain the design value of the bending moment resistance $M_{lt,t,Rd}$ using Formula (11.27):

$$ M_{lt,t,Rd} = 0,8\,\beta_{lt}\,W_{eff,com}\,\frac{f_{yb}}{\gamma_{M0}} \quad \text{but} \quad M_{lt,t,Rd} = 0,8\,W_{eff,t}\,\frac{f_{yb}}{\gamma_{M0}} \tag{11.27} $$

with

$W_{eff,com} = I_{y,eff}/z_c$

$W_{eff,t} = I_{y,eff}/z_t$

$\beta_{lt}$ is the correlation factor according to 11.2.2.4

![[images/en1993_3_fig119.png]]

*Figure 11.9 — Determination of bending moment resistance — wide flange in tension* *(PDF 152, печатная с. 148)*

(2) The effects of shear lag may be neglected if $L/b_{lt,eff} \ge 25.$ Otherwise, a reduced value of $\rho$ should be determined as specified in 8.1.4.3(1).

(3) Flange curling may be neglected in determining deflections at serviceability limit states.

(4) As a simplified alternative, the bending moment resistance of a liner tray with an unstiffened wide flange may be approximated by taking the same effective area for the wide flange in tension as for the two narrow flanges in compression combined.

##### 11.2.2.3 Buckling of the narrow flanges

(1) The correlation factor $\beta_{lt}$ which expresses the reduction in resistance due to buckling of the compressed narrow flange should be obtained from (2) to (4).

**NOTE** The bending moment resistance of liner trays with the wide flange in tension is limited by the buckling resistance of the narrow flanges. The narrow flanges are stabilized against lateral buckling by the connections of the outer cladding to the liner tray. The longitudinal spacing of fasteners $p_{1,lt}$ defines the buckling length of the compressed narrow flange.

(2) For a longitudinal spacing $p_{1,lt} \le 300$ mm, the correlation factor $\beta_{lt}$ may be set equal to 1,0.

(3) For a longitudinal spacing 300 mm $< p_{1,lt} \le 1$ 000 mm, the correlation factor $\beta_{lt}$ may conservatively be calculated using Formula (11.28):

$$ \beta_{lt} = 1,15 - \frac{p_{1,lt}}{2\,000} \tag{11.28} $$

where

$p_{1,lt}$ is the centre-to-centre spacing fasteners in the longitudinal direction providing lateral restraint to the narrow flanges, in [mm], see Figure 11.7.

(4) For a longitudinal spacing 300 mm $< p_{1,lt} \le 2000$ mm, the correlation factor $\beta_{lt}$ may be taken from Formula (11.29):

$$ \beta_{lt} = \frac{N_{b,Rk,1}}{N_{b,Rk,ref}} \tag{11.29} $$

where

$N_{b,Rk,ref}$ is the characteristic value of the buckling resistance of the narrow flange of the liner tray, calculated for a buckling length $L_{cr} = p_{1,lt,ref} = 300$ mm;

$N_{b,Rk,1}$ is the characteristic value of the buckling resistance of the narrow flange of the liner tray, calculated for a buckling length $L_{cr} = p_{1,lt}$;

$p_{1,lt}$ is the centre-to-centre spacing of the fasteners in the longitudinal direction providing lateral restraint to the narrow flanges, see Figure 11.7.

**NOTE** Formula (11.29) can also be used to scale test results for different longitudinal spacings of fasteners. In that case, $p_{1,lt,ref}$ corresponds to the longitudinal spacing of the fasteners used in the tests.

(5) The design value of the buckling resistance of a narrow flange of a liner tray in compression should be determined using the following step-by-step procedure for both $N_{b,Rk,ref}$ and $N_{b,Rk,1}$:

— Step 1: Determine the gross cross-section of the compressed narrow flange, consisting of the narrow flange, the edge stiffener and 1/5 of the web, as illustrated in Figure 11.10.

![[images/en1993_3_fig1110.png]]

*Figure 11.10 — Definition of the gross cross-sections of the compressed narrow flanges* *(PDF 153, печатная с. 149)*

If the widths of both narrow flanges of a liner tray differ, separate calculations are required for each flange using the factor $\beta_{lt}$ based on the mean values for both $N_{b,Rk,ref}$ and $N_{b,Rk,1}$.

— Step 2: Obtain the effective cross-section of the narrow flange, following the procedure given in 7.6.3.3 with a spring stiffness $K_{st,1}$ according to Formula (7.17), calculated for a coefficient $k_{lf} = 0.$

— Step 3: Obtain the elastic critical buckling load $N_{cr}$ of the flange, using the mechanical model of a member on an elastic foundation (Figure 11.11) with a spring stiffness $K_{fz}$ (see Figure 11.12) obtained from Formula (11.30):

$$ K_{fz} = \frac{E t^3}{4(1-\nu^2)(h^3 + 1,5h^2 b_{lt})} \tag{11.30} $$

![[images/en1993_3_fig1111.png]]

*Figure 11.11 — Mechanical model of the compressed narrow flange* *(PDF 154, печатная с. 150)*

![[images/en1993_3_fig1112.png]]

*Figure 11.12 — Mechanical model for calculating the spring stiffness $K_{fz}$* *(PDF 154, печатная с. 150)*

See CEN/TR 1993-1-103³ for the elastic critical buckling load of a member on an elastic foundation. NOTE Alternatively, the elastic critical buckling load can be calculated using $l_{fz'}$ according to 11.1.4.2.(2).

— Step 4: Obtain the characteristic value of the buckling resistance $N_{b,Rk}$ of the flange according to EN 1993-1-1 using the approach given in 11.1.4.2.

##### 11.2.2.4 Moment of inertia for calculating deflections

(1) The effective section for calculating deflections may be calculated using the procedures given in 11.2.2.1 and 11.2.2.2, but replacing $f_{yb}$ with $f_{yb}$/1,50.

### 11.3 Special considerations for sheeting

#### 11.3.1 Line load or point load on trapezoidal sheeting

##### 11.3.1.1 General

(1) When verifying the resistance to transverse forces according to 8.1.6 in the case of point loads or line loads on trapezoidal sheeting, the nature of the load distribution perpendicular to the span should be taken into account, a distinction being made between the direct loading of one or two adjacent ribs (direct load distribution) and indirect load distribution (i.e. loading via load-bearing intermediate systems).

³ Under preparation. Stage at the time of publication: prCEN/TR 1993-1-103.

##### 11.3.1.2 Direct load distribution without intermediate systems

(1) Unless a more precise analysis is carried out, concentrated loads $F_{Ed}$ that are applied to one or two adjacent ribs of a profiled sheet at a distance $x \le$ L/2 from the support may be assumed to be distributed as specified in Figure 11.13, if the load is applied via at least two webs and the loading width parallel to the direction of the span is at least 50 mm.

![[images/en1993_3_fig1113.png]]

*Figure 11.13 — Load distribution without intermediate load-distributing systems* *(PDF 155, печатная с. 151)*

(2) For the purpose of verifying the bending resistance of the trapezoidal sheeting, the load contribution of each rib $F_{rib,Ed}$ should be taken from Formula (11.31):

$$ F_{rib,Ed} = \frac{k_{ld,i}}{100}\cdot F_{Ed,i} \tag{11.31} $$

where

$k_{ld,i}$ is the load dispersal coefficient according to Table 11.9;

$F_{Ed.i}$ is the introduced load in the case of direct load distribution, see Figure 11.13.

(3) In addition, the web-crippling resistance should be checked.

**Table 11.9 — Load dispersal without intermediate load-distributing systems** *(PDF 156, печатная с. 152)*

| Distribution of load | Loaded rib $k_{ld,1}$ [%] | Adjacent rib $k_{ld,2}$ [%] |
|---|---|---|
| Both sides (intermediate rib) | $(352 - 0{,}8\,b_{rib})\left(\dfrac{x}{L_{span}} - 0{,}5\right)^2 + (12 + 0{,}2\,b_{rib})$ | $(44 - 0{,}1\,b_{rib})\left(1 - 4\left(\dfrac{x}{L_{span}} - 0{,}5\right)^2\right)$ |
| One side (edge rib) | $(240 - 0{,}6\,b_{rib})\left(\dfrac{x}{L_{span}} - 0{,}5\right)^2 + (40 + 0{,}15\,b_{rib})$ | $(60 - 0{,}15\,b_{rib})\left(1 - 4\left(\dfrac{x}{L_{span}} - 0{,}5\right)^2\right)$ |

where

$L_{span}$ &nbsp; is the span of the profiled sheet;

$x$ &nbsp; is the distance from the concentrated load to the adjacent support;

$b_{rib}$ &nbsp; is the rib width, in [mm].

#### 11.3.2 Perforated sheeting

(1) Perforated sheeting with the holes arranged in the shape of equilateral triangles, as illustrated in Figure 11.14, may be designed by calculation, provided that the rules for non-perforated sheeting are modified by introducing the equivalent thicknesses for elements of the sheeting with perforations given below.

**NOTE** These calculation rules tend to give rather conservative values. For more economical solutions design assisted by testing can be carried out in accordance with Clause 12 and Annex A.

![[images/en1993_3_fig1114.png]]

*Figure 11.14 — Perforated sheeting with the holes arranged in the shape of equilateral triangles* *(PDF 156, печатная с. 152)*

(2) Provided that 0,2 $\le d_{per}/a_{per} \le 0,9,$ the section properties of the gross cross-section may be calculated using Clause 7, but while replacing $t$ by $t_{a,eq}$, obtained from Formula (11.32):

$$ t_{a,eq} = 1,18\,t\left(1 - \frac{d_{per}}{0,9\,a_{per}}\right) \tag{11.32} $$

where

$d_{per}$ is the diameter of the perforations;

$a_{per}$ is the spacing between the centres of the perforations.

(3) Provided that 0,2 $\le d_{per}/a_{per} \le 0,9$ effective section properties may be calculated using Clause 7, but while replacing $t$ by $t_{b,eq}$, obtained from Formula (11.33):

$$ t_{b,eq} = t\sqrt[3]{1,18\left(1 - \frac{d_{per}}{a_{per}}\right)} \tag{11.33} $$

(4) The resistance of a single web to local transverse forces may be calculated using 8.1.6, but while replacing $t$ by $t_{c,eq}$, obtained from Formula (11.34):

$$ t_{c,eq} = t\left(1 - \left(\frac{d_{per}}{a_{per}}\right)^2\frac{s_{per}}{s_w}\right)^{3/2} \tag{11.34} $$

where

$s_{per}$ is the slant height of the perforated part of the web;

$s_w$ is the total slant height of the web.

#### 11.3.3 Sheeting with openings

(1) Openings and penetrations in trapezoidal or sinusoidal sheets shall be taken into account in the verification of the ultimate and serviceability limit states, and shall be indicated on the layout drawing.

(2) Circular or square openings up to $d_{per} = 125$ mm in a trapezoidal or sinusoidal sheet in the span (sagging moments only) may be used without additional design analysis if the distance from the end supports or the points of zero moment is less than or equal to 10 % of the span, provided that

— openings are located in the flange only, with a residual flange width $b_p \ge 0,2$$h;$

— the load is uniformly distributed;

— openings are spaced at least four ribs apart, measured perpendicular to the direction of the span.

(3) In the case of circular or square openings up to $d_{per} = 125$ mm (see Figure 11.15) in the span of a trapezoidal sheeting (sagging moments only), the effective width of the flange parts adjacent to the webs should be determined while considering them as outstand elements of width $b_p$ (see Figure 11.15).

The application range is as follows:

— openings are located in the flange only, with a residual flange width $b_p \ge 0.2$$h;$

— the load is uniformly distributed;

— openings are spaced at least four ribs apart, measured perpendicular to the direction of the span;

— there are no more than two holes in a flange, with minimum distances according to Figure 11.15.

![[images/en1993_3_fig1115.png]]

*Figure 11.15 — Sheeting with circular (a) or square (b) holes in flange* *(PDF 158, печатная с. 154)*

(4) For openings ranging from 125 mm $\times$ 125 mm to 300 mm $\times$ 300 mm in the span of trapezoidal sheeting (sagging moments only) framing may be omitted under the following conditions:

a) the opening should be reinforced by a plate with a thickness $t \ge 1,5$ $t_{sheet} \ge 1,13$ mm in accordance with Table 11.10;

b) the sheeting is subjected to uniformly distributed loading only;

c) the cross-section weakened by the opening is designed for $\alpha_{per}$ times the design value of the bending moment, as given by Formula (11.35):

$$ \frac{\alpha_{per}\,M_{Ed}}{M_{Rd}} \le 1 \tag{11.35} $$

where

$\alpha_{per}$ is the load amplification factor, see Table 11.11;

d) the cross-section weakened by the opening is designed for $\alpha_{per}$ times the design value of the shear force, analogously as in Formula (11.35);

e) there should be no more than one opening per metre in the direction perpendicular to the span of the profiled sheet;

f) the width of the cover plate should be chosen such that at least two webs on each side of the opening are covered and shoud be at least 600 mm.

g) the cover plate should be fastened to the top flanges of the trapezoidal or sinusoidal sheet as shown in Table 11.10.

(5) Framing of circular or square openings in liner trays may be omitted if the webs and at least 100 mm of the flanges adjacent to the webs of the liner tray remain in place. The spacing between openings, measured between their inner edges, should be at least twice the width of the wide flange $b_{lt}$ of the liner trays.

(6) Reinforcing members around the openings shall be installed in such a way that the existing profile geometry of the trapezoidal sheets or the liner trays is not changed — not even at the points of attachment to the reinforcing member. The reinforcing members shall meet at least the same requirements of corrosion protection as the adjacent sheeting.

(7) The minimum diameter of blind rivets when connecting the longitudinal edge of a profiled sheet adjacent to an opening in the laying area is 4 mm and the minimum diameter of screws is 4,2 mm.

**Table 11.10 — Openings in profiled sheets, fastening of cover plates to top flanges** *(PDF 159, печатная с. 155)*

| Case | Scheme |
|---|---|
| **a) Small pitch of ribs**<br>Opening arranged almost centrally with respect to top flange;<br>Opening in profiled sheet: 300 mm × 300 mm;<br>Cover plate with circular opening. | ![[images/en1993_3_sch1110_a.png]] |
| **b) Small pitch of ribs**<br>Opening arranged almost centrally with respect to bottom flange;<br>Opening in profiled sheet: 300 mm × 300 mm;<br>Cover plate with rectangular opening: 300 mm × 300 mm. | ![[images/en1993_3_sch1110_b.png]] |
| **c) Large pitch of ribs**<br>Opening arranged almost centrally with respect to top flange:<br>Opening in profiled sheet: 300 mm × 300 mm;<br>Cover plate with circular hole. | ![[images/en1993_3_sch1110_c.png]] |
| **d) Large pitch of ribs**<br>Opening arranged almost centrally with respect to bottom flange;<br>Opening in profiled sheet: 125 mm × 125 mm (design to be based on a rectangular opening in the cover plate of 300 mm × 300 mm). | ![[images/en1993_3_sch1110_d.png]] |

**Table 11.11 — Load amplification factor $\alpha_{per}$ in the case of openings in the laying area** *(PDF 160, печатная с. 156)*

| Diameter of opening $d_{per}$ [mm] | Load amplification factor $^{a}$ $\alpha_{per}$ |
|---|---|
| $\le 200$ | 1,5 |
| 300 | 2,5 |

$^{a}$ For diameters of the opening between 200 mm and 300 mm, the value $\alpha_{per}$ may be linearly interpolated.

#### 11.3.4 Trapezoidal sheeting with overlap at support

##### 11.3.4.1 Moment resisting overlap

###### 11.3.4.1.1 General

(1) Overlapping ends of sheeting may only be designed to transfer bending moments in the area around the inner supports of continuous systems. The different overlapping systems shown in Table 11.12 may be dimensioned according to 11.3.4.1 to 11.3.4.5.

**Table 11.12 — Static scheme of overlapping sheeting** *(PDF 160, печатная с. 156)*

| Clause | Overlapping system | Scheme |
|---|---|---|
| 11.3.4.2 | Single overlap with cantilevered lower sheeting<br>**SOL-L** | ![[images/en1993_3_sch1112_r1.png]] |
| 11.3.4.3 | Single overlap with cantilevered upper sheeting<br>**SOL-U** | ![[images/en1993_3_sch1112_r2.png]] |
| 11.3.4.4 | Double overlap<br>**DOL** | ![[images/en1993_3_sch1112_r3.png]] |
| 11.3.4.5 | Continuous sheeting reinforced above the support<br>**CR** | ![[images/en1993_3_sch1112_r4.png]] |

(2) For profiled sheeting thicker than 1,0 mm, depending on the cross-section (e.g. steep webs, $\phi >$ 75°, and flat trough, see Figure 11.16) flat sheets may be inserted between the bottom flanges in the area of the support to promote contact and load sharing at the overlap (see EN 1090-4).

(3) In the case of profiled sheeting partially perforated through the web, the fasteners should be arranged in the unperforated areas of the web.

(4) Overlaps shall not be considered to transfer bending moments in liner trays.

###### 11.3.4.1.2 Continous overlapping sheeting with fasteners in the web

(1) Overlapping sheeting may be considered as continuous if the overlapping length $a_{ol}$ is at least 0,08$L$, the fasteners are arranged as shown in Figure 11.16 and the lengths of the adjacent spans are about the same.

(2) For the fasteners, the limits on edge distances and spacings of Figure 11.16 should be applied.

![[images/en1993_3_fig1116.png]]

*Figure 11.16 — Trapezoidal sheeting with single overlap at support* *(PDF 161, печатная с. 157)*

(3) A minimum of two fasteners should be provided in each vertical row adjacent to the free edge of the upper sheeting.

###### 11.3.4.1.3 Static scheme accounting for deformations in the overlaps and the connections

(1) For the purpose of analysis, a static scheme according to Figure 11.17 should be used, where the fasteners are modelled as springs with spring constant $K_{ol,f}$ or $K_{ol,w}$ according to (4).

![[images/en1993_3_fig1117.png]]

*Figure 11.17 — Static scheme for trapezoidal sheeting with single overlap at supports* *(PDF 161, печатная с. 157)*

(2) The overlapping length should be between 0,065$L$ and 0,11$L$, where $L$ is the larger of the adjacent spans; the overlapping length should not be longer than 0,15 times the shorter adjacent span.

(3) The end and edge distances and the spacing of fasteners should fulfil the conditions in 10.3 and, for fasteners in the crest or trough, those in Table 11.13.

(4) The spring stiffness of the connections should be taken

— for fasteners in the flange from Formula (11.36):

$$ K_{ol,f} = 0,5\,k_{ol}\,E\sqrt{\frac{t^3 d_W}{h_w b_p}} \tag{11.36} $$

— for fasteners in the webs: the deformation may be omitted i.e.

$$ K_{ol,w} = \infty \tag{11.37} $$

where

$k_{ol}$ is a coefficient according to Table 11.13;

$d$ is the diameter of the fastener;

$d_W$ is the diameter of the washer;

$h_w$ is the depth of the profile;

$b_p$ is the width of the flat part of the flange according to Table 11.13.

The spring stiffness in Formula (11.36) refers to a single flange. If two flanges are connected, the deformations are doubled, i.e. $K_{ol,i} = 0,5$ $K_{ol,f}$ applies.

**Table 11.13 — Arrangement of fasteners at support and coefficient $k_{ol}$** *(PDF 162, печатная с. 158)*

| Scheme | Conditions |
|---|---|
| ![[images/en1993_3_sch1113_left.png]] | $e_1 \ge b_p$, $e_2 \ge 40\ \text{mm}$<br>$k_{ol} = 0{,}07$ |
| ![[images/en1993_3_sch1113_right.png]] | $e_1 \ge b_p$,<br>$e_2 \ge 40\ \text{mm}$<br>$k_{ol} = 0{,}13$ |

(5) The fasteners at the ends of the overlaps should be distributed over the depth of the web and fastened in the order indicated in Figure 11.18 (1,2,3,…); if needed, they may be arranged in two vertical rows.

![[images/en1993_3_fig1118.png]]

*Figure 11.18 — Trapezoidal sheeting with single overlap at support (SOL-L)* *(PDF 163, печатная с. 159)*

(6) The fasteners should be designed for the force in the springs of the static scheme according to Figure 11.17, with allowance for the slope of the web.

##### 11.3.4.2 Single overlap with overlapping lower sheeting (SOL-L)

(1) If gravity loading is dominant, the fasteners at the cantilevered end (section D in Figure 11.19) may be omitted in the SOL-L case. For uplift loading the sheeting should then be considered as simply supported.

(2) The lower sheeting should be designed depending on the position of the fasteners: W, TF or BF according to Figure 11.18.

![[images/en1993_3_fig1119.png]]

*Figure 11.19 — Support reaction force on overlapping lower sheeting (SOL-L)* *(PDF 163, печатная с. 159)*

(3) The fasteners should be designed for a design value of the shear force in each web taken from Formula (11.38):

$$ F_{k,ol,Ed} = \frac{\left|M_{supp,Ed}\right|}{2\,a_{ol}\sin\phi}\,b_{rib} \quad \text{for SOL-L} \tag{11.38} $$

where

$M_{supp,Ed}$ is the design value of the bending moment at the support;

$a_{ol}$ is the length of the overlap in Figure 11.17;

$\varphi$ is the angle of the web relative to the flanges (see Figure 11.18);

$b_{rib}$ is the rib width (pitch of the profile).

##### 11.3.4.3 Single overlap with overlapping upper sheeting (SOL-U)

(1) In the case of overlapping upper sheeting (SOL-U according to Table 11.12) the support reaction is distributed over the upper and lower sheeting according to Figure 11.20.

![[images/en1993_3_fig1120.png]]

*Figure 11.20 — Support reaction force on overlapping upper sheeting (SOL-U)* *(PDF 164, печатная с. 160)*

(2) The fasteners should be designed for a design value of the shear force in each web taken from Formula (11.39):

$$ F_{k,ol,Ed} = \frac{\left|M_{supp,Ed}\right| + a_{ol}\left|V_{supp,l,Ed}\right|}{2\,a_{ol}\sin\phi}\,b_{rib} \quad \text{for SOL-U} \tag{11.39} $$

where

$M_{supp,Ed}$ is the design value of the bending moment at the support;

$V_{supp,l,Ed}$ is the design value of the shear force to the left of the support in Figure 11.20;

$a_{ol}$ is the length of the overlap in Figure 11.20;

$\phi$ is the angle of the web relative to the flanges (see Figure 11.18);

$b_{rib}$ is the rib width (pitch of the profile).

##### 11.3.4.4 Double overlap (DOL)

(1) The bending moment resistance of a double overlap region (DOL according to Table 11.12) subjected to a combination of a bending moment and a support reaction should be taken as the sum of the bending moment resistance of the bottom sheeting at the support and the bending moment resistance of the upper sheeting, see Figure 11.21.

The bending moment and the support reaction resulting from the actions should reflect the fact that the increased stiffness of the double sheeting can alter the distribution of the internal forces in the sheeting, and they should be increased to no less than 1,1 times the values encountered in the corresponding continuous sheeting.

(2) If the bending moment is calculated with a model as shown in Figure 11.17, the bending moment resistance may be taken as the sum of the bending moment resistances of the two sheets at the support.

(3) The fasteners at the end of the overlap should resist a design value of the shear force taken from Formula (11.40):

$$ F_{K,ol,Ed} = \frac{\left|M_{supp,Ed}\right|/2 + q_{Ed}a_{ol}^2/2}{2\,a_{ol}\sin\phi}\,b_{rib} \quad \text{for DOL} \tag{11.40} $$

where

$M_{supp,Ed}$ is the design value of the bending moment at the support;

$\phi$ is the angle of the web relative to the flanges, see Figure 11.18;

$a_{ol}$ is the length of the overlap in Figure 11.21;

$b_{rib}$ is the rib width (pitch of the profile).

![[images/en1993_3_fig1121.png]]

*Figure 11.21 — Support reaction force and bending moment in doubly overlapping sheeting (DOL)* *(PDF 165, печатная с. 161)*

(4) The sheeting outside the ends of the overlap (points D and E in Figure 11.21) should be checked for the bending moment in that region without the need to account for interaction with the reaction force between the two sheets.

(5) The end of the upper sheeting should be checked for the reaction force $F_{K,ol,Ed}$ and the resistance $R_{wRd}$ should be based on a loaded length equal to the vertical distance between the fasteners in section E.

(6) If gravity loading is dominant and there is no uplift loading in the relevant load combination, the fasteners at the cantilevered end D in Figure 11.21 may be omitted.

##### 11.3.4.5 Local reinforcement (CR)

(1) The resistance of sheeting reinforced with additional sheeting placed above the continuous sheeting (CR according to Table 11.12 and Figure 11.22) may be obtained from the same procedure as described for a double overlap in 11.3.4.4.

![[images/en1993_3_fig1122.png]]

*Figure 11.22 — Support reaction force on continuous sheeting with reinforcement (CR)* *(PDF 166, печатная с. 162)*

(2) Fasteners should be mounted in the webs at the cantilevered ends D and E and above the support A.

(3) If the reinforcing sheeting is placed under the continuous sheeting, the shear and bending resistance above the support may be taken equal to the sum of the resistances of the two sheets. The sheeting outside the ends of the overlap should be checked according to 11.3.4.4(4).

#### 11.3.5 Trapezoidal sheeting with side overlaps

(1) An overlap at the seam (side overlap) of sheeting may be used to increase the stiffness and the bending resistance under distributed loads (which should be constant in the transverse direction). In this case, the design value of the bending moment resistance of the sheeting may be increased by multiplying with the factor taken from Formula (11.41):

$$ \mu_{so} = 1 + 1,02\left(\frac{n_p}{n_c} - 0,02\,\frac{n_c}{n_p}\right) \tag{11.41} $$

where

$n_c$ is the number of corrugations between the longitudinal edge of the sheet and the corresponding edge of the next sheet, see Figure 11.23;

$n_p$ is the number of whole corrugations with overlapping sheeting within the width $n_c$ times $b_{rib}$, see Figure 11.23.

with

$$ 1 \le n_p \le n_c \tag{11.42} $$

and

$$ n_p \ge n_c/7 \tag{11.43} $$

(2) See EN 1090-4 for detailing rules.

![[images/en1993_3_fig1123.png]]

*Figure 11.23 — Side overlap of sheeting* *(PDF 166, печатная с. 162)*

### 11.4 Lateral and torsional restraints of members provided by sheeting, liner trays or sandwich panels

#### 11.4.1 Lateral restraint on members

##### 11.4.1.1 General

(1) If sheeting, liner trays or sandwich panels are connected to a member and the condition expressed by Formula (11.44) is met, the membermay be regarded as laterally restrained at the connection in the plane of the sheeting, liner trays or sandwich panels.

$$ S \ge \left(EI_w\frac{\pi^2}{L^2} + GI_T + EI_z\frac{\pi^2}{L^2}\,0,25\,h^2\right)\frac{70}{h^2} \tag{11.44} $$

where

$S$ is the shear stiffness provided by the sheeting, liner trays or sandwich panels, regarding the deformation in their plane;

$I_w$ is the warping constant of the member;

$I_T$ is the torsion constant of the member;

$I_z$ is the moment of inertia about the minor axis of the cross-section of the member;

$L$ is the span of the member;

$h$ is the depth of the member.

(2) Formula (11.44) may also be used to examine the lateral stability of the flanges of members connected to cladding types other than sheeting, liner trays or sandwich panels, provided that the connections are of suitable design.

##### 11.4.1.2 Lateral restraint provided by steel trapezoidal sheeting

(1) The shear stiffness of trapezoidal sheeting connected to the member at each rib and connected in every side overlap may be determined from Formula (11.45):

$$ S = 1\,000\sqrt{t^3}\left(50 + 10\sqrt[3]{L_{dia}}\right)\frac{a_{pur}}{h_w} \quad \text{in [N]} \tag{11.45} $$

where

$t$ is the design thickness of the sheeting in [mm];

$L_{dia}$ is the overall length of the roof diaphragm in the direction of the span of the trapezoidal sheeting in [mm];

$a_{pur}$ is the distance between the members in [mm], see Figure 11.24;

$h_w$ is the profile depth of the sheeting in [mm].

Formula (11.45) only applies if shear connectors are provided between the sheeting and the end rafters.

(2) If the sheeting is only connected to an edge member of the diaphragm at every second rib, then the value $S$ given by Formula (11.45) should be multiplied by 0,20.

**NOTE** For additional information about the shear stiffness $S$ of trapezoidal sheeting, see ECCS guidance (NOTE to 11.5.1(3)) or design by testing.

##### 11.4.1.3 Lateral restraint provided by steel liner trays

(1) For steel liner trays the shear stiffness $S$ is given by Formula (11.46):

$$ S = S_{lt}\,a_{pur} \tag{11.46} $$

where

$S_{lt}$ is the shear stiffness of a steel liner tray diaphragm per unit length according to (2);

$a_{pur}$ is the distance between the members.

(2) The shear stiffness $S_{lt}$ per unit length may be obtained from Formula (11.47):

$$ S_{lt} = \frac{k_\alpha\,L_{dia}\,b_{lt}}{p_{1,lt}(b - b_{lt})} \tag{11.47} $$

where

$L_{dia}$ is the overall length of the shear diaphragm (in the direction of the span of the liner trays);

$b$ is the overall width of the shear diaphragm ($b = \Sigma b_{lt}$);

$p_{1,lt}$ is the centre-to-centre spacing of the fasteners in the longitudinal direction;

$k_{\alpha}$ is a stiffness factor.

(3) The stiffness factor $k_{\alpha}$ may conservatively be taken equal to 2000 N/mm, unless more accurate values are derived from tests.

(4) The design value of the shear flow in the liner tray $v_{lt,Ed}$ per unit length of the span due to ultimate limit state design loads should not exceed the design value of the shear flow $v_{lt,Rd}$ per unit length of the span given by Formula (11.48):

$$ v_{lt,Rd} = 8,43\,E\sqrt[4]{I_{lt,a}(t/b_{lt})^9} \tag{11.48} $$

where

$I_{lt,a}$ is the moment of inertia of the wide flange about its own centroidal axis a-a, see Figure 11.7;

$b_{lt}$ is the overall width of the wide flange.

(5) The shear flow in the liner tray $v_{lt,Ed,ser}$ per unit length of the span due to serviceability design loads should not exceed $v_{lt,Rd,ser}$ per unit length of the span given by Formula (11.49):

$$ v_{lt,Rd,ser} = \frac{S_{lt}}{750} \tag{11.49} $$

where

$S_{lt}$ is the shear stiffness of the steel liner tray diaphragm per unit length of the span, obtained from (2).

##### 11.4.1.4 Lateral restraint provided by sandwich panels

(1) The shear stiffness of sandwich panels connected to the member using at least one pair and at most 4 pairs of fasteners may be calculated from Formula (11.50):

$$ S = \frac{k_v}{2b_{sw}}\sum_{k=1}^{n_k} c_k^2 \tag{11.50} $$

where

$k_v$ is the shear stiffness determined from Table 11.14;

$b_{sw}$ is the panel width;

$c_k$ is the distance between the two fasteners of a pair $k$;

$n_k$ is the number of pairs of fasteners per panel and support.

The sandwich panels should be placed perpendicular to the members.

**NOTE** Additional information about the shear stiffness S of sandwich panels (e.g. regarding the edge distance of connectors) is provided in ECCS Publication 135/CIB Publication 379: European Recommendations on the Stabilization of Steel Structures by Sandwich Panels (2014).

**Table 11.14 — Shear stiffness $k_v$ [kN/mm] of fastenings** *(PDF 169, печатная с. 165)*

| Nominal thickness of inner face sheet | Steel grade: S 220GD | Steel grade: S 280GD | Steel grade: $\ge$ S 320GD |
|---|---|---|---|
| 0,40 mm | 1,6 | 1,9 | 2,0 |
| 0,50 mm | 2,0 | 2,3 | 2,5 |
| 0,63 mm | 2,4 | 2,9 | 3,1 |
| 0,75 mm | 2,8 | 3,3 | 3,6 |

**NOTE:** Linear interpolation is allowed with respect to the steel grade and the nominal thickness of the inner face sheet.

(2) Table 11.14 may be applied within the ranges given in Table 11.15. The effect of the core material on the $k_v$ values may be neglected.

**Table 11.15 — Application range of Table 11.14** *(PDF 169, печатная с. 165)*

| Parameter | Application range |
|---|---|
| Nominal diameter $d$ of fasteners | $5{,}5\ \text{mm} \le d \le 8{,}0\ \text{mm}$ |
| Total panel thickness $D$ | $D \ge 40\ \text{mm}$ |
| Nominal thickness $t_{F2}$ of inner face sheet | $0{,}40\ \text{mm} \le t_{F2} \le 1{,}00\ \text{mm}$ |
| Nominal thickness $t_{supp}$ of supporting structure | $1{,}50\ \text{mm} \le t_{supp}$ |

#### 11.4.2 Rotational restraint of members

##### 11.4.2.1 General

(1) The rotational restraint provided to a member by sheeting, sandwich panels or liner trays connected to its top flange may be modelled as a rotational spring acting at the top flange of the member, see Figure 11.24. The total rotational spring stiffness $C_D$ should be determined from Formula (11.51):

$$ C_D = \frac{1}{\dfrac{1}{C_{D,A}} + \dfrac{1}{C_{D,B}} + \dfrac{1}{C_{D,C}}} \tag{11.51} $$

where

$C_{D,A}$ is the rotational spring stiffness (per unit of member length) of the connection between the member and the sheeting, sandwich panel or liner trays;

$C_{D,B}$ is the rotational spring stiffness (per unit of member length) due to the distortion of the member cross-section, deduced from an analysis of the distortional deformations of the member cross-section, where the flange in compression is the free one. Where the flange in compression is the connected one: $C_{D,B} = \infty$;

$C_{D,C}$ is the rotational spring stiffness (per unit of member length) corresponding to the flexural stiffness of the sheeting, sandwich panel or liner trays.

(2) The values of $C_{D,A}$, $C_{D,B}$, $C_{D,C}$ may be may be obtained by either calculation or testing (see Clause 12 and A.6) or by a combination of both.

(3) The value of $C_{D,C}$ may be taken as the minimum value from Formula (11.52) obtained from analytical models of the type shown in Figure 11.24, taking account of the rotations of the adjacent members and the degree of continuity of the sheeting, liner trays or sandwich panels:

$$ C_{D,C} = m/\theta \tag{11.52} $$

where

$m$ is the applied bending moment per unit width of sheeting, liner trays or sandwich panels, applied as indicated in Figure 11.24;

$\theta$ is the resulting rotation, measured as indicated in Figure 11.24 [radians].

![[images/en1993_3_fig1124.png]]

*Figure 11.24 — Model for calculating $C_{D,C}$* *(PDF 170, печатная с. 166)*

(4) Alternatively, a conservative value of $C_{D,C}$ may be obtained from Formula (11.53):

$$ C_{D,C} = \frac{k_{pur}\,E I_{eff}}{a_{pur}} \tag{11.53} $$

in which $k_{pur}$ is a coefficient accounting for the type of member, e.g. with respect to the members in Figure 11.24, with the following values:

$$ k_{pur} = 2; \tag{11.54} $$

$$ k_{pur} = 3; \tag{11.55} $$

$$ k_{pur} = 4 \tag{11.56} $$

$$ k_{pur} = 6; \tag{11.57} $$

where

$I_{eff}$ is the effective moment of inertia per unit width of the sheeting, liner tray or sandwich panel;

$a_{pur}$ is the spacing of the member, see Figure 11.24.

##### 11.4.2.2 Rotational restraint provided by steel trapezoidal sheeting

(1) For trapezoidal sheeting connected to the top flange of a member, provided that the sheet-to-member fasteners are positioned centrally on the top flange, the value of $C_{D,A}$ may be determined from Formula (11.58) as follows:

$$ C_{D,A} = C_{100}\cdot k_{ba}\cdot k_t\cdot k_{b,corr}\cdot k_A\cdot k_{bu} \tag{11.58} $$

where

$$ k_{ba} = (b_a/100)^2 \qquad \text{if } b_a < 125\ \text{mm}; \tag{11.59} $$

$$ k_{ba} = 1,25\,(b_a/100) \qquad \text{if } 125\ \text{mm} \le b_a < 200\ \text{mm}; \tag{11.60} $$

$$ k_t = (t_{nom}/0,75)^{1,1} \qquad \text{if } t_{nom} \ge 0,75\ \text{mm; positive position of the sheeting}; \tag{11.61} $$

$$ k_t = (t_{nom}/0,75)^{1,5} \qquad \text{if } t_{nom} \ge 0,75\ \text{mm; negative position of the sheeting}; \tag{11.62} $$

$$ k_t = (t_{nom}/0,75)^{1,5} \qquad \text{if } t_{nom} < 0,75\ \text{mm}; \tag{11.63} $$

$$ k_{b,corr} = 1,0 \qquad \text{if } b_{corr} \le 185\ \text{mm}; \tag{11.64} $$

$$ k_{b,corr} = 185/b_{corr} \qquad \text{if } b_{corr} > 185\ \text{mm}; \tag{11.65} $$

$k_A$ is a coefficient depending on the loading and the position of the sheeting as follows:

— For gravity loading:

$$ k_A = 1,0 + (q_{pur} - 1,0)\cdot 0,08 \qquad \text{if } t_{nom} = 0,75\ \text{mm; positive position of the sheeting}; \tag{11.66} $$

$$ k_A = 1,0 + (q_{pur} - 1,0)\cdot 0,16 \qquad \text{if } t_{nom} = 0,75\ \text{mm; negative position of the sheeting}; \tag{11.67} $$

$$ k_A = 1,0 + (q_{pur} - 1,0)\cdot 0,095 \qquad \text{if } t_{nom} = 1,00\ \text{mm; positive position of the sheeting}; \tag{11.68} $$

$$ k_A = 1,0 + (q_{pur} - 1,0)\cdot 0,095 \qquad \text{if } t_{nom} = 1,00\ \text{mm; negative position of the sheeting}; \tag{11.69} $$

with:

$q_{pur}$ [kN/m] $\le$ 12 kN/m is the load introduced by the sheeting into the member;

taking into account that:

— linear interpolation between $t_{nom} = 0,75$ and $t_{nom} = 1,0$ mm is allowed;

— for $t_{nom} <$ 0,75 mm: $k_A = 1,0$;

— for $t_{nom} >$ 1 mm, the Formulae (11.65) and (11.66) for $k_A$ should be used with $t_{nom} = 1$ mm.

— For uplift loading:

$$ k_A = 1,0; \tag{11.70} $$

$$ k_{bu} = \sqrt{\frac{b_{u,max}}{b_u}} \qquad \text{if } b_u > b_{u,max},\ \text{otherwise } k_{bu} = 1; \tag{11.71} $$

where

$b_a$ is the width of the member flange [in mm];

$b_{corr}$ is the corrugation width [in mm];

$b_u$ is the width of the sheeting flange which is fastened to the member, see Table 11.16;

$b_{u,max}$ is given in Table 11.16;

$C_{100}$ is a rotation coefficient provided in Table 11.16, representing the value of $C_{D,A}$ when $b_a = 100$ mm.

**NOTE** The position of sheeting is considered positive when the narrow flange is in contact with the member and negative when the wide flange is in contact with the member.

(2) Provided that there is no insulation present between the sheeting and the member, the value of the rotation coefficient $C_{100}$ may be obtained from Table 11.16.

**Table 11.16 — Rotation coefficient $C_{100}$ for trapezoidal steel sheeting** *(PDF 173, печатная с. 169)*

| Positioning of sheeting: Positive $^{a}$ | Positioning of sheeting: Negative $^{a}$ | Sheet fastened through: Trough | Sheet fastened through: Crest | Pitch of fasteners: $e = b_{corr}$ | Pitch of fasteners: $e = 2b_{corr}$ | Washer diameter [mm] | $C_{100}$ [kNm/m] | $b_{u,max}$ [mm] |
|---|---|---|---|---|---|---|---|---|
| **For gravity loading:** | | | | | | | | |
| × | | × | | × | | 22 | 5,2 | 40 |
| × | | × | | | × | 22 | 3,1 | 40 |
| | × | | × | × | | $K_a$ | 10,0 | 40 |
| | × | | × | | × | $K_a$ | 5,2 | 40 |
| | × | × | | × | | 22 | 3,1 | 120 |
| | × | × | | | × | 22 | 2,0 | 120 |
| **For uplift loading:** | | | | | | | | |
| × | | × | | × | | 16 | 2,6 | 40 |
| × | | × | | | × | 16 | 1,7 | 40 |

**Key**

$b_{corr}$ &nbsp; is the corrugation width;

$b_u$ &nbsp; is the width of the sheeting flange which is fastened to the member.

$K_a$ indicates a steel saddle washer with $t \ge 0{,}75$ mm, see below

| Saddle washer | Sheet fastened |
|---|---|
| ![[images/en1993_3_sch1116_washer.png]] | **Sheet fastened:**<br>— through the trough:<br>![[images/en1993_3_sch1116_trough.png]]<br>— through the crest:<br>![[images/en1993_3_sch1116_crest.png]] |

The values in this Table are valid for:

— sheet fastener screws of diameter: $\Phi = 6{,}3$ mm;

— steel washers of thickness: $t_w \ge 1{,}0$ mm.

$^{a}$ The position of sheeting is positive when the narrow flange is in contact with the member and negative when the wide flange is in contact with the member.

##### 11.4.2.3 Rotational restraint provided by aluminium trapezoidal sheeting

(1) The value of $C_{D,A}$ for aluminium trapezoidal sheeting conforming to EN 1999-1-4, connected to the top flange of the member, may be determined from Formula (11.72):

$$ C_{D,A} = C_{100}\cdot k_{ba}\cdot k_t\cdot k_{b,corr}\cdot k_{bu} \tag{11.72} $$

where

$$ k_{ba} = (b_a/100)^2 \qquad \text{if } b_a < 100\ \text{mm}; \tag{11.73} $$

$$ k_{ba} = 1,25\,(b_a/100) \qquad \text{if } 125\ \text{mm} \le b_a < 200\ \text{mm}; \tag{11.74} $$

$$ k_t = (t_{nom}/0,7\ \text{mm}) \qquad \text{if } t_{nom} \ge 0,70\ \text{mm; gravity loading}; \tag{11.75} $$

$$ k_t = 0,0 \qquad \text{if } t_{nom} < 0,70\ \text{mm; gravity loading}; \tag{11.76} $$

$$ k_t = 1,0 \qquad \text{if } t_{nom} \ge 0,80\ \text{mm; uplift loading}; \tag{11.77} $$

$$ k_t = 0,0 \qquad \text{if } t_{nom} < 0,80\ \text{mm; uplift loading}; \tag{11.78} $$

$$ k_{b,corr} = 1,0 \qquad \text{if } b_{corr} \le b_{corr,max}; \tag{11.79} $$

$$ k_{b,corr} = b_{corr,max}/b_{corr} \qquad \text{if } b_{corr} > b_{corr,max}; \tag{11.80} $$

$$ k_{bu} = \sqrt{\frac{b_{u,max}}{b_u}} \qquad \text{if } b_u > b_{u,max},\ \text{otherwise } k_{bu} = 1; \tag{11.81} $$

where

$b_a$ is the width of the member flange [in mm];

$b_{corr}$ is the corrugation width [in mm];

$b_{corr,max}$ is given in Table 11.17;

$b_u$ is the width of the sheeting flange which is fastened to the member;

$b_{u,max}$ is given in Table 11.17;

$C_{100}$ is a rotation coefficient given in see Table 11.17, representing the value of $C_{D,A}$ when $b_a = 100$ mm.

(2) Provided that there is no insulation present between the sheeting and the members, the value of the rotation coefficient $C_{100}$ may be obtained from Table 11.17.

**Table 11.17 — Rotation coefficient $C_{100}$ for trapezoidal aluminium sheeting** *(PDF 175, печатная с. 171)*

| Positioning of sheeting: Positive $^{a}$ | Positioning of sheeting: Negative $^{a}$ | Sheet fastened through: Trough | Sheet fastened through: Crest | Pitch of fasteners: $e = b_{corr}$ | Pitch of fasteners: $e = 2b_{corr}$ | Washer $\varnothing$ [mm] | Washer $t$ [mm] | $C_{100}$ [kNm/m] | $b_{corr,max}$ [mm] | $b_{u,max}$ [mm] |
|---|---|---|---|---|---|---|---|---|---|---|
| **For gravity loading:** | | | | | | | | | | |
| × | | × | | × | | 19 | $\ge 1{,}0$ | 7,0 | 124 | 35 |
| × | | × | | | × | 19 | $\ge 1{,}0$ | 4,0 | 124 | 35 |
| × | | | × | × | | 19 | $\ge 1{,}0$ | 3,2 | 200 | 35 |
| × | | | × | | × | 19 | $\ge 1{,}0$ | 2,0 | 200 | 35 |
| **For uplift loading:** | | | | | | | | | | |
| | × | × | | | × | 19 | $\ge 1{,}0$ | 1,3 | 124 | 63 |
| | × | | × | | × | $K_a$ | $\ge 0{,}75$ | 3,0 | 124 | 63 |
| × | | × | | | × | 19 | $\ge 1{,}0$ | 4,1 | 124 | 20 |

**Key**

$b_{corr}$ &nbsp; is the corrugation width;

$b_u$ &nbsp; is the width of the sheeting flange which is fastened to the member.

$K_a$ indicates a steel saddle washer with $t \ge 0{,}75$ mm, see below

| Saddle washer | Sheet fastened |
|---|---|
| ![[images/en1993_3_sch1116_washer.png]] | **Sheet fastened:**<br>— through the trough:<br>![[images/en1993_3_sch1116_trough.png]]<br>— through the crest:<br>![[images/en1993_3_sch1116_crest.png]] |

$^{a}$ The position of sheeting is positive when the narrow flange is in contact with the member and negative when the wide flange is in contact with the member.

##### 11.4.2.4 Rotational restraint provided by steel liner trays

(1) For steel liner trays with $t_{nom} \ge 0,75$ mm and $b_{lt} \le 600$ mm, a connection rigidity $C_{D,A} = 1,7$ kNm/m may be used if a more precise analysis has not been carried out. The liner tray shall be fixed with at least two fasteners per panel and per support, with a distance $\le$ 75 mm between the fastener and the web, as illustrated in Figure 5 of EN 1090-4:2018.

**NOTE** This also applies to liner trays with perforations according to 11.3.2.

##### 11.4.2.5 Rotational restraint provided by sandwich panels

(1) For sandwich panels, a reduced rotational stiffness $C_{D,A}$ should be used based on testing to account for the indentation of the fastener and the potential presence of a gap between the upper flange of the member and the inner face of the sandwich panel caused by uplift loading.

For gravity loading the rotational stiffness $C_{D,A}$

— for members symmetric about the minor axis may be taken from Formula (11.82):

$$ C_{D,A} = 0,75\,k_{c1}\,E_{C,t,\theta}\,b_a^2 \tag{11.82} $$

— for members with Σ-, Z-, U- or C-cross-sections may be taken from Formula (11.83):

$$ C_{D,A} = 0,75\,k_{c2}\,E_{C,t,\theta} \tag{11.83} $$

where

$$ E_{C,t,\theta} = \frac{E_C}{1 + \varphi_{\theta,t}}\sqrt{k_1^3} \tag{11.84} $$

with

$E_c$ is the elastic modulus of the core, see Table 11.19;

$k_1$ is a factor according to EN 14509:2013, A.5.5.5;

$b_a$ is the width of the member flange;

$k_{c1}$ and $k_{c2}$ are coefficients given in Table 11.18.

(2) The remaining parameters, as well as the application range of the Formulae (11.82) to (11.84), are given in Table 11.19.

**Table 11.18 — Coefficients $k_{c1}$ and $k_{c2}$** *(PDF 176, печатная с. 172)*

| Core material | Geometry of outer face (at the head of fastener) | $k_{c1}$ [–] | $k_{c2}$ [mm²] |
|---|---|---|---|
| PUR/PIR and XPS/EPS | profiled $^{a}$ | 0,180 | 648 |
| PUR/PIR and XPS/EPS | slightly profiled/flat | 0,142 | 511 |
| Mineral wool | profiled $^{a}$ | 0,089 | 320 |
| Mineral wool | slightly profiled/flat | 0,048 | 173 |

$^{a}$ Depth of profiling $\ge 30$ mm.

**Table 11.19 — Additional parameters and application range of the Formulae (11.82) to (11.84) and Table 11.18** *(PDF 177, печатная с. 173)*

| Parameter | Value / range |
|---|---|
| **Parameters depending on the duration of loading [$t$]** | |
| Core materials PUR/PIR and XPS/EPS, $t = 2\,000$ hours | $\varphi_{\theta,2000} = 1{,}29$ |
| Core materials PUR/PIR and XPS/EPS, $t = 100\,000$ hours | $\varphi_{\theta,100000} = 1{,}83^{a}$ |
| Core material mineral wool, $t = 2\,000$ hours | $\varphi_{\theta,2000} = 1{,}35$ |
| Core material mineral wool, $t = 100\,000$ hours | $\varphi_{\theta,100000} = 2{,}31^{a}$ |
| **Additional parameters and application range** | |
| Width $b_a$ [mm] of the flange of a member which is symmetric about the minor axis | $60\ \text{mm} \le b_a \le 180\ \text{mm}$ |
| Width $b_a$ [mm] of the flange of a $\Sigma$-, Z-, U- or C-cross-section | $60\ \text{mm} \le b_a \le 80\ \text{mm}$ |
| Elastic modulus of the core $E_C$;<br>$E_C$ may be taken as the mean value of the compressive modulus $E_{Cc}$ and the tensile modulus $E_{Ct}$<br>$E_C = 0{,}5\,(E_{Cc} + E_{Ct})$ [N/mm²] | $2{,}0\ \text{N/mm}^2 \le E_C \le 8{,}0\ \text{N/mm}^2$ |
| Sheet thickness $t_{cor}$ of both faces of the panel | $0{,}38 \le t_{cor} \le 0{,}71\ \text{mm}$ |
| Characteristic value of the compressive strength $f_{Cc}$ of the core material | core materials PUR/PIR and XPS/EPS:<br>$f_{Cc} \ge 0{,}08\ \text{N/mm}^2$<br>core material mineral wool:<br>$f_{Cc} \ge 0{,}05\ \text{N/mm}^2$ |
| Characteristic value of the tensile strength $f_{Ct}$ of the core material | $f_{Ct} \ge 0{,}06\ \text{N/mm}^2$ |
| Diameter of the washer $d_W$ | $d_W \ge 16\ \text{mm}$ |

If higher values of the parameters $b_a$, $E_C$ and $t_{cor}$ are encountered, the calculation procedure may be applied, but these values should be reduced to the corresponding upper limits of the application range. If lower values are encountered, tests according to EN 14509 shall be performed.

$^{a}$ Values given for a duration of loading of $t = 100\,000$ hours may also be applied for longer durations.

### 11.5 Stressed skin design

#### 11.5.1 General

(1) The interaction between structural members and sheeting panels which are designed to act together as parts of a combined structural system may be accounted for as described in 11.5.

(2) The provisions given in 11.5 should only be applied to diaphragms that are made of steel.

(3) Diaphragms may consist of profiled sheeting used as roof or wall cladding or floor decking. They may also consist of wall or roof structures composed of liner trays.

**NOTE** Additional information on the verification procedure of such diaphragms can be found in ECCS Publication No. 88 (1995): European recommendations for the application of metal sheeting acting as a diaphragm.

#### 11.5.2 Diaphragm action

(1) In stressed skin design, advantage may be taken of the contribution that diaphragms used as roofing, flooring or wall cladding make to the overall stiffness and strength of the structural frame, by means of their stiffness and strength in shear.

(2) Roofs and floors may be treated as deep plate girders extending throughout the length of a building, resisting transverse in-plane loads and transmitting them to end gables, or to intermediate stiffened frames. The panel of sheeting may be treated as a web that resists in-plane transverse loads in shear, with the edge members acting as flanges that resist axial tensile and compressive forces, see Figures 11.25 and 11.26.

(3) Similarly, rectangular wall panels may be treated as bracing systems that act as shear diaphragms to resist in-plane forces.

![[images/en1993_3_fig1125.png]]

*Figure 11.25 — Stressed skin action in a flat-roof building* *(PDF 178, печатная с. 174)*

#### 11.5.3 Necessary conditions

(1) Methods of stressed skin design that utilize sheeting as an integral part of a structure, may only be used under the following conditions:

— the use made of the sheeting, in addition to its primary purpose, is limited to the formation of shear diaphragms to resist structural displacement in the plane of that sheeting;

— the diaphragms have longitudinal edge members to carry flange forces arising from diaphragm action;

— the diaphragm forces in the plane of a roof or floor are transmitted to the foundations by means of braced frames, further stressed-skin diaphragms, or other methods of sway resistance;

— suitable structural connections are used to transmit diaphragm forces to the main steel framework and to join the edge members acting as flanges;

— the sheeting is treated as a structural component that cannot be removed without proper consideration;

— the project specification, including the calculations and drawings, draws attention to the fact that the building is designed to utilize stressed skin action;

— in sheeting with the corrugation oriented in the longitudinal direction of the roof the flange forces due to diaphragm action may be taken up by the sheeting.

(2) Stressed skin design may be used in the roofs, floors and facades of buildings.

(3) Stressed skin diaphragms may be used predominantly to resist wind loads, snow loads and other loads that are applied through the sheeting itself. They may also be used to resist small transient loads, such as the surge from light overhead cranes or hoists on runway beams, but may not be used to resist permanent external loads, such as those from mechanical plant.

![[images/en1993_3_fig1126.png]]

*Figure 11.26 — Stressed skin action in a pitched roof building* *(PDF 179, печатная с. 175)*

#### 11.5.4 Profiled steel sheet diaphragms

(1) In a profiled steel sheet diaphragm, see Figure 11.27, both ends of the sheets should be attached to the supporting members by means of self-tapping screws, cartridge-fired pins, welding, bolts or other fasteners of a type that will not work loose in service, pull out, or fail in shear before causing tearing of the sheeting. All such fasteners should be fixed directly through the sheeting into the supporting member, for example through the troughs of profiled sheets, unless special measures are taken to ensure that the connections effectively transmit the forces assumed in the design.

(2) The seams between adjacent sheets should be fastened by rivets, self-drilling screws, welds, or other fasteners of a type that will not work loose in service, pull out, or fail in shear before causing tearing of the sheeting. The spacing of such fasteners should not exceed 500 mm.

(3) The distances from all fasteners to the edges and ends of the sheets should be adequate to prevent premature tearing of the sheets.

(4) Small randomly arranged openings, up to 3 % of the relevant area, may be introduced without special calculation, provided that the total number of fasteners is not reduced. Openings up to 15 % of the relevant area (i.e. the surface area of the diaphragm taken into account in the calculations) may be introduced if justified by detailed calculations. Areas that contain larger openings should be split into smaller areas, each with full diaphragm action.

![[images/en1993_3_fig1127.png]]

*Figure 11.27 — Design model of a diaphragm* *(PDF 180, печатная с. 176)*

(5) All sheeting that also forms part of a stressed-skin diaphragm should first be designed for its primary purpose in bending. To ensure that any deterioration of the sheeting would be apparent in bending before the resistance to stressed skin action is affected, it should then be verified that the shear stress due to diaphragm action does not exceed 0,25 $f_{yb}/\gamma_{M1}$.

(6) The resistance of the seam connections and the sheet-to-member connections in the direction parallel to the corrugations should be designed for the acting design value of the load. The shear resistance of the sheet-to-purlin fasteners and sheet-to-rafter fasteners (for sheeting connected directly to main beams) should satisfy the criterion in Formula (11.82), unless the prying action due to profile distortion (see Figure 11.28(6)) and the force perpendicular to the purlin due to slip in the seams (see Figure 11.28(5)) are accounted for by appropriate calculation.

$$ \frac{1,5\,F_{v,Ed}}{\min\left(F_{b,Rd}, F_{n,Rd}\right)} \le 1 \tag{11.85} $$

where

$F_{b,Rd}$ and $F_{n,Rd}$ are the design values of the resistances of the fastening calculated using Tables 10.2 to 10.5;

$F_{v,Ed}$ is the design value of the acting shear load.

Prying action due to profile distortion may be avoided by using end reinforcement, see Figure 11.28(9). The combination of shear force and wind uplift should be checked in accordance with 10.3(8).

For any other type of failure in fastenings the design value of the resistance should exceed the design value of the acting load by at least 25 %.

![[images/en1993_3_fig1128.png]]

*Figure 11.28 — Design model of diaphragm deformations* *(PDF 181, печатная с. 177)*

#### 11.5.5 Steel liner tray diaphragms

(1) Liner trays used to form shear diaphragms should have stiffened wide flanges.

(2) Liner trays in shear diaphragms should be inter-connected by seam fasteners (normally blind rivets) through the web at a spacing $p_{1,lt}$ of not more than 300 mm and located at a distance $e_u$ from the wide flange of not more than 30 mm, as shown in Figure 11.29.

(3) An accurate evaluation of deformations accounting for the fasteners may be made using a similar procedure to that for trapezoidal sheeting.

**NOTE** EAD 330046-01-0602 can be used.

![[images/en1993_3_fig1129.png]]

*Figure 11.29 — Location of seam fasteners* *(PDF 182, печатная с. 178)*

> Текст перенесен и сверен по растрам страниц PDF 132–182 (печатные с. 128–178) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
