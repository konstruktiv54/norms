# 7 Hollow section joints

## 7.1 General

### 7.1.1 Scope

(1) This section gives detailed application rules to determine the static design resistances of uniplanar and multiplanar joints in lattice structures composed of circular, square or rectangular hollow sections, and of uniplanar joints in lattice structures composed of combinations of hollow sections with open sections.

(2) The static design resistances of the joints are expressed in terms of maximum design axial and/or moment resistances for the brace members.

(3) These application rules are valid both for hot finished hollow sections to EN 10210 and for cold formed hollow sections to EN 10219, if the dimensions of the structural hollow sections fulfil the requirements of this section.

(4) For hot finished hollow sections and cold formed hollow sections the nominal yield strength of the end product should not exceed 460 N/mm². For end products with a nominal yield strength higher than 355 N/mm² , the static design resistances given in this section should be reduced by a factor 0,9.

(5) The nominal wall thickness of hollow sections should not be less than 2,5 mm.

(6) The nominal wall thickness of a hollow section chord should not be greater than 25 mm unless special measures have been taken to ensure that the through thickness properties of the material will be adequate.

(7) For fatigue assessment see EN 1993-1-9.

(8) The types of joints covered are indicated in Figure 7.1.

### 7.1.2 Field of application

(1) The application rules for hollow section joints may be used only where all of the conditions given in 7.1.2(2) to 7.1.2(8) are satisfied.

(2) The compression elements of the members should satisfy the requirements for Class 1 or Class 2 given in EN 1993-1-1 [AC2] for the condition of axial compression [AC2]

(3) The angles $\theta_i$ between the chords and the brace members, and between adjacent brace members, should satisfy:

$$\theta_i \ge 30^\circ$$

(4) The ends of members that meet at a joint should be prepared in such a way that their cross-sectional shape is not modified. Flattened end connections and cropped end connections are not covered in this section.

(5) In gap type joints, in order to ensure that the clearance is adequate for forming satisfactory welds, the gap between the brace members should not be less than $(t_1 + t_2)$.

(6) In overlap type joints, the overlap should be large enough to ensure that the interconnection of the brace members is sufficient for adequate shear transfer from one brace to the other. In any case the overlap should be at least 25%.

[AC2] If the overlap exceeds $\lambda_{ov,lim} = 60\%$ in case the hidden seam of the overlapped brace is not welded or $\lambda_{ov,lim} = 80\%$ in case the hidden seam of the overlapped brace is welded or if the braces are rectangular sections with $h_i < b_i$ and/or $h_j < b_j$, the connection between the braces and the chord face should be checked for shear. [AC2]

(7) Where overlapping brace members have different thicknesses and/or different strength grades, the member with the lowest $t_i f_{yi}$ value should overlap the other member.

(8) Where overlapping brace members are of different widths, the narrower member should overlap the wider one.

![[images/en1993_1_8_fig71.png]]

*Figure 7.1: Types of joints in hollow section lattice girders*

## 7.2 Design

### 7.2.1 General

[AC1] (1)P The design values of the internal axial forces both in the brace members and in the chords at the ultimate limit state shall not exceed the design resistances of the members determined from EN 1993-1-1. [AC1]

[AC1] (2)P The design values of the internal axial forces in the brace members at the ultimate limit state shall also not exceed the design resistances of the joints given in 7.4, 7.5, 7.6 or 7.7 as appropriate. [AC1]

(3) The stresses $\sigma_{0,Ed}$ or $\sigma_{p,Ed}$ in the chord at a joint should be determined from:

$$\sigma_{0,Ed} = \frac{N_{0,Ed}}{A_0} + \frac{M_{0,Ed}}{W_{el,0}} \tag{7.1}$$

$$\sigma_{p,Ed} = \frac{N_{p,Ed}}{A_0} + \frac{M_{0,Ed}}{W_{el,0}} \tag{7.2}$$

where:

$$N_{p,Ed} = N_{0,Ed} - \sum_{i>0} N_{i,Ed}\cos\theta_i$$

### 7.2.2 Failure modes for hollow section joints

(1) The design joint resistances of connections between hollow sections and of connections between hollow sections and open sections, should be based on the following failure modes as applicable:

a) **Chord face failure** (plastic failure of the chord face) or chord plastification (plastic failure of the chord cross-section);

b) **Chord side wall failure** (or **chord web failure**) by yielding, crushing or instability (crippling or buckling of the chord side wall or chord web) under the compression brace member;

c) **Chord shear failure**;

d) **Punching shear** failure of a hollow section chord wall (crack initiation leading to rupture of the brace members from the chord member);

e) **Brace failure** with reduced effective width (cracking in the welds or in the brace members);

f) **Local buckling** failure of a brace member or of a hollow section chord member at the joint location.

NOTE: The phrases printed in boldface type in this list are used to describe the various failure modes in the tables of design resistances given in 7.4 to 7.7.

(2) Figure 7.2 illustrates failure modes (a) to (f) for joints between CHS brace and chord members.

(3) Figure 7.3 illustrates failure modes (a) to (f) for joints between RHS brace and chord members.

(4) Figure 7.4 illustrates failure modes (a) to (f) for joints between CHS or RHS brace members and I or H section chord members.

(5) Although the resistance of a joint with properly formed welds is generally higher under tension than under compression, the design resistance of the joint is generally based on the resistance of the brace in compression to avoid the possible excessive local deformation or reduced rotation capacity or deformation capacity which might otherwise occur.

![[images/en1993_1_8_fig72.png]]

*Figure 7.2: Failure modes for joints between CHS members*

![[images/en1993_1_8_fig73.png]]

*Figure 7.3: Failure modes for joints between RHS brace members and RHS chord members*

![[images/en1993_1_8_fig74.png]]

*Figure 7.4: Failure modes for joints between CHS or RHS brace members and I or H section chord members*

## 7.3 Welds

### 7.3.1 Design resistance

[AC1] (1)P The welds connecting the brace members to the chords shall be designed to have sufficient resistance to allow for non-uniform stress-distributions and sufficient deformation capacity to allow for redistribution of bending moments. [AC1]

(2) In welded joints, the connection should normally be formed around the entire perimeter of the hollow section by means of a butt weld, a fillet weld, or combinations of the two. However in partially overlapping joints the hidden part of the connection need not be welded, provided that the axial forces in the brace members are such that their components perpendicular to the axis of the chord do not differ by more than 20%.

(3) Typical weld details are indicated in 1.2.7 Reference Standards: Group 7.

(4) The design resistance of the weld, per unit length of perimeter of a brace member, should not normally be less than the design resistance of the cross-section of that member per unit length of perimeter.

(5) The required throat thickness should be determined from section 4.

(6) The criterion given in 7.3.1(4) may be waived where a smaller weld size can be justified both with regard to resistance and with regard to deformation capacity and rotation capacity, taking account of the possibility that only part of its length is effective.

(7) For rectangular structural hollow sections the design throat thickness of flare groove welds is defined in Figure 7.5.

![[images/en1993_1_8_fig75.png]]

*Figure 7.5: Design throat thickness of flare groove welds in rectangular structural hollow section*

(8) For welding in cold-formed zones, see 4.14.

## 7.4 Welded joints between CHS members

### 7.4.1 General

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.1, the design resistances of welded joints between circular hollow section members may be determined using 7.4.2 and 7.4.3.

(2) For joints within the range of validity given in Table 7.1, only chord face failure and punching shear need be considered. The design resistance of a connection should be taken as the minimum value for these two criteria.

(3) For joints outside the range of validity given in Table 7.1, [AC2] all the failure modes given in [AC2] 7.2.2 should be considered. In addition, the secondary moments in the joints caused by their rotational stiffness should be taken into account.

**Table 7.1: Range of validity for welded joints between CHS brace members and CHS chords**

| Condition | Sub-condition | Value |
|---|---|---|
| [AC2] Diameter ratio | | $0,2 \le d_i/d_0 \le 1,0$ |
| Chords | tension | $10 \le d_0/t_0 \le 50$ (generally), but: |
| Chords | compression | Class 1 or 2 and<br>$10 \le d_0/t_0 \le 50$ (generally), but: |
| Braces | tension | $d_i/t_i \le 50$ |
| Braces | compression | Class 1 or 2 |
| Overlap | | $25\% \le \lambda_{ov} \le \lambda_{ov,lim.}$, see 7.1.2 (6) |
| Gap | | $g \ge t_1 + t_2$ [AC2] |

### 7.4.2 Uniplanar joints

[AC1] (1)P In brace member connections subject only to axial forces, the design internal axial force $N_{i,Ed}$ shall not exceed the design axial resistance of the welded joint $N_{i,Rd}$ obtained from Table 7.2, Table 7.3 or Table 7.4 as appropriate. [AC1]

