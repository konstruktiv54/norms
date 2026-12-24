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

![[images/en1993_1_8_tab71.png]]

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

![[images/en1993_1_8_tab72.png]]

**Table 7.3: Design resistances of welded joints connecting gusset plates to CHS members**

![[images/en1993_1_8_tab73.png]]

**Table 7.4: Design resistances of welded joints connecting I, H or RHS sections to CHS members**

![[images/en1993_1_8_tab74.png]]

(3) The design internal moment $M_{i,Ed}$ may be taken as the value at the point where the centreline of the brace member meets the face of the chord member.

(4) The design in-plane moment resistance and the design out-of-plane moment resistance $M_{i,Rd}$ should be obtained from Table 7.3, Table 7.4 or Table 7.5 as appropriate.

**Table 7.5: Design resistance moments of welded joints between CHS brace members and CHS chords**

![[images/en1993_1_8_tab75.png]]

(5) The special types of welded joints indicated in Table 7.6 should satisfy the appropriate design criteria specified for each type in that table.

**Table 7.6: Design criteria for special types of welded joints between CHS brace members and CHS chords**

![[images/en1993_1_8_tab76.png]]

(6) Values of the factor $k_g$ which is used in Table 7.2 for K, N and KT joints are given in Figure 7.6. The factor $k_g$ is used to cover both gap type and overlap type joints by adopting $g$ for both the gap and the overlap and using negative values of $g$ to represent the overlap $q$ as defined in Figure 1.3(b).

![[images/en1993_1_8_fig76.png]]

*Figure 7.6: Values of the factor $k_g$ for use in Table 7.2*

### 7.4.3 Multiplanar joints

(1) In each relevant plane of a multiplanar joint, the design criteria given in 7.4.2 should be satisfied using the reduced design resistances obtained from 7.4.3(2).

(2) The design resistances for each relevant plane of a multiplanar joint should be determined by applying the appropriate reduction factor $\mu$ given in Table 7.7 to the resistance of the corresponding uniplanar joint calculated according to 7.4.2 by using the appropriate chord force for $k_p$ .

**Table 7.7: Reduction factors for multiplanar joints**

![[images/en1993_1_8_tab77.png]]

## 7.5 Welded joints between CHS or RHS brace members and RHS chord members

### 7.5.1 General

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.8, the design resistances of welded joints between hollow section brace members and rectangular or square hollow section chord members may be determined using 7.5.2 and 7.5.3.

(2) For joints within the range of validity given in Table 7.8, only the design criteria covered in the appropriate table need be considered. The design resistance of a connection should be taken as the minimum value for all applicable criteria.

(3) For joints outside the range of validity given in Table 7.8, [AC2] all the failure modes given in [AC2] 7.2.2 should be considered. In addition, the secondary moments in the joints caused by their rotational stiffness should be taken into account.

**Table 7.8: Range of validity for welded joints between CHS or RHS brace members and RHS chord members**

![[images/en1993_1_8_tab78.png]]

### 7.5.2 Uniplanar joints

#### 7.5.2.1 Unreinforced joints

(1) In brace member connections subject only to axial forces, the design internal axial force $N_{i,Ed}$ should not exceed the design axial resistance of the welded joint $N_{i,Rd}$ , determined from 7.5.2.1(2) or 7.5.2.1(4) as appropriate.

(2) For welded joints between square or circular hollow section brace members and square hollow section chord members only, where the geometry of the joints is within the range of validity given in Table 7.8 and also satisfies the additional conditions given in Table 7.9, the design axial resistances may be determined from the expressions given in Table 7.10.

(3) For joints within the range of validity of Table 7.9, the only design criteria that need be considered are chord face failure and brace failure with reduced effective width. The design axial resistance should be taken as the minimum value for these two criteria.

NOTE: The design axial resistances for joints of hollow section brace members to square hollow section chords given in Table 7.10 have been simplified by omitting design criteria that are never critical within the range of validity of Table 7.9.

(4) The design axial resistances of any unreinforced welded joint between CHS or RHS brace members and RHS chords, within the range of validity of Table 7.8, may be determined using the expressions given in [AC2] text deleted [AC2] Table 7.11, Table 7.12 or Table 7.13 as appropriate. For reinforced joints see 7.5.2.2.

**Table 7.9: Additional conditions for the use of Table 7.10**

![[images/en1993_1_8_tab79.png]]

**Table 7.10: Design axial resistances of welded joints between square or circular hollow section brace members and square hollow section chord members**

![[images/en1993_1_8_tab710.png]]

**Table 7.11: Design axial resistances of welded T, X and Y joints between RHS or CHS braces and RHS chords**

![[images/en1993_1_8_tab711.png]]

**Table 7.12: Design axial resistances of welded K and N joints between RHS or CHS braces and RHS chords**

![[images/en1993_1_8_tab712.png]]

**Table 7.13: Design resistances of welded joints connecting gusset plates or I or H sections to RHS members**

