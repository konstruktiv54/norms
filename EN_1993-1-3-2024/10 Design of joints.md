## 10 Design of joints

### 10.1 General

(1) The design assumptions and general rules for joints are given in EN 1993-1-8.

(2) For welded connections, with the exception of spot welds and lap welds with core thicknesses $t_{cor} \le 4$ mm, EN 1993-1-8 applies.

### 10.2 Splices and end joints of members subject to compression

(1) Splices and end joints in members which are subject to compression should either have at least the same design resistance as the cross-section of the member, or be designed to resist an additional bending moment due to the second-order effects within the member, in addition to the internal compressive force $N_{Ed}$ and the internal bending moments $M_{y,Ed}$ and $M_{z,Ed}$ obtained from a global analysis.

(2) Unless a second-order analysis of the member is carried out, the design value of the second-order bending moment should be taken from Formula (10.1):

$$ M_{II,i,Ed} = M_{i,Rd}\left(U_i(x_s) - \left(\frac{N_{Ed}}{N_{Rd}}\right)^{\alpha_i}\right)^{1/\delta_i} \tag{10.1} $$

where

$i$ is $y$ or $z$ depending on the bending axis;

$U_i$ $(x_s)$ is the utilization ratio of the splice or end joints according to the member check in 8.2.5;

with

$$ U_i(x_s) = \left(\omega_{x,i}\frac{N_{Ed}}{\chi_i N_{c,Rd}}\right)^{\alpha_i} + \left(\frac{M_{i,Ed}}{M_{i,Rd}}\right)^{\delta_i} \le 1 \tag{10.2} $$

The parameters used in Formula (10.2) are defined in 8.2.5 (2).

Formula (10.1) may also be used for the calculation of shear forces using $V$ instead of $M$.

(3) Splices and end joints should be designed so that the load can be transmitted to the effective portions of the cross-section.

(4) If the construction details at the ends of a member are such that the line of action of the internal axial force cannot be clearly identified, a suitable eccentricity should be assumed and the resulting bending moments should be taken into account in the design of the member, end joints and splices.

### 10.3 Connections with mechanical fasteners

(1) Connections with mechanical fasteners should be compact in shape. The positions of the fasteners should be arranged to provide sufficient room for satisfactory assembly and maintenance.

**NOTE** EN 1993-1-8 gives detailed information on these requirements.

(2) The shear forces in the individual mechanical fasteners of a connection may be assumed to be equal, provided that:

— the fastenings have sufficient ductility (see conditions in Tables 10.2-10.5);

— shear failure of the fasteners is not the critical failure mode.

(3) In design by calculation the design values of resistances of fastenings subject to predominantly static loads should be determined from:

— Table 10.2 for blind rivets;

— Table 10.3 for self-tapping screws;

— Table 10.4 for cartridge-fired pins;

— Table 10.5 for bolts.

When determining the design values of resistance of mechanical fasteners by testing, 12 and Annex A apply.

**NOTE** Further information about the design resistance of fastenings can be provided by the National Annex as specified in Table 10.2 to Table 10.5.

(4) In Tables 10.2 to 10.5 the meaning of the symbols is as follows:

$A_s$ is the tensile stress area of a fastener;

$A_{net}$ is the net cross-sectional area of the connected part;

$A_{net,I}$ is the net cross-sectional area of component I directly underneath the head of the fastener (the swage head in the case of blind rivets);

$A_{net,II}$ is the net cross-sectional area of component II (usually the supporting structure);

$\beta_{Lf}$ is the reduction factor for long joints according to EN 1993-1-8;

$d$ is the nominal diameter of the fastener;

$d_0$ is the nominal diameter of the fastener hole;

$d_w$ is the diameter of the washer or the head of the fastener;

$e_1$ is the end distance from the centre of the fastener to the adjacent end of the connected part in the direction of load transfer, see Figure 10.1;

$e_2$ is the edge distance from the centre of the fastener to the adjacent edge of the connected part in the direction perpendicular to the direction of load transfer, see Figure 10.1;

$f_{ub}$ is the ultimate tensile strength of the fastener material;

$f_{u,I}$ is for fastenings with rivets, self tapping screws, cartridge-fired pins or bolts: the ultimate tensile strength of component I directly underneath the head of the fastener (the swage head in the case of blind rivets);

$f_{u,II}$ is for fastenings with rivets, self-tapping screws, cartridge-fired pins or bolts: the ultimate tensile strength of component II (usually the supporting structure);

$f_u$ is for connections with bolts or welds: the ultimate tensile strength of the supporting member into which a bolt is fixed or onto which a weld is applied;

$n_s$ is the number of sheets that are fixed to the supporting member by the same screw or pin;

$n_f$ is the number of mechanical fasteners in one connection;