(2) Brace member connections subject to combined bending and axial force should satisfy:

[AC2] $$\frac{N_{i,Ed}}{N_{i,Rd}} + \left[\frac{M_{ip,i,Ed}}{M_{ip,i,Rd}}\right]^2 + \frac{|M_{op,i,Ed}|}{M_{op,i,Rd}} \le 1,0 \tag{7.3}$$ [AC2]

where:

$M_{ip,i,Rd}$ is the design in-plane moment resistance;
$M_{ip,i,Ed}$ is the design in-plane internal moment;
$M_{op,i,Rd}$ is the design out-of-plane moment resistance;
$M_{op,i,Ed}$ is the design out-of-plane internal moment.

**Table 7.2: Design axial resistances of welded joints between CHS brace members and CHS chords**

| Case | Scheme | Design resistance |
|---|---|---|
| **Chord face failure — T and Y joints** | ![[images/en1993_1_8_sch72_r1.png]] | $N_{1,Rd} = \dfrac{\gamma^{0,2} k_p f_{y0} t_0^2}{\sin\theta_1}(2,8 + 14,2\beta^2)/\gamma_{M5}$ |
| **Chord face failure — X joints** | ![[images/en1993_1_8_sch72_r2.png]] | $N_{1,Rd} = \dfrac{k_p f_{y0} t_0^2}{\sin\theta_1}\dfrac{5,2}{1 - 0,81\beta}/\gamma_{M5}$ |
| **Chord face failure — K and N gap or overlap joints** | ![[images/en1993_1_8_sch72_r3.png]] | $N_{1,Rd} = \dfrac{k_g k_p f_{y0} t_0^2}{\sin\theta_1}\left(1,8 + 10,2\dfrac{d_1}{d_0}\right)/\gamma_{M5}$<br>$N_{2,Rd} = \dfrac{\sin\theta_1}{\sin\theta_2}N_{1,Rd}$ |
| [AC2] **Punching shear failure for K, N and KT gap joints and T, Y and X joints** &nbsp; $[i = 1, 2 \text{ or } 3]$ [AC2] | | When $d_i \le d_0 - 2t_0$:<br>$N_{i,Rd} = \dfrac{f_{y0}}{\sqrt{3}}t_0\pi d_i\dfrac{1+\sin\theta_i}{2\sin^2\theta_i}/\gamma_{M5}$ |
| **Factors $k_g$ and $k_p$** | | $k_g = \gamma^{0,2}\left(1 + \dfrac{0,024\gamma^{1,2}}{1 + \exp(0,5g/t_0 - 1,33)}\right)$ &nbsp; (see Figure 7.6)<br>For $n_p > 0$ (compression): $k_p = 1 - 0,3 n_p(1+n_p)$ but $k_p \le 1,0$<br>For $n_p \le 0$ (tension): $k_p = 1,0$ |

**Table 7.3: Design resistances of welded joints connecting gusset plates to CHS members**

| Case | Scheme | Design resistance |
|---|---|---|
| **Chord face failure** (1) | ![[images/en1993_1_8_sch73_r1.png]] | $N_{1,Rd} = k_p f_{y0} t_0^2(4 + 20\beta^2)/\gamma_{M5}$<br>$M_{ip,1,Rd} = 0$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Chord face failure** (2) | ![[images/en1993_1_8_sch73_r2.png]] | $N_{1,Rd} = \dfrac{5 k_p f_{y0} t_0^2}{1 - 0,81\beta}/\gamma_{M5}$<br>$M_{ip,1,Rd} = 0$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Chord face failure** (3) | ![[images/en1993_1_8_sch73_r3.png]] | $N_{1,Rd} = 5 k_p f_{y0} t_0^2(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}$<br>$M_{op,1,Rd} = 0$ |
| **Chord face failure** (4) | ![[images/en1993_1_8_sch73_r4.png]] | $N_{1,Rd} = 5 k_p f_{y0} t_0^2(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}$<br>$M_{op,1,Rd} = 0$ |
| **Punching shear failure** | | $\sigma_{max} t_1 = (N_{Ed}/A + M_{Ed}/W_{el})t_1 \le 2t_0(f_{y0}/\sqrt{3})/\gamma_{M5}$ |
| **Range of validity** | | In addition to the limits given in Table 7.1:<br>$\beta \ge 0,4$ and $\eta \le 4$<br>where $\beta = b_1/d_0$ and $\eta = h_1/d_0$ |
| **Factor $k_p$** | | For $n_p > 0$ (compression):<br>$k_p = 1 - 0,3 n_p(1+n_p)$ but $k_p \le 1,0$<br>For $n_p \le 0$ (tension): $k_p = 1,0$ |

**Table 7.4: Design resistances of welded joints connecting I, H or RHS sections to CHS members**