![[images/en1993_1_8_tab713.png]]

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

![[images/en1993_1_8_tab714.png]]

**Table 7.15: Design criteria for special types of welded joints between RHS brace members and RHS chords**

![[images/en1993_1_8_tab715.png]]

**Table 7.16: Design criteria for welded knee joints and cranked-chord joints in RHS members**

![[images/en1993_1_8_tab716.png]]

#### 7.5.2.2 Reinforced joints

(1) Various types of joint reinforcement may be used. The appropriate type depends upon the failure mode that, in the absence of reinforcement, governs the design resistance of the joint.

(2) Flange reinforcing plates may be used to increase the resistance of the joint to chord face failure, punching shear failure or brace failure with reduced effective width.

(3) A pair of side plates may be used to reinforce a joint against chord side wall failure or chord shear failure.

(4) In order to avoid partial overlapping of brace members in a K or N joint, the brace members may be welded to a vertical stiffener.

(5) Any combinations of these types of joint reinforcement may also be used.

(6) The grade of steel used for the reinforcement should not be lower than that of the chord member.

(7) The design resistances of reinforced joints should be determined using Table 7.17 and Table 7.18.

**Table 7.17: Design resistances of reinforced welded T, Y and X joints between RHS or CHS brace members and RHS chords**

![[images/en1993_1_8_tab717.png]]

**Table 7.18: Design resistances of reinforced welded K and N joints between RHS or CHS brace members and RHS chords**

![[images/en1993_1_8_tab718.png]]

### 7.5.3 Multiplanar joints

(1) In each relevant plane of a multiplanar joint, the design criteria given in 7.5.2 should be satisfied using the reduced design resistances obtained from 7.5.3(2).

(2) The design resistances for each relevant plane of a multiplanar joint should be determined by applying the appropriate reduction factor $\mu$ given in Table 7.19 to the resistance of the corresponding uniplanar joint calculated according to 7.5.2 with the appropriate chord load in the multiplanar situation.

**Table 7.19: Reduction factors for multiplanar joints**

![[images/en1993_1_8_tab719.png]]

## 7.6 Welded joints between CHS or RHS brace members and I or H section chords

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.20, the design resistances of the joints should be determined using the expressions given in Table 7.21 or Table 7.22 as appropriate.

**Table 7.20: Range of validity for welded joints between CHS or RHS brace members and I or H section chord members**

![[images/en1993_1_8_tab720.png]]

(2) For joints within the range of validity given in Table 7.20, only [AC2] the failure modes covered in [AC2] the appropriate table need be considered. The design resistance of a connection should be taken as the minimum value for all applicable criteria.

(3) For joints outside the range of validity given in Table 7.20, [AC2] all the failure modes given in [AC2] 7.2.2 should be considered. In addition, the secondary moments in the joints caused by their rotational stiffness should be taken into account.

(4) In brace member connections subjected only to axial forces, the design axial force $N_{i,Ed}$ should not exceed the design axial resistance of the welded joint $N_{i,Rd}$ , determined from Table 7.21.

(5) Brace member connections subject to combined bending and axial force should satisfy:

$$\frac{N_{i,Ed}}{N_{i,Rd}} + \frac{M_{ip,i,Ed}}{M_{ip,i,Rd}} \le 1,0 \tag{7.5}$$

where:

$M_{ip,i,Rd}$ is the design in-plane moment resistance;
$M_{ip,i,Ed}$ is the design in-plane internal moment.

**Table 7.21: Design resistances of welded joints between RHS or CHS brace members and I or H section chords**

![[images/en1993_1_8_tab721.png]]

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

![[images/en1993_1_8_tab722.png]]

## 7.7 Welded joints between CHS or RHS brace members and channel section chord members

![[images/en1993_1_8_fig77.png]]

*Figure 7.7: Stiffeners for I-section chords*

(1) Provided that the geometry of the joints is within the range of validity given in Table 7.23, the design resistances of welded joints between hollow section brace members and channel section chord members may be determined using Table 7.24.

(2) The secondary moments in the joints caused by their bending stiffness should be taken into account.

(3) In a gap type joint, the design axial resistance of the chord cross-section $N_{0,Rd}$ should be determined allowing for the shear force transferred between the brace members by the chord, neglecting the associated secondary moment. Verification should be made according to EN 1993-1-1.

**Table 7.23: Range of validity for welded joints between CHS or RHS brace members and channel section chord**

![[images/en1993_1_8_tab723.png]]

**Table 7.24: Design resistance of welded joints between RHS or CHS brace members and channel section chords**

![[images/en1993_1_8_tab724.png]]

> Текст перенесен и сверен по растрам страниц PDF 103–135 (печатные с. 101–133); рисунки 7.1–7.7 и графические таблицы 7.1–7.24 вырезаны из растра PDF 104–135 при 300 dpi (2026-12-24). [[_Состояние сверки EN 1993-1-8-2005|Состояние сверки]].