$p_1$ is the centre-to-centre spacing of fasteners in the direction of load transfer, see Figure 10.1;

$p_2$ is the centre-to-centre spacing of fasteners in the direction perpendicular to the direction of load transfer, see Figure 10.1;

$t_I$ is for fastenings with rivets, self-tapping screws or cartridge-fired pins: the thickness of component I directly underneath the head of the fastener (the swage head in the case of blind rivets);

$t_{II}$ is for fastenings with rivets, self-tapping screws or cartridge-fired pins: the thickness of component II (usually the supporting structure);

$t$ is for connections with bolts or welds: the design thickness of the steel material after cold-forming, exclusive of metal and organic coatings;

$s$ is the thread pitch.

(5) The partial factor $\gamma_M$ for calculating the design value of the resistances of mechanical fasteners should be taken as $\gamma_{M2}$, see Clause 4(3).

![[images/en1993_3_fig101.png]]

**Key**
1 direction of load transfer

*Figure 10.1 — End distance, edge distance and spacings of fasteners and spot welds* *(PDF 120, печатная с. 116)*

(6) If the design value of the pull-out resistance $F_{o,Rd}$ of a fastener is smaller than its design value of the pull-through resistance $F_{p,Rd}$, the deformation capacity of the fastening should be determined from tests.

(7) If fasteners are not located centrally in the troughs of sheeting, the design value of the pull-through resistances from Tables 10.2 to 10.4 for rivets, self-tapping screws and cartridge-fired pins should be reduced in accordance with Table 10.1.

(8) The resistance of a fastener to combined shear and tension may be verified by the criterion in Formula (10.3):

$$ \frac{F_{t,Ed}}{\min\left(F_{p,Rd}, F_{o,Rd}\right)} + \frac{F_{v,Ed}}{\min\left(F_{b,Rd}, F_{n,Rd}\right)} \le 1 \tag{10.3} $$

where

$F_{p,Rd}$, $F_{o,Rd}$, $F_{b,Rd}$ and $F_{n,Rd}$ are the design value of the resistances of the fastening, calculated using Tables 10.2 to 10.5.

**Table 10.1 — Fasteners not located centrally in troughs of sheeting** *(PDF 121, печатная с. 117)*

![[images/en1993_3_tab101.png]]

(9) The effects of the distortion may be neglected if the design value of the resistance of the fastenings is obtained from Tables 10.2 to 10.5 and the fastening is made through a flange not more than 150 mm wide.

(10) The diameter of holes for screws should be in accordance with the manufacturer's guidelines. These guidelines should be based on following criteria:

— the applied torque should be greater than the threading torque;

— the applied torque should be less than the thread-stripping torque or head-shearing torque;

— the threading torque should be less than 2/3 of the head-shearing torque.

(11) For long joints, the reduction factor $\beta_{Lf}$ from EN 1993-1-8:2024, 5.7.3, should be applied.

(12) The design rules for blind rivets are only valid if the diameter of the hole is not more than 0,1 mm larger than the diameter of the rivet.

(13) For M12 and M14 bolts with hole diameters 2 mm larger than the bolt diameter, EN 1993-1-8:2024, 5.7.1(5) applies.

**Table 10.2 — Design values of the resistances of blind rivets** *(PDF 122, печатная с. 118)*

![[images/en1993_3_tab102.png]]

**NOTE 1** According to Table 10.2, the resistance of blind rivets loaded in shear and the pull-through, pull-out and tensile resistance of blind rivets loaded in tension is determined by testing unless further information is provided by the National Annex.

**Table 10.3 — Design values of the resistances of self-tapping screws** *(PDF 123, печатная с. 119)*

![[images/en1993_3_tab103.png]]

**NOTE 2** According to Table 10.3, the resistance of self-tapping screws loaded in shear and the tensile resistance of self-tapping screws loaded in tension is determined by testing unless further information is provided by the National Annex.

**Table 10.4 — Design values of the resistances of cartridge-fired pins** *(PDF 124, печатная с. 120)*

![[images/en1993_3_tab104.png]]

**NOTE 3** According to Table 10.4, the resistance of cartridge-fired pins loaded in shear and the pull-out and the tensile resistance of cartridge-fired pins loaded in tension is determined by testing unless further information is provided by the National Annex.

**Table 10.5 — Design values of the resistances of bolts** *(PDF 125, печатная с. 121)*

![[images/en1993_3_tab105.png]]

**NOTE 4** According to Table 10.5, the pull-out and the tensile resistance of bolts loaded in tension is determined by testing unless further information is provided by the National Annex.

### 10.4 Spot welds

(1) Spot welds may be used with as-rolled or galvanized parent material up to 4,0 mm thick, provided that the thinner connected part is not more than 3,0 mm thick.

(2) Spot welds may either be resistance welded or fusion welded.