| Case | Scheme | Design resistance |
|---|---|---|
| **Chord face failure** (1) | ![[images/en1993_1_8_sch74_r1.png]] | $N_{1,Rd} = k_p f_{y0} t_0^2(4 + 20\beta^2)(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}/(1 + 0,25\eta)$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Chord face failure** (2) | ![[images/en1993_1_8_sch74_r2.png]] | $N_{1,Rd} = \dfrac{5 k_p f_{y0} t_0^2}{1 - 0,81\beta}(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}/(1 + 0,25\eta)$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Chord face failure** (3) | ![[images/en1993_1_8_sch74_r3.png]] | $N_{1,Rd} = k_p f_{y0} t_0^2(4 + 20\beta^2)(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Chord face failure** (4) | ![[images/en1993_1_8_sch74_r4.png]] | $N_{1,Rd} = \dfrac{5 k_p f_{y0} t_0^2}{1 - 0,81\beta}(1 + 0,25\eta)/\gamma_{M5}$<br>$M_{ip,1,Rd} = h_1 N_{1,Rd}$<br>$M_{op,1,Rd} = 0,5 b_1 N_{1,Rd}$ |
| **Punching shear failure** | | [AC2] I or H sections with $\eta > 2$ (for axial compression and out-of-plane bending) and RHS sections:<br>$\sigma_{max} t_1 = (N_{Ed,1}/A_1 + M_{Ed,1}/W_{el,1})t_1 \le t_0(f_{y0}/\sqrt{3})/\gamma_{M5}$<br>All other cases:<br>$\sigma_{max} t_1 = (N_{Ed,1}/A_1 + M_{Ed,1}/W_{el,1})t_1 \le 2t_0(f_{y0}/\sqrt{3})/\gamma_{M5}$<br>where $t_1$ is the flange or wall thickness of the transverse I-, H-, or RHS section [AC2] |
| **Range of validity** | | In addition to the limits given in Table 7.1:<br>$\beta \ge 0,4$ and $\eta \le 4$<br>where $\beta = b_1/d_0$ and $\eta = h_1/d_0$ |
| **Factor $k_p$** | | For $n_p > 0$ (compression):<br>$k_p = 1 - 0,3 n_p(1 + n_p)$ but $k_p \le 1,0$<br>For $n_p \le 0$ (tension): $k_p = 1,0$ |

(3) The design internal moment $M_{i,Ed}$ may be taken as the value at the point where the centreline of the brace member meets the face of the chord member.

(4) The design in-plane moment resistance and the design out-of-plane moment resistance $M_{i,Rd}$ should be obtained from Table 7.3, Table 7.4 or Table 7.5 as appropriate.

**Table 7.5: Design resistance moments of welded joints between CHS brace members and CHS chords**

| Case | Scheme | Design resistance |
|---|---|---|
| **Chord face failure — T, X and Y joints** | ![[images/en1993_1_8_sch75_r1.png]] | $M_{ip,1,Rd} = 4,85\dfrac{f_{y0} t_0^2 d_1}{\sin\theta_1}\sqrt{\gamma}\beta k_p/\gamma_{M5}$ |
| **Chord face failure — K, N, T, X and Y joints** | ![[images/en1993_1_8_sch75_r2.png]] | $M_{op,1,Rd} = \dfrac{f_{y0} t_0^2 d_1}{\sin\theta_1}\dfrac{2,7}{1 - 0,81\beta}k_p/\gamma_{M5}$ |
| **Punching shear failure — K and N gap joints and all T, X and Y joints** | | When $d_1 \le d_0 - 2t_0$:<br>$M_{ip,1,Rd} = \dfrac{f_{y0} t_0 d_1^2}{\sqrt{3}}\dfrac{1 + 3\sin\theta_1}{4\sin^2\theta_1}/\gamma_{M5}$<br>$M_{op,1,Rd} = \dfrac{f_{y0} t_0 d_1^2}{\sqrt{3}}\dfrac{3 + \sin\theta_1}{4\sin^2\theta_1}/\gamma_{M5}$ |
| **Factor $k_p$** | | For $n_p > 0$ (compression):<br>$k_p = 1 - 0,3 n_p(1+n_p)$ but $k_p \le 1,0$<br>For $n_p \le 0$ (tension): $k_p = 1,0$ |

(5) The special types of welded joints indicated in Table 7.6 should satisfy the appropriate design criteria specified for each type in that table.

**Table 7.6: Design criteria for special types of welded joints between CHS brace members and CHS chords**

| Type of joint | Design criteria |
|---|---|
| The forces may be either tension or compression but should act in the same direction for both members.<br>![[images/en1993_1_8_sch76_r1.png]] | $N_{1,Ed} \le N_{1,Rd}$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for an X joint from Table 7.2. |
| [AC2] Members 1 and 3 are here in compression and member 2 is here in tension.<br>![[images/en1993_1_8_sch76_r2.png]] | $N_{1,Ed}\sin\theta_1 + N_{3,Ed}\sin\theta_3 \le N_{1,Rd}\sin\theta_1$<br>$N_{2,Ed}\sin\theta_2 \le N_{1,Rd}\sin\theta_1$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for a K joint from Table 7.2 but with $\dfrac{d_1}{d_0}$ replaced by: $\dfrac{d_1 + d_2 + d_3}{3d_0}$ [AC2] |
| All bracing members should always be either compression or tension.<br>![[images/en1993_1_8_sch76_r3.png]] | $N_{1,Ed}\sin\theta_1 + N_{2,Ed}\sin\theta_2 \le N_{x,Rd}\sin\theta_x$<br>where $N_{x,Rd}$ is the value of $N_{x,Rd}$ for an X joint from Table 7.2, where $N_{x,Rd}\sin\theta_x$ is the larger of:<br>$\left\vert N_{1,Rd}\sin\theta_1 \right\vert$ and $\left\vert N_{2,Rd}\sin\theta_2 \right\vert$ |
| Member 1 is always in compression and member 2 is always in tension.<br>![[images/en1993_1_8_sch76_r4.png]] | $N_{1,Ed} \le N_{1,Rd}$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for a K joint from Table 7.2, provided that, in a gap-type joint, at section 1-1 the chord satisfies:<br>$\left[\dfrac{N_{0,Ed}}{N_{pl,0,Rd}}\right]^2 + \left[\dfrac{V_{0,Ed}}{V_{pl,0,Rd}}\right]^2 \le 1,0$ |

(6) Values of the factor $k_g$ which is used in Table 7.2 for K, N and KT joints are given in Figure 7.6. The factor $k_g$ is used to cover both gap type and overlap type joints by adopting $g$ for both the gap and the overlap and using negative values of $g$ to represent the overlap $q$ as defined in Figure 1.3(b).

![[images/en1993_1_8_fig76.png]]

*Figure 7.6: Values of the factor $k_g$ for use in Table 7.2*

### 7.4.3 Multiplanar joints

(1) In each relevant plane of a multiplanar joint, the design criteria given in 7.4.2 should be satisfied using the reduced design resistances obtained from 7.4.3(2).

(2) The design resistances for each relevant plane of a multiplanar joint should be determined by applying the appropriate reduction factor $\mu$ given in Table 7.7 to the resistance of the corresponding uniplanar joint calculated according to 7.4.2 by using the appropriate chord force for $k_p$ .

**Table 7.7: Reduction factors for multiplanar joints**

| Type of joint | Reduction factor $\mu$ |
|---|---|
| **TT joint** | **$60^\circ \le \varphi \le 90^\circ$** |
| [AC2] Member 1 may be either tension or compression.<br>![[images/en1993_1_8_sch77_tt.png]] [AC2] | $\mu = 1,0$ |
| **XX joint** | |
| Members 1 and 2 can be either in compression or tension. $N_{2,Ed}/N_{1,Ed}$ is negative if one member is in tension and one in compression.<br>[AC2] ![[images/en1993_1_8_sch77_xx.png]] [AC2] | $\mu = 1 + 0,33 N_{2,Ed}/N_{1,Ed}$<br>taking account of the sign of $N_{1,Ed}$ and $N_{2,Ed}$<br>where $\left\vert N_{2,Ed} \right\vert \le \left\vert N_{1,Ed} \right\vert$ |
| **KK joint** | **$60^\circ \le \varphi \le 90^\circ$** |
| [AC2] Member 1 is always in compression and member 2 is always in tension.<br>![[images/en1993_1_8_sch77_kk.png]] [AC2] | $\mu = 0,9$<br>provided that, in a gap-type joint, at section 1-1 the chord satisfies:<br>$\left[\dfrac{N_{0,Ed}}{N_{pl,0,Rd}}\right]^2 + \left[\dfrac{V_{0,Ed}}{V_{pl,0,Rd}}\right]^2 \le 1,0$ |

## 7.5 Welded joints between CHS or RHS brace members and RHS chord members

### 7.5.1 General

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.8, the design resistances of welded joints between hollow section brace members and rectangular or square hollow section chord members may be determined using 7.5.2 and 7.5.3.

(2) For joints within the range of validity given in Table 7.8, only the design criteria covered in the appropriate table need be considered. The design resistance of a connection should be taken as the minimum value for all applicable criteria.

(3) For joints outside the range of validity given in Table 7.8, [AC2] all the failure modes given in [AC2] 7.2.2 should be considered. In addition, the secondary moments in the joints caused by their rotational stiffness should be taken into account.

**Table 7.8: Range of validity for welded joints between CHS or RHS brace members and RHS chord members**

| Type of joint | $b_i/b_0$ or $d_i/b_0$ | Compression: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | Tension: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | $h_0/b_0$ and $h_i/b_i$ | $b_0/t_0$ and $h_0/t_0$ | Gap or overlap $b_i/b_j$ |
|---|---|---|---|---|---|---|
| T, Y or X | $b_i/b_0 \ge 0,25$ | $b_i/t_i \le 35$ and $h_i/t_i \le 35$<br>[AC2] Class 1 or 2 [AC2] | $b_i/t_i \le 35$ and $h_i/t_i \le 35$ | $\ge 0,5$ but $\le 2,0$ | $\le 35$ and<br>[AC2] Class 1 or 2 [AC2] | — |
| K gap / N gap | $b_i/b_0 \ge 0,35$ and $\ge 0,1 + 0,01\,b_0/t_0$ | $b_i/t_i \le 35$ and $h_i/t_i \le 35$<br>[AC2] Class 1 or 2 [AC2] | $b_i/t_i \le 35$ and $h_i/t_i \le 35$ | $\ge 0,5$ but $\le 2,0$ | $\le 35$ and<br>[AC2] Class 1 or 2 [AC2] | $g/b_0 \ge 0,5(1-\beta)$ but $\le 1,5(1-\beta)^{1)}$<br>and as a minimum $g \ge t_1 + t_2$ |
| K overlap / N overlap | $b_i/b_0 \ge 0,25$ | Class 1 | | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | [AC2] $25\% \le \lambda_{ov} \le \lambda_{ov,lim.}^{2)}$<br>$b_i/b_j \le 0,75$ [AC2] |
| Circular brace member | $d_i/b_0 \ge 0,4$ but $\le 0,8$ | Class 1 | $d_i/t_i \le 50$ | As above but with $d_i$ replacing $b_i$ and $d_j$ replacing $b_j$. | | |

$^{1)}$ If $g/b_0 > 1,5(1-\beta)$ and [AC2] $g > t_1 + t_2$ [AC2] treat the joint as two separate T or Y joints.

$^{2)}$ [AC2] $\lambda_{ov,lim.} = 60\%$ if the hidden seam is not welded and $80\%$ if the hidden seam is welded. If the overlap exceeds $\lambda_{ov,lim.}$ or if the braces are rectangular sections with $h_i < b_i$ and/or $h_j < b_j$, the connection between the braces and chord face has to be checked for shear. [AC2]

### 7.5.2 Uniplanar joints

#### 7.5.2.1 Unreinforced joints

(1) In brace member connections subject only to axial forces, the design internal axial force $N_{i,Ed}$ should not exceed the design axial resistance of the welded joint $N_{i,Rd}$ , determined from 7.5.2.1(2) or 7.5.2.1(4) as appropriate.

(2) For welded joints between square or circular hollow section brace members and square hollow section chord members only, where the geometry of the joints is within the range of validity given in Table 7.8 and also satisfies the additional conditions given in Table 7.9, the design axial resistances may be determined from the expressions given in Table 7.10.

