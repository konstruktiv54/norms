## 9 Serviceability limit states

### 9.1 General

(1) The rules for the serviceability limit states given in EN 1993-1-1 also apply to cold-formed steel members and sheeting.

(2) The properties of the effective cross-section under serviceability loading obtained from 7.6 based on a global elastic analysis should be used in all serviceability limit state calculations for cold-formed steel members and sheeting. For a plastic global analysis, see 9.2.

(3) As an alternative to explicitly calculating $I_{eff}$ along the member using (2), a moment of inertia $I_{eff,fic}$ may be used along the member, obtained from interpolation between the gross cross-section and the effective cross-section values using Formula (9.1):

$$ I_{eff,fic} = I - \frac{\sigma_{gr,ser}}{\sigma_{com,Ed,ser}}\left(I - I_{eff}(\sigma_{com,Ed,ser})\right) \tag{9.1} $$

where

$I$ is the moment of inertia of the gross cross-section;

$\sigma_{gr,ser}$ is the maximum compressive bending stress within the cross-section under consideration in the serviceability limit state, based on the gross cross-section properties (and counted as positive in Formula (9.1));

$\sigma_{com,Ed,ser}$ is the maximum compressive bending stress occurring along the span in the serviceability limit state, based on the effective cross-section properties (and counted as positive in Formula (9.1));

$I_{eff}(\sigma_{com,Ed,ser})$ is the moment of inertia of the effective cross-section calculated on the basis of $\bar{\lambda}_{p,red}$ (see 7.6.2 (5)) for a maximum stress $\sigma_{com,Ed,ser} = \sigma_{eff,ser} \ge \sigma_{gr,ser}$ and with $\sigma_{eff,ser} \le f_{yb}$.

(4) The effective moment of inertia $I_{eff}$ according to (2) or $I_{eff,fic}$ according to (3) may be taken as variable along the member. Conservatively, the effective moment of inertia $I_{eff}$ or $I_{eff,fic}$ may be taken as constant along the span of the member and equal to the value corresponding to the maximum span moment (in absolute value) due to serviceability loading.

### 9.2 Plastic deformation

(1) When a plastic global analysis is carried out the combination of a support moment $M_{Ed}$ and a support reaction $F_{Ed}$ at an internal support, both calculated at serviceability limit state for the characteristic combination of action, should satisfy the criterion in Formula (9.2), (9.3) and (9.4):

$$ \frac{M_{Ed}}{M_{c,Cd}} \le 0,9 \tag{9.2} $$

$$ \frac{F_{Ed}}{R_{w,Cd}} \le 0,9 \tag{9.3} $$

$$ \frac{M_{Ed}}{M_0} + \frac{F_{Ed}}{R_0} \le 0,9 \tag{9.4} $$

where:

$$ M_0 = 1,25\,M_{c,Cd} \tag{9.5} $$

$$ R_0 = 1,25\,R_{w,Cd} \tag{9.6} $$

with:

$M_{c,Cd}$ is the design value of the bending moment resistance of the cross-section, based on the characteristic value of the bending moment resistance in the ultimate limit state, see 8.1.4.1(1), but determined using $\gamma_{M,ser}$, see 4.2(4);

$R_{w,Cd}$ is the design value of the resistance to transverse forces of the web, based on the characteristic value of the resistance to transverse forces in the ultimate limit state, see 8.1.6, but determined using $\gamma_{M,ser}$, see 4.2(4)..

(2) The design value of the bending moment resistance $M_{c,Cd}$ may also be calculated using the effective cross-section for serviceability limit states based on $\sigma_{com,Ed}$ for the characteristic combination of action, see 9.1(2) and 7.6.

### 9.3 Deflections

(1) The deflections may be calculated assuming elastic behaviour.

(2) The influence of slip in the connections (for example in the case of continuous beam systems with sleeves and overlaps) should be considered in the calculation of deflections, forces and moments.

### 9.4 Walkability of trapezoidal sheeting

#### 9.4.1 Walkability during installation

(1) During installation, i.e. while the sheeting is not completely or permanently fixed, the profiled sheeting may only be walked on for essential activities, e.g. related to installing the roof.

(2) If not otherwise specified, EN 1090-4 gives practical guidance on how to ensure walkability by adopting load dispersal measures.

(3) If the sheeting span does not exceed the limiting value $L_{\lim}$ determined in tests according to A.5.6, then load-dispersal measures may be omitted.

#### 9.4.2 Walkability after installation

(1) After installation, the profiled sheeting may only be walked on by single individuals for the purpose of its maintenance and cleaning.

(2) If not otherwise specified, the profiled sheeting should only be walked on if load-dispersal measures are adopted, see EN 1090-4.

(3) If the sheeting span does not exceed the limiting value $L_{\lim}$ determined in tests according to A.5.6, then load-dispersal measures may be omitted.

**NOTE** This corresponds to the imposed load $Q_k = 1$ kN according to EN 1991-1-1, category H.

(4) For profiled sheeting continuous over supports, load-dispersal measures may be omitted for sheeting spans up to 25 % longer than the limiting values determined in single span tests.

(5) It is advisable to install walkways for access to units requiring regular maintenance or operational elements (e.g. chimneys, heating plants and photovoltaic panels).

> Текст перенесен и сверен по растрам страниц PDF 116–118 (печатные с. 112–114) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