(3) The design value of the resistance $F_{v,Rd}$ of a spot weld loaded in shear should be determined using Table 10.6.

(4) The meaning of the symbols in Table 10.6 is as follows:

$A_{net}$ is the net cross-sectional area of the connected part;

$d_s$ is the spot weld interface diameter, see 10.4(6)(7);

$n_w$ is the number of spot welds in one connection;

$t$ is the thickness of the thinner connected part or sheet [mm];

$t_1$ is the thickness of the thicker connected part or sheet [mm];

The end and edge distances $e_1$ and $e_2$ and the spacings $p_1$ and $p_2$ are as defined in 10.3(5).

(5) The partial factor $\gamma_M$ for calculating the design value of the resistances of spot welds should be taken as $\gamma_{M2}$, see Clause 4(3).

**Table 10.6 — Design values of the resistances of spot welds** *(PDF 126, печатная с. 122)*

![[images/en1993_3_tab106.png]]

(6) The interface diameter $d_s$ of a spot weld should be determined from Formulae (10.4) and (10.5):

— for fusion welding:

$$ d_s = 0,5\,t + 5\ \text{mm} \tag{10.4} $$

— for resistance welding:

$$ d_s = 5\sqrt{t} \qquad \text{with } t \text{ in [mm]} \tag{10.5} $$

(7) The value of $d_s$ produced by the welding procedure should be verified by shear tests in accordance with Clause 12, using single-lap test specimens, as shown in Figure 10.2. The thickness $t$ of the specimen should be the same as that used in practice. The end and edge distances $e_1$ and $e_2$ in tests should satisfy the condition in Formula (10.6):

$$ 3,5\,d_s \le e \le 5\,d_s \tag{10.6} $$

![[images/en1993_3_fig102.png]]

**Key**
1 resistance weld
2 fusion weld

*Figure 10.2 — Test specimen for shear tests of spot welds* *(PDF 127, печатная с. 123)*

### 10.5 Lap welds

#### 10.5.1 General

(1) The provisions in 10.5 should be used for the design of arc-welded lap welds where the parent material is 4,0 mm thick or less. Lap welds with thicker parent material should be designed using EN 1993-1-8.

(2) The weld size should be chosen such that the resistance of the connection is governed by the thickness of the connected part or sheet, rather than the resistance of the weld.

(3) (2) may be assumed to be satisfied if the throat size of the weld is at least equal to the thickness of the connected part or sheet.

(4) The partial factor $\gamma_M$ for calculating the design value of the resistances of lap welds should be taken as $\gamma_{M2}$, see Clause 4(3).

#### 10.5.2 Fillet welds

(1) The design value of the resistance $F_{w,Rd}$ of a fillet-welded connection should be determined from the Formulae (10.7) to (10.9):

— for a side fillet that is one of a pair of side fillets:

$$ F_{w,Rd} = \frac{t\,l_{w,s}\left(0,9 - 0,45\,l_{w,s}/b\right)f_u}{\gamma_{M2}} \qquad \text{if } l_{w,s} \le b \tag{10.7} $$

$$ F_{w,Rd} = \frac{0,45\,t\,b\,f_u}{\gamma_{M2}} \qquad \text{if } l_{w,s} > b \tag{10.8} $$

— for an end fillet:

$$ F_{w,Rd} = \frac{t\,l_{w,e}\left(1 - 0,3\,l_{w,e}/b\right)f_u}{\gamma_{M2}} \qquad \text{for one weld and if } l_{w,s} \le b \tag{10.9} $$

where

$b$ is the width of the connected part or sheet, see Figure 10.3;

$l_{w,e}$ is the effective length of the end fillet weld, see Figure 10.3;

$l_{w,s}$ is the effective length of a side fillet weld, see Figure 10.3.

![[images/en1993_3_fig103.png]]

*Figure 10.3 — Fillet-welded lap connection* *(PDF 128, печатная с. 124)*

(2) If a combination of end fillets and side fillets is used in the same connection, its total design value of resistance should be taken as the sum of the design values of resistances of the end fillets and the side fillets. A realistic assumption of the distribution of forces should be made, taken into account the position of the centroid of the connection.

(3) The effective length $l_w$ of a fillet weld should be taken as the overall length of the full-size fillet, including end returns. Provided that the weld is full size throughout this length, a reduction in effective length need not be made for either the start or termination of the weld.

(4) Fillet welds with effective lengths less than 8 times the thickness of the thinner connected part should not be considered to transmit any forces.

#### 10.5.3 Arc spot welds

(1) Arc spot welds should not be designed to transmit any forces other than shear.

(2) Arc spot welds should not be used to connect parts or sheets with a total thickness $\Sigma t$ larger than 4 mm.