(3) For joints within the range of validity of Table 7.9, the only design criteria that need be considered are chord face failure and brace failure with reduced effective width. The design axial resistance should be taken as the minimum value for these two criteria.

NOTE: The design axial resistances for joints of hollow section brace members to square hollow section chords given in Table 7.10 have been simplified by omitting design criteria that are never critical within the range of validity of Table 7.9.

(4) The design axial resistances of any unreinforced welded joint between CHS or RHS brace members and RHS chords, within the range of validity of Table 7.8, may be determined using the expressions given in [AC2] text deleted [AC2] Table 7.11, Table 7.12 or Table 7.13 as appropriate. For reinforced joints see 7.5.2.2.

**Table 7.9: Additional conditions for the use of Table 7.10**

| Type of brace | Type of joint | Joint parameter 1 | Joint parameter 2 |
|---|---|---|---|
| Square hollow section | T, Y or X | $b_i/b_0 \le 0,85$ | $b_0/t_0 \ge 10$ |
| Square hollow section | K gap or N gap | $0,6 \le \dfrac{b_1 + b_2}{2b_1} \le 1,3$ | $b_0/t_0 \ge 15$ |
| Circular hollow section | T, Y or X | | $b_0/t_0 \ge 10$ |
| Circular hollow section | K gap or N gap | $0,6 \le \dfrac{d_1 + d_2}{2d_1} \le 1,3$ | $b_0/t_0 \ge 15$ |

**Table 7.10: Design axial resistances of welded joints between square or circular hollow section brace members and square hollow section chord members**

| Type of joint | Scheme | Design resistance $[i = 1 \text{ or } 2, j = \text{overlapped brace}]$ |
|---|---|---|
| **T, Y and X joints** | ![[images/en1993_1_8_sch710_r1.png]] | **Chord face failure** $\beta \le 0,85$<br>$N_{1,Rd} = \dfrac{k_n f_{y0} t_0^2}{(1-\beta)\sin\theta_1}\left(\dfrac{2\beta}{\sin\theta_i} + 4\sqrt{1-\beta}\right)/\gamma_{M5}$ |
| **K and N gap joints** | ![[images/en1993_1_8_sch710_r2.png]] | **Chord face failure** $\beta \le 1,0$<br>$N_{i,Rd} = \dfrac{8,9\gamma^{0,5} k_n f_{y0} t_0^2}{\sin\theta_i}\left(\dfrac{b_1 + b_2}{2b_0}\right)/\gamma_{M5}$ |
| **K and N overlap joints** $^{*)}$<br>Member i or member j may be either tension or compression but one should be tension and the other compression. | ![[images/en1993_1_8_sch710_r3.png]] | **Brace failure** $25\% \le \lambda_{ov} < 50\%$<br>[AC2] $N_{i,Rd} = f_{yi} t_i\left(b_{eff} + b_{e,ov} + 2h_i\dfrac{\lambda_{ov}}{50} - 4t_i\right)/\gamma_{M5}$ [AC2]<br>**Brace failure** $50\% \le \lambda_{ov} < 80\%$<br>$N_{i,Rd} = f_{yi} t_i\left(b_{eff} + b_{e,ov} + 2h_i - 4t_i\right)/\gamma_{M5}$<br>**Brace failure** $\lambda_{ov} \ge 80\%$<br>$N_{i,Rd} = f_{yi} t_i\left(b_i + b_{e,ov} + 2h_i - 4t_i\right)/\gamma_{M5}$ |
| **Parameters $b_{eff}$, $b_{e,ov}$ and $k_n$** | | $b_{eff} = \dfrac{10}{b_0/t_0}\dfrac{f_{y0} t_0}{f_{yi} t_i}b_i$ &nbsp; but $b_{eff} \le b_i$<br>$b_{e,ov} = \dfrac{10}{b_j/t_j}\dfrac{f_{yj} t_j}{f_{yi} t_i}b_i$ &nbsp; but $b_{e,ov} \le b_i$<br>For $n > 0$ (compression): $k_n = 1,3 - \dfrac{0,4n}{\beta}$ &nbsp; but $k_n \le 1,0$<br>For $n \le 0$ (tension): $k_n = 1,0$ |

For circular braces, multiply the above resistances by $\pi/4$, replace $b_1$ and $h_1$ by $d_1$ and replace $b_2$ and $h_2$ by $d_2$.

$^{*)}$ Only the overlapping brace member $i$ need be checked. The brace member efficiency (i.e. the design resistance of the joint divided by the design plastic resistance of the brace member) of the overlapped brace member $j$ should be taken as equal to that of the overlapping brace member.

[AC2] See also Table 7.8. [AC2]

**Table 7.11: Design axial resistances of welded T, X and Y joints between RHS or CHS braces and RHS chords**

| Type of joint | Design resistance |
|---|---|
| ![[images/en1993_1_8_sch711.png]] | **Chord face failure** $\beta \le 0,85$<br>$N_{1,Rd} = \dfrac{k_n f_{y0} t_0^2}{(1-\beta)\sin\theta_1}\left(\dfrac{2\eta}{\sin\theta_1} + 4\sqrt{1-\beta}\right)/\gamma_{M5}$<br>**Chord side wall buckling** $^{1)}$ &nbsp; $\beta = 1,0$ $^{2)}$<br>$N_{1,Rd} = \dfrac{k_n f_b t_0}{\sin\theta_1}\left(\dfrac{2h_1}{\sin\theta_1} + 10t_0\right)/\gamma_{M5}$<br>**Brace failure** $\beta \ge 0,85$<br>$N_{1,Rd} = f_{y1} t_1(2h_1 - 4t_1 + 2b_{eff})/\gamma_{M5}$<br>**Punching shear** $0,85 \le \beta \le (1 - 1/\gamma)$<br>$N_{1,Rd} = \dfrac{f_{y0} t_0}{\sqrt{3}\sin\theta_1}\left(\dfrac{2h_1}{\sin\theta_1} + 2b_{e,p}\right)/\gamma_{M5}$ |

$^{1)}$ For X joints with $\cos\theta_1 > h_1/h_0$ use the smaller of this value and the design shear resistance of the chord side walls given for K and N gap joints in Table 7.12.

$^{2)}$ For $0,85 \le \beta \le 1,0$ use linear interpolation between the value for chord face failure at $\beta = 0,85$ and the governing value for chord side wall failure at $\beta = 1,0$ (side wall buckling or chord shear).

For circular braces, multiply the above resistances by $\pi/4$, replace $b_1$ and $h_1$ by $d_1$ and replace $b_2$ and $h_2$ by $d_2$.

**For tension:** $f_b = f_{y0}$

**For compression:**

$f_b = \chi f_{y0}$ &nbsp; (T and Y joints)

$f_b = 0,8\chi f_{y0}\sin\theta_1$ &nbsp; (X joints)

where $\chi$ is the reduction factor for flexural buckling obtained from EN 1993-1-1 using the relevant buckling curve and a normalized slenderness $\bar{\lambda}$ determined from:

$\bar{\lambda} = 3,46\dfrac{\left(\dfrac{h_0}{t_0} - 2\right)\sqrt{\dfrac{1}{\sin\theta_1}}}{\pi\sqrt{\dfrac{E}{f_{y0}}}}$

$b_{eff} = \dfrac{10}{b_0/t_0}\dfrac{f_{y0} t_0}{f_{y1} t_1}b_1$ &nbsp; but $b_{eff} \le b_1$

$b_{e,p} = \dfrac{10}{b_0/t_0}b_1$ &nbsp; but $b_{e,p} \le b_1$

For $n > 0$ (compression): $k_n = 1,3 - \dfrac{0,4n}{\beta}$ &nbsp; but $k_n \le 1,0$

For $n \le 0$ (tension): $k_n = 1,0$

**Table 7.12: Design axial resistances of welded K and N joints between RHS or CHS braces and RHS chords**

| Type of joint | Design resistance $[i = 1 \text{ or } 2]$ |
|---|---|
| **K and N gap joints**<br>![[images/en1993_1_8_sch712.png]] | **Chord face failure**<br>$N_{i,Rd} = \dfrac{8,9 k_n f_{y0} t_0^2 \sqrt{\gamma}}{\sin\theta_i}\left(\dfrac{b_1 + b_2 + h_1 + h_2}{4b_0}\right)/\gamma_{M5}$<br>**Chord shear**<br>$N_{i,Rd} = \dfrac{f_{y0} A_v}{\sqrt{3}\sin\theta_i}/\gamma_{M5}$<br>$N_{0,Rd} = \left[(A_0 - A_v)f_{y0} + A_v f_{y0}\sqrt{1-(V_{Ed}/V_{pl,Rd})^2}\right]/\gamma_{M5}$<br>**Brace failure**<br>$N_{i,Rd} = f_{yi} t_i(2h_i - 4t_i + b_i + b_{eff})/\gamma_{M5}$<br>**Punching shear** $\beta \le (1 - 1/\gamma)$<br>$N_{i,Rd} = \dfrac{f_{y0} t_0}{\sqrt{3}\sin\theta_i}\left(\dfrac{2h_i}{\sin\theta_i} + b_i + b_{e,p}\right)/\gamma_{M5}$ |
| **K and N overlap joints** | As in Table 7.10. |

For circular braces, multiply the above resistances by $\pi/4$, replace $b_1$ and $h_1$ by $d_1$ and replace $b_2$ and [AC2] $h_2$ by $d_2$, except for chord shear. [AC2]

$A_v = (2h_0 + \alpha b_0)t_0$

For a square or rectangular brace member:

$\alpha = \sqrt{\dfrac{1}{1 + \dfrac{4g^2}{3t_0^2}}}$

where $g$ is the gap, see Figure 1.3(a).

[AC2] For circular brace members: $\alpha = 0$ [AC2]

$b_{eff} = \dfrac{10}{b_0/t_0}\dfrac{f_{y0} t_0}{f_{yi} t_i}b_i$ &nbsp; but $b_{eff} \le b_i$

[AC2] $b_{e,p} = \dfrac{10}{b_0/t_0}b_i$ [AC2] &nbsp; but $b_{e,p} \le b_i$

For $n > 0$ (compression): $k_n = 1,3 - \dfrac{0,4n}{\beta}$ &nbsp; but $k_n \le 1,0$

For $n \le 0$ (tension): $k_n = 1,0$

**Table 7.13: Design resistances of welded joints connecting gusset plates or I or H sections to RHS members**

| Case | Scheme | Design resistance |
|---|---|---|
| **Transverse plate** | ![[images/en1993_1_8_sch713_trans.png]] | **Chord face failure** $\beta \le 0,85$ [AC2]<br>[AC2] $N_{1,Rd} = k_n f_{y0} t_0^2\dfrac{2 + 2,8\beta}{\sqrt{1 - 0,9\beta}}/\gamma_{M5}$ $^{*)}$ [AC2]<br>**Chord side wall crushing** &nbsp; when $b_1 \ge b_0 - 2t_0$<br>[AC2] $N_{1,Rd} = k_n f_{y0} t_0(2t_1 + 10t_0)/\gamma_{M5}$ [AC2]<br>**Punching shear** &nbsp; when $b_1 \le b_0 - 2t_0$<br>$N_{1,Rd} = \dfrac{f_{y0} t_0}{\sqrt{3}}(2t_1 + 2b_{e,p})/\gamma_{M5}$ |
| **Longitudinal plate** | ![[images/en1993_1_8_sch713_long.png]]<br>$t_1/b_0 \le 0,2$ | **Chord face failure**<br>[AC2] $N_{1,Rd} = k_m f_{y0} t_0^2\left(2h_1/b_0 + 4\sqrt{1 - t_1/b_0}\right)/\gamma_{M5}$ [AC2] |
| **I or H section** | ![[images/en1993_1_8_sch713_ih.png]] | As a conservative approximation, if $\eta \ge 2\sqrt{1-\beta}$, $N_{1,Rd}$ for an I or H section may be assumed to be equal to the design resistance of two transverse plates of similar dimensions to the flanges of the I or H section, determined as specified above.<br>If $\eta < 2\sqrt{1-\beta}$, a linear interpolation between one and two plates should be made.<br>$M_{ip,1,Rd} = N_{1,Rd}(h_1 - t_1)$<br>[AC2] $N_{1,Rd}$ is the capacity of one flange; $\beta$ is the ratio of the width of the flange of the I or H brace section and the width of the RHS chord. [AC2] |
| **Range of validity** | | In addition to the limits given in Table 7.8:<br>$0,5 \le \beta \le 1,0$<br>$b_0/t_0 \le 30$ |
| **Parameters $b_{eff}$, $b_{e,p}$ and $k_m$** | | $b_{eff} = \dfrac{10}{b_0/t_0}\dfrac{f_{y0} t_0}{f_{y1} t_1}b_1$ &nbsp; but $b_{eff} \le b_1$<br>$b_{e,p} = \dfrac{10}{b_0/t_0}b_1$ &nbsp; but $b_{e,p} \le b_1$<br>For $n > 0$ (compression): $k_m = 1,3(1-n)$ &nbsp; but $k_m \le 1,0$<br>For $n \le 0$ (tension): $k_m = 1,0$ |

$^{*)}$ Fillet welded connections should be designed in accordance with 4.10.

(5) Brace member connections subjected to combined bending and axial force should satisfy the following requirement:

$$\frac{N_{i,Ed}}{N_{i,Rd}} + \frac{M_{ip,i,Ed}}{M_{ip,i,Rd}} + \frac{M_{op,i,Ed}}{M_{op,i,Rd}} \le 1,0 \tag{7.4}$$

where:

$M_{ip,i,Rd}$ is the design in-plane moment resistance
$M_{ip,i,Ed}$ is the design in-plane internal moment
$M_{op,i,Rd}$ is the design out-of-plane moment resistance
$M_{op,i,Ed}$ is the design out-of-plane internal moment

(6) The design internal moment $M_{i,Ed}$ may be taken as the value at the point where the centreline of the brace member meets the face of the chord member.

(7) For unreinforced joints, the design in-plane moment resistance and design out-of-plane moment resistance $M_{i,Rd}$ should be obtained from Table 7.13 or Table 7.14 as appropriate. For reinforced joints see 7.5.2.2.

(8) The special types of welded joints indicated in Table 7.15 and Table 7.16 should satisfy the appropriate design criteria specified for each type in that table.

**Table 7.14: Design resistance moments of welded joints between RHS brace members and RHS chords**

| Case | Scheme and design resistance |
|---|---|
| **In-plane moments ($\theta = 90^\circ$)** | ![[images/en1993_1_8_sch714_inplane.png]]<br>**Chord face failure** $\beta \le 0,85$<br>$M_{ip,1,Rd} = k_n f_{y0} t_0^2 h_1\left(\dfrac{1}{2\eta} + \dfrac{2}{\sqrt{1-\beta}} + \dfrac{\eta}{1-\beta}\right)/\gamma_{M5}$<br>**Chord side wall crushing** [AC2] $0,85 < \beta \le 1,0$ [AC2]<br>$M_{ip,1,Rd} = 0,5 f_{yk} t_0(h_1 + 5t_0)^2/\gamma_{M5}$<br>$f_{yk} = f_{y0}$ for T joints<br>$f_{yk} = 0,8 f_{y0}$ for X joints<br>**Brace failure** [AC2] $0,85 < \beta \le 1,0$ [AC2]<br>[AC2] $M_{ip,1,Rd} = f_{y1}\left(W_{pl,1} - (1 - b_{eff}/b_1)b_1(h_1 - t_1)t_1\right)/\gamma_{M5}$ [AC2] |
| **Out-of-plane moments ($\theta = 90^\circ$)** | ![[images/en1993_1_8_sch714_outplane.png]]<br>**Chord face failure** $\beta \le 0,85$<br>$M_{op,1,Rd} = k_n f_{y0} t_0^2\left(\dfrac{h_1(1+\beta)}{2(1-\beta)} + \sqrt{\dfrac{2b_0 b_1(1+\beta)}{1-\beta}}\right)/\gamma_{M5}$<br>**Chord side wall crushing** [AC2] $0,85 < \beta \le 1,0$ [AC2]<br>$M_{op,1,Rd} = f_{yk} t_0(b_0 - t_0)(h_1 + 5t_0)/\gamma_{M5}$<br>$f_{yk} = f_{y0}$ for T joints<br>$f_{yk} = 0,8 f_{y0}$ for X joints<br>**Chord distortional failure (T joints only)** $^{*)$<br>$M_{op,1,Rd} = 2 f_{y0} t_0\left(h_1 t_0 + \sqrt{b_0 h_0 t_0(b_0 + h_0)}\right)/\gamma_{M5}$<br>**Brace failure** [AC2] $0,85 < \beta \le 1,0$ [AC2]<br>$M_{op,1,Rd} = f_{y1}\left(W_{pl,1} - 0,5(1 - b_{eff}/b_1)^2 b_1^2 t_1\right)/\gamma_{M5}$ |
| **Parameters $b_{eff}$ and $k_n$** | $b_{eff} = \dfrac{10}{b_0/t_0}\dfrac{f_{y0} t_0}{f_{y1} t_1}b_1$ &nbsp; but $b_{eff} \le b_1$<br>For $n > 0$ (compression): $k_n = 1,3 - \dfrac{0,4n}{\beta}$ &nbsp; but $k_n \le 1,0$<br>For $n \le 0$ (tension): $k_n = 1,0$ |