(3) Arc spot welds should have an interface diameter $d_s$ of at least 10 mm.

(4) If the connected part or sheet is less than 0,7 mm thick, a weld washer should be used, see Figure 10.4.

(5) Arc spot welds should have adequate end and edge distances, as determined by the following:

(a) The minimum distance measured parallel to the direction of force transfer, from the centre of an arc spot weld to the nearest edge of an adjacent weld or to the end of the connected part, should not be less than the value of $a_{w,min}$ given by the following:

$$ a_{w,min} = 1,8\,\frac{F_{w,Rd}}{t\,f_u\,\gamma_{M2}} \qquad \text{if } f_u/f_y < 1,15 \tag{10.10} $$

$$ a_{w,min} = 2,1\,\frac{F_{w,Rd}}{t\,f_u\,\gamma_{M2}} \qquad \text{if } f_u/f_y \ge 1,15 \tag{10.11} $$

(b) The minimum distance from the centre of a circular arc spot weld to the end or edge of the connected sheet should not be less than 1,5 $d_{as}$ where $d_{as}$ is the visible diameter of the arc spot weld.

(c) The minimum clear distance between an elongated arc spot weld and the end of the sheet or between the elongated arc spot weld and the edge of the sheet should not be less than 1,0 $d_{as}$.

![[images/en1993_3_fig104.png]]

**Key**
1 supporting member
2 connected part of sheet
3 weld washer

*Figure 10.4 — Arc spot weld with weld washer* *(PDF 129, печатная с. 125)*

(6) The design value of the shear resistance $F_{w,Rd}$ of a circular arc spot weld should be determined from Formula (10.12):

$$ F_{w,Rd} = \frac{0,625\,\pi\,(d_s^2/4)\,f_{uw}}{\gamma_{M2}} \tag{10.12} $$

where

$f_{uw}$ is the ultimate tensile strength of the welding electrodes;

but:

$F_{w,Rd}$ should not be larger than the design value of resistance given in the following:

— if $d_p/\Sigma t \le 18\sqrt{420/f_u}$  with $f_u$ in [N/mm²]

$$ F_{w,Rd} = \frac{1,5\,d_p\,\Sigma t\,f_u}{\gamma_{M2}} \tag{10.13} $$

— if $18\sqrt{420/f_u} < d_p/\Sigma t \le 30\sqrt{420/f_u}$  with $f_u$ in [N/mm²]

$$ F_{w,Rd} = \frac{27\sqrt{420/f_u}\,(\Sigma t)^2\,f_u}{\gamma_{M2}} \tag{10.14} $$

— if $d_p/\Sigma t > 30\sqrt{420/f_u}$  with $f_u$ in [N/mm²]

$$ F_{w,Rd} = \frac{0,9\,d_p\,\Sigma t\,f_u}{\gamma_{M2}} \tag{10.15} $$

where

$d_p$ is the effective peripheral diameter of an arc spot weld according to (8).

(7) The interface diameter $d_s$ of an arc spot weld, see Table 10.7, should be obtained from Formula (10.16):

$$ d_s = 0,7\,d_{as} - 1,5\,\Sigma t \qquad \text{but } d_s \ge 0,55\,d_{as} \tag{10.16} $$

where

$d_{as}$ is the visible diameter of the arc spot weld, see Table 10.7.

(8) The effective peripheral diameter $d_p$ of an arc spot weld should be obtained as follows:

— for a single connected sheet or part of thickness $t$:

$$ d_p = d_{as} - t \tag{10.17} $$

— for multiple connected sheets or parts of total thickness $t$:

$$ d_p = d_{as} - 2\,t \tag{10.18} $$

**Table 10.7 — Arc spot welds** *(PDF 131, печатная с. 127)*

![[images/en1993_3_tab107.png]]

(9) The design value of the shear resistance $F_{w,Rd}$ of an elongated arc spot weld should be determined from Formula (10.19):

$$ F_{w,Rd} = \frac{0,625\left(\pi(d_s^2/4) + l_{w,as}\,d_s\right)f_{uw}}{\gamma_{M2}} \tag{10.19} $$

but $F_{w,Rd}$ should not be larger than the design value of the peripheral resistance given by Formula (10.20):

$$ F_{w,Rd} = \frac{\left(0,5\,l_{w,as} + 1,67\,d_p\right)\Sigma t\,f_u}{\gamma_{M2}} \tag{10.20} $$

where

$l_{w,as}$ is the length of the elongated arc spot weld, measured as shown in Figure 10.5.

![[images/en1993_3_fig105.png]]

**Key**
1 supporting member
2 connected part of sheet

*Figure 10.5 — Elongated arc spot weld* *(PDF 132, печатная с. 128)*

> Текст перенесен и сверен по растрам страниц PDF 118–132 (печатные с. 114–128) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