$^{*)}$ This criterion does not apply where chord distortional failure is prevented by other means.

**Table 7.15: Design criteria for special types of welded joints between RHS brace members and RHS chords**

| Type of joint | Design criteria |
|---|---|
| The members may be in either tension or compression and should act as in the same direction for both members.<br>![[images/en1993_1_8_sch715_r1.png]] | $N_{1,Ed} \le N_{1,Rd}$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for an X joint from Table 7.11. |
| The member 1 is always in compression and member 2 is always in tension.<br>![[images/en1993_1_8_sch715_r2.png]] | $N_{1,Ed}\sin\theta_1 + N_{3,Ed}\sin\theta_3 \le N_{1,Rd}\sin\theta_1$<br>$N_{2,Ed}\sin\theta_2 \le N_{1,Rd}\sin\theta_1$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for a K joint from Table 7.12, but with $\dfrac{b_1+b_2+h_1+h_2}{4b_0}$ replaced by: $\dfrac{b_1+b_2+b_3+h_1+h_2+h_3}{6b_0}$ |
| All bracing members should be either compression or tension.<br>![[images/en1993_1_8_sch715_r3.png]] | $N_{1,Ed}\sin\theta_1 + N_{2,Ed}\sin\theta_2 \le N_{x,Rd}\sin\theta_x$<br>where $N_{x,Rd}$ is the value of $N_{x,Rd}$ for an X joint from Table 7.11, and $N_{x,Rd}\sin\theta_x$ is the larger of:<br>$\left\vert N_{1,Rd}\sin\theta_1 \right\vert$ and $\left\vert N_{2,Rd}\sin\theta_2 \right\vert$ |
| Member 1 is always in compression and member 2 is always in tension.<br>![[images/en1993_1_8_sch715_r4.png]] | $N_{1,Ed} \le N_{1,Rd}$<br>where $N_{1,Rd}$ is the value of $N_{1,Rd}$ for a K joint from Table 7.12, provided that, in a gap-type joint, at section 1-1 the chord satisfies:<br>$\left[\dfrac{N_{0,Ed}}{N_{pl,0,Rd}}\right]^2 + \left[\dfrac{V_{0,Ed}}{V_{pl,0,Rd}}\right]^2 \le 1,0$ |

**Table 7.16: Design criteria for welded knee joints and cranked-chord joints in RHS members**

| Type of joint | Scheme | Criteria |
|---|---|---|
| **Welded knee joints** | ![[images/en1993_1_8_sch716_r1.png]] | The cross-section should be Class 1 for pure bending, see EN 1993-1-1.<br>$N_{Ed} \le 0,2 N_{pl,Rd}$<br>and $\dfrac{N_{Ed}}{N_{pl,Rd}} + \dfrac{M_{Ed}}{M_{pl,Rd}} \le \kappa$<br>If $\theta \le 90^\circ$: $\kappa = \dfrac{3\sqrt{b_0/h_0}}{[b_0/t_0]^{0,8}} + \dfrac{1}{1 + 2b_0/h_0}$<br>If $90^\circ < \theta \le 180^\circ$: $\kappa = 1 - (\sqrt{2}\cos(\theta/2))(1 - \kappa_{90})$<br>where $\kappa_{90}$ is the value of $\kappa$ for $\theta = 90^\circ$. |
| **Welded knee joints** | ![[images/en1993_1_8_sch716_r2.png]] | $t_p \ge 1,5t$ and $\ge 10$ mm<br>$\dfrac{N_{Ed}}{N_{pl,Rd}} + \dfrac{M_{Ed}}{M_{pl,Rd}} \le 1,0$ |
| **Cranked-chord** | ![[images/en1993_1_8_sch716_r3.png]] | $N_{i,Ed} \le N_{i,Rd}$<br>where $N_{i,Rd}$ is the value of $N_{i,Rd}$ for a K or N overlap joint from Table 7.12. |

#### 7.5.2.2 Reinforced joints

(1) Various types of joint reinforcement may be used. The appropriate type depends upon the failure mode that, in the absence of reinforcement, governs the design resistance of the joint.

(2) Flange reinforcing plates may be used to increase the resistance of the joint to chord face failure, punching shear failure or brace failure with reduced effective width.

(3) A pair of side plates may be used to reinforce a joint against chord side wall failure or chord shear failure.

(4) In order to avoid partial overlapping of brace members in a K or N joint, the brace members may be welded to a vertical stiffener.

(5) Any combinations of these types of joint reinforcement may also be used.

(6) The grade of steel used for the reinforcement should not be lower than that of the chord member.

(7) The design resistances of reinforced joints should be determined using Table 7.17 and Table 7.18.

**Table 7.17: Design resistances of reinforced welded T, Y and X joints between RHS or CHS brace members and RHS chords**

| Type of joint | Scheme | Design resistance |
|---|---|---|
| [AC2] **Reinforced with flange plates to avoid chord face failure, brace failure or punching shear.**<br>**Tension loading** — $\beta_p \le 0,85$ | ![[images/en1993_1_8_sch717_r1.png]] | $l_p \ge \dfrac{h_1}{\sin\theta_1} + \sqrt{b_p(b_p - b_1)}$<br>and<br>$b_p \ge b_0 - 2t_0$<br>$t_p \ge 2t_1$<br>$N_{1,Rd} = \dfrac{f_{yp} t_p^2}{(1 - b_1/b_p)\sin\theta_1}\cdots\left(\dfrac{2h_1/b_p}{\sin\theta_1} + 4\sqrt{1 - b_1/b_p}\right)/\gamma_{M5}$ |
| **Compression loading** — $\beta_p \le 0,85$ | ![[images/en1993_1_8_sch717_r2.png]] | $l_p \ge \dfrac{h_1}{\sin\theta_1} + \sqrt{b_p(b_p - b_1)}$<br>and<br>$b_p \ge b_0 - 2t_0$<br>$t_p \ge 2t_1$<br>Take $N_{1,Rd}$ as the value of $N_{1,Rd}$ for a T, X or Y joint from Table 7.11, but with $k_n = 1,0$ and $t_0$ replaced by $t_p$ for chord face failure, brace failure and punching shear only. |
| **Reinforced with side plates to avoid chord side wall buckling or chord side wall shear.** | ![[images/en1993_1_8_sch717_r3.png]] | $l_p \ge 1,5h_1/\sin\theta_1$<br>$t_p \ge 2t_1$<br>Take $N_{1,Rd}$ as the value of $N_{1,Rd}$ for a T, X or Y joint from Table 7.11, but with $t_0$ replaced by $(t_0 + t_p)$ for chord side wall buckling failure and chord side wall shear failure only. [AC2] |

**Table 7.18: Design resistances of reinforced welded K and N joints between RHS or CHS brace members and RHS chords**

| Type of joint | Scheme | Design resistance $[j = 1 \text{ or } 2]$ |
|---|---|---|
| **Reinforced with flange plates to avoid chord face failure, brace failure or punching shear.** | ![[images/en1993_1_8_sch718_r1.png]] | $l_p \ge 1,5\left(\dfrac{h_1}{\sin\theta_1} + g + \dfrac{h_2}{\sin\theta_2}\right)$<br>$b_p \ge b_0 - 2t_0$<br>$t_p \ge 2t_1$ and $2t_2$<br>Take $N_{i,Rd}$ as the value of $N_{i,Rd}$ for a K or N joint from Table 7.12, but with $t_0$ replaced by $t_p$ for chord face failure, brace failure and punching shear only. |
| **Reinforced with a pair of side plates to avoid chord shear failure.** | ![[images/en1993_1_8_sch718_r2.png]] | $l_p \ge 1,5\left(\dfrac{h_1}{\sin\theta_1} + g + \dfrac{h_2}{\sin\theta_2}\right)$<br>Take $N_{i,Rd}$ as the value of $N_{i,Rd}$ for a K or N joint from Table 7.12, but with $t_0$ replaced by $(t_0 + t_p)$ for chord shear failure only. |
| **Reinforced by a division plate between the brace members because of insufficient overlap.** | ![[images/en1993_1_8_sch718_r3.png]] | $t_p \ge 2t_1$ and $2t_2$<br>Take $N_{i,Rd}$ as the value of $N_{i,Rd}$ for a K or N overlap joint from Table 7.12 with $\lambda_{ov} < 80\%$, but with $b_j$, $t_j$ and $f_{yj}$ replaced by $b_p$, $t_p$ and $f_{yp}$ in the expression for $b_{e,ov}$ given in Table 7.10. |

### 7.5.3 Multiplanar joints

(1) In each relevant plane of a multiplanar joint, the design criteria given in 7.5.2 should be satisfied using the reduced design resistances obtained from 7.5.3(2).

(2) The design resistances for each relevant plane of a multiplanar joint should be determined by applying the appropriate reduction factor $\mu$ given in Table 7.19 to the resistance of the corresponding uniplanar joint calculated according to 7.5.2 with the appropriate chord load in the multiplanar situation.

**Table 7.19: Reduction factors for multiplanar joints**

| Type of joint | Reduction factor $\mu$ |
|---|---|
| **TT joint** | **$60^\circ \le \varphi \le 90^\circ$** |
| [AC2] Member 1 may be either tension or compression.<br>![[images/en1993_1_8_sch719_tt.png]] [AC2] | $\mu = 0,9$ |
| **XX joint** | |
| Members 1 and 2 can be either in compression or tension. $N_{2,Ed}/N_{1,Ed}$ is negative if one member is in tension and one in compression.<br>[AC2] ![[images/en1993_1_8_sch719_xx.png]] [AC2] | $\mu = 0,9(1 + 0,33 N_{2,Ed}/N_{1,Ed})$<br>taking account of the sign of $N_{1,Ed}$ and $N_{2,Ed}$<br>where $\left\vert N_{2,Ed} \right\vert \le \left\vert N_{1,Ed} \right\vert$ |
| **KK joint** | **$60^\circ \le \varphi \le 90^\circ$** |
| [AC2] ![[images/en1993_1_8_sch719_kk.png]] [AC2] | $\mu = 0,9$<br>provided that, in a gap-type joint, at section 1-1 the chord satisfies:<br>$\left[\dfrac{N_{0,Ed}}{N_{pl,0,Rd}}\right]^2 + \left[\dfrac{V_{0,Ed}}{V_{pl,0,Rd}}\right]^2 \le 1,0$ |

## 7.6 Welded joints between CHS or RHS brace members and I or H section chords

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.20, the design resistances of the joints should be determined using the expressions given in Table 7.21 or Table 7.22 as appropriate.

**Table 7.20: Range of validity for welded joints between CHS or RHS brace members and I or H section chord members**

| Type of joint | $d_w/t_w$ | Compression: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | Tension: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | $h_i/b_i$ | $b_0/t_f$ | $b_i/b_j$ |
|---|---|---|---|---|---|---|
| X | Class 1 and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | – |
| T or Y | [AC2] Class 1 or 2 [AC2] and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | 1,0 | [AC2] Class 1 or 2 [AC2] | – |
| K gap | [AC2] Class 1 or 2 [AC2] and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | 1,0 | [AC2] Class 1 or 2 [AC2] | – |
| N gap | [AC2] Class 1 or 2 [AC2] and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | 1,0 | [AC2] Class 1 or 2 [AC2] | – |
| K overlap | [AC2] Class 1 or 2 [AC2] and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | $\ge 0,75$<br>[AC2] $25\% \le \lambda_{ov} \le \lambda_{ov,lim.}^{1)}$ [AC2] |
| N overlap | [AC2] Class 1 or 2 [AC2] and $d_w \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | $\ge 0,75$<br>[AC2] $25\% \le \lambda_{ov} \le \lambda_{ov,lim.}^{1)}$ [AC2] |

[AC2] $^{1)}$ $\lambda_{ov,lim.} = 60\%$ if the hidden seam is not welded and $80\%$ if the hidden seam is welded. If the overlap exceeds $\lambda_{ov,lim.}$ or if the braces are rectangular sections with $h_i < b_i$ and/or $h_j < b_j$, the connection between the braces and chord face has to be checked for shear. [AC2]

(2) For joints within the range of validity given in Table 7.20, only [AC2] the failure modes covered in [AC2] the appropriate table need be considered. The design resistance of a connection should be taken as the minimum value for all applicable criteria.

(3) For joints outside the range of validity given in Table 7.20, [AC2] all the failure modes given in [AC2] 7.2.2 should be considered. In addition, the secondary moments in the joints caused by their rotational stiffness should be taken into account.

(4) In brace member connections subjected only to axial forces, the design axial force $N_{i,Ed}$ should not exceed the design axial resistance of the welded joint $N_{i,Rd}$ , determined from Table 7.21.

(5) Brace member connections subject to combined bending and axial force should satisfy:

$$\frac{N_{i,Ed}}{N_{i,Rd}} + \frac{M_{ip,i,Ed}}{M_{ip,i,Rd}} \le 1,0 \tag{7.5}$$

where:

$M_{ip,i,Rd}$ is the design in-plane moment resistance;
$M_{ip,i,Ed}$ is the design in-plane internal moment.

**Table 7.21: Design resistances of welded joints between RHS or CHS brace members and I or H section chords**

| Type of joint | Scheme | Design resistance $[i = 1 \text{ or } 2, j = \text{overlapped brace}]$ |
|---|---|---|
| **T, Y and X joints** | ![[images/en1993_1_8_sch721_r1.png]] | **Chord web yielding**<br>$N_{1,Rd} = \dfrac{f_{y0} t_w b_w}{\sin\theta_1}/\gamma_{M5}$<br>**Brace failure**<br>$N_{1,Rd} = 2 f_{y1} t_1 p_{eff}/\gamma_{M5}$ |
| **K and N gap joints** &nbsp; $[i = 1 \text{ or } 2]$ | ![[images/en1993_1_8_sch721_r2.png]] | [AC2] **Chord web yielding** [AC2]<br>[AC2] $N_{i,Rd} = \dfrac{f_{y0} t_w b_w}{\sin\theta_i}/\gamma_{M5}$ [AC2]<br>**Brace failure**<br>$N_{i,Rd} = 2 f_{yi} t_i p_{eff}/\gamma_{M5}$<br>**Chord shear**<br>$N_{i,Rd} = \dfrac{f_{y0} A_v}{\sqrt{3}\sin\theta_i}/\gamma_{M5}$<br>$N_{0,Rd} = \left[(A_0 - A_v)f_{y0} + A_v f_{y0}\sqrt{1-(V_{Ed}/V_{pl,Rd})^2}\right]/\gamma_{M5}$<br>Brace failure need not be checked if:<br>$g/t_i \le 20 - 28\beta$ ; $\beta \le 1,0 - 0,03\gamma$<br>where $\gamma = b_0/2t_f$<br>and for CHS: $0,75 \le d_1/d_2 \le 1,33$<br>or for RHS: $0,75 \le b_1/b_2 \le 1,33$ |
| **K and N overlap joints** $^{*)}$ &nbsp; $[i = 1 \text{ or } 2]$<br>Members $i$ and $j$ may be either tension or compression. | ![[images/en1993_1_8_sch721_r3.png]] | **Brace failure** $25\% \le \lambda_{ov} < 50\%$<br>[AC2] $N_{i,Rd} = f_{yi} t_i\left(p_{eff} + b_{e,ov} + 2h_i\dfrac{\lambda_{ov}}{50} - 4t_i\right)/\gamma_{M5}$ [AC2]<br>**Brace failure** $50\% \le \lambda_{ov} < 80\%$<br>[AC2] $N_{i,Rd} = f_{yi} t_i(p_{eff} + b_{e,ov} + 2h_i - 4t_i)/\gamma_{M5}$ [AC2]<br>**Brace failure** $\lambda_{ov} \ge 80\%$<br>$N_{i,Rd} = f_{yi} t_i(b_i + b_{e,ov} + 2h_i - 4t_i)/\gamma_{M5}$ |
| **Parameters** | | $A_v = A_0 - (2-\alpha)b_0 t_f + (t_w + 2r)t_f$<br>For RHS brace: [AC2] $\alpha = \sqrt{\dfrac{1}{1 + 4g^2/(3t_f^2)}}$ [AC2]<br>For CHS brace: $\alpha = 0$<br>[AC2] $p_{eff} = t_w + 2r + 7t_f f_{y0}/f_{yi}$ [AC2]<br>but for T, Y, X joints and K and N gap joints: $p_{eff} \le b_1 + h_1 - 2t_i$<br>but for K and N overlap joints: $p_{eff} \le b_i$ [AC2]<br>$b_{e,ov} = \dfrac{10}{b_j/t_j}\dfrac{f_{yj} t_j}{f_{yi} t_i}b_i$ &nbsp; but $b_{e,ov} \le b_i$<br>$b_w = \dfrac{h_i}{\sin\theta_i} + 5(t_f + r)$ &nbsp; but $b_w \le 2t_i + 10(t_f + r)$ |

For CHS braces multiply the above resistances for brace failure by $\pi/4$ and replace both $b_1$ and $h_1$ by $d_1$ and both $b_2$ and [AC2] $h_2$ by $d_2$, except for chord shear. [AC2]

$^{*)}$ Only the overlapping brace member $i$ need be checked. The efficiency (i.e. the design resistance of the joint divided by the design plastic resistance of the brace member) of the overlapped brace member $j$ should be taken as equal to that of the overlapping brace member. [AC2] See also Table 7.20. [AC2]

(6) The design internal moment $M_{i,Ed}$ may be taken as the value at the point where the centreline of the brace member meets the face of the chord member.

(7) The design in-plane moment resistance $M_{ip,1,Rd}$ should be obtained from Table 7.22.

(8) If stiffeners in the chord (see Figure 7.7) are used, then the [AC2] design brace failure resistance [AC2] $N_{i,Rd}$ for T-, X-, Y-, K-gap and N-gap joints (Table 7.22) is determined as follows:

$$N_{i,Rd} = 2\,f_{yi}\,t_i\,(b_{eff} + b_{eff,s}) / \gamma_{M5} \tag{7.6}$$

where:

$$b_{eff} = t_w + 2r + 7\,t_f\,f_{y0}/f_{yi} \quad \text{but} \quad \le b_i + h_i - 2t_i$$

$$b_{eff,s} = t_s + 2a + 7\,t_f\,f_{y0}/f_{yi} \quad \text{but} \quad \le b_i + h_i - 2t_i$$

$$b_{eff} + b_{eff,s} \le b_i + h_i - 2t_i$$

where:

$a$ is stiffener weld throat thickness, '2a' becomes 'a' if single sided fillet welds are used;
$s$ refers to the stiffener.

(9) The stiffeners should be at least as thick as the I-section web.

**Table 7.22: Design moment resistances of welded joints between rectangular hollow section brace members and I or H section chords**

| Type of joint | Design resistance $[i = 1 \text{ or } 2, j = \text{overlapped brace}]$ |
|---|---|
| **T and Y joints**<br>![[images/en1993_1_8_sch722.png]] | **Chord web yielding**<br>[AC2] $M_{ip,1,Rd} = 0,5 f_{y0} t_w b_w(h_1 - t_1)/\gamma_{M5}$ [AC2]<br>**Brace failure**<br>[AC2] $M_{ip,1,Rd} = f_{y1} t_1 p_{eff} h_z/\gamma_{M5}$ [AC2]<br>[AC2] **Parameters $p_{eff}$ and $b_w$** [AC2]<br>[AC2] $p_{eff} = t_w + 2r + 7t_f f_{y0}/f_{y1}$ &nbsp; but $p_{eff} \le b_1 + h_1 - 2t_1$ [AC2]<br>$b_w = \dfrac{h_1}{\sin\theta_1} + 5(t_f + r)$ &nbsp; but $b_w \le 2t_1 + 10(t_f + r)$ |

## 7.7 Welded joints between CHS or RHS brace members and channel section chord members

![[images/en1993_1_8_fig77.png]]

*Figure 7.7: Stiffeners for I-section chords*

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.23, the design resistances of welded joints between hollow section brace members and channel section chord members may be determined using Table 7.24.

(2) The secondary moments in the joints caused by their bending stiffness should be taken into account.

(3) In a gap type joint, the design axial resistance of the chord cross-section $N_{0,Rd}$ should be determined allowing for the shear force transferred between the brace members by the chord, neglecting the associated secondary moment. Verification should be made according to EN 1993-1-1.

**Table 7.23: Range of validity for welded joints between CHS or RHS brace members and channel section chord**

| Type of joint | $b_i/b_0$ | Compression: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | Tension: $b_i/t_i$ and $h_i/t_i$ or $d_i/t_i$ | $h_i/b_i$ | $b_0/t_0$ | Gap or overlap $b_i/b_j$ |
|---|---|---|---|---|---|---|
| K gap / N gap | $\ge 0,4$ and $b_0 \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | $0,5(1-\beta^*) \le g/b_0^* \le 1,5(1-\beta^*)^{1)}$<br>and<br>$g \ge t_1 + t_2$ |
| K overlap / N overlap | $\ge 0,25$ and $b_0 \le 400$ mm | [AC2] Class 1 or 2 [AC2] and $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $h_i/t_i \le 35$ and $b_i/t_i \le 35$ and $d_i/t_i \le 50$ | $\ge 0,5$ but $\le 2,0$ | [AC2] Class 1 or 2 [AC2] | [AC2] $25\% \le \lambda_{ov} \le \lambda_{ov,lim.}^{2)}$ [AC2]<br>$b_i/b_j \ge 0,75$ |

$\beta^* = b_1/b_0^*$

$b_0^* = b_0 - 2(t_w + r_0)$

$^{1)}$ This condition only apply when $\beta \le 0,85$.

[AC2] $^{2)}$ $\lambda_{ov,lim.} = 60\%$ if the hidden seam is not welded and $80\%$ if the hidden seam is welded. If the overlap exceeds $\lambda_{ov,lim.}$ or if the braces are rectangular sections with $h_i < b_i$ and/or $h_j < b_j$, the connection between the braces and chord face has to be checked for shear. [AC2]

**Table 7.24: Design resistance of welded joints between RHS or CHS brace members and channel section chords**

| Type of joint | Scheme | Design resistance $[i = 1 \text{ or } 2, j = \text{overlapped brace}]$ |
|---|---|---|
| **K and N gap joints** | ![[images/en1993_1_8_sch724_r1.png]] | **Brace failure**<br>$N_{i,Rd} = f_{yi} t_i(b_i + b_{eff} + 2h_i - 4t_i)/\gamma_{M5}$<br>**Chord failure**<br>$N_{i,Rd} = \dfrac{f_{y0} A_v}{\sqrt{3}\sin\theta_i}/\gamma_{M5}$<br>$N_{0,Rd} = \left[(A_0 - A_v)f_{y0} + A_v f_{y0}\sqrt{1-(V_{Ed}/V_{pl,Rd})^2}\right]/\gamma_{M5}$ |
| **K and N overlap joints** $^{*)}$ | ![[images/en1993_1_8_sch724_r2.png]] | **Brace failure** $25\% \le \lambda_{ov} < 50\%$<br>[AC2] $N_{i,Rd} = f_{yi} t_i\left(b_{eff} + b_{e,ov} + 2h_i\dfrac{\lambda_{ov}}{50} - 4t_i\right)/\gamma_{M5}$ [AC2]<br>**Brace failure** $50\% \le \lambda_{ov} < 80\%$<br>$N_{i,Rd} = f_{yi} t_i(b_{eff} + b_{e,ov} + 2h_i - 4t_i)/\gamma_{M5}$<br>**Brace failure** $\lambda_{ov} \ge 80\%$<br>$N_{i,Rd} = f_{yi} t_i(b_i + b_{e,ov} + 2h_i - 4t_i)/\gamma_{M5}$ |
| **Parameters** | | $A_v^* = A_0 - (1-\alpha)b_0^* t_0$<br>$b_0^* = b_0 - 2(t_w + r_0)$<br>For RHS: $\alpha = \sqrt{\dfrac{1}{1 + 4g^2/(3t_j^2)}}$<br>For CHS: $\alpha = 0$<br>$V_{pl,Rd} = \dfrac{f_{y0} A_v}{\sqrt{3}}/\gamma_{M5}$<br>$V_{Ed} = (N_{i,Ed}\sin\theta_i)_{max}$<br>$b_{eff} = \dfrac{10}{b_0^*/t_0}\dfrac{f_{y0} t_0}{f_{yi} t_i}b_i$ &nbsp; but $b_{eff} \le b_i$<br>$b_{e,ov} = \dfrac{10}{b_j/t_j}\dfrac{f_{yj} t_j}{f_{yi} t_i}b_i$ &nbsp; but $b_{e,ov} \le b_i$ |

For CHS braces [AC2] except for the chord shear [AC2], multiply the above resistances by $\pi/4$ and replace both $b_1$ and $h_1$ by $d_1$ as well as $b_2$ and $h_2$ by $d_2$.

$^{*)}$ Only the overlapping brace member $i$ needs to be checked. The efficiency (i.e. the design resistance of the joint divided by the design plastic resistance of the brace member) of the overlapped brace member $j$ should be taken as equal to that of the overlapping brace member.

> Текст перенесен и сверен по растрам страниц PDF 103–135 (печатные с. 101–133); рисунки 7.1–7.7 и графические таблицы 7.1–7.24 вырезаны из растра PDF 104–135 при 300 dpi (2026-12-24). [[_Состояние сверки EN 1993-1-8-2005|Состояние сверки]].
