## Annex C (normative) Mixed effective width and effective thickness method for outstand elements

### C.1 Use of this annex

(1) This Normative Annex provides complementary guidance complementary to Clause 7.6.2 for the design of outstand elements subject to local buckling.

### C.2 Scope and field of application

(1) This Normative Annex covers the local buckling design of outstand elements in compression and/or bending based on the mixed effective width/effective thickness method.

### C.3 Cross-sectional resistance

(1) The mixed effective width/effective thickness method for outstand elements in compression and/or bending shall be applied as specified in this Annex C.

(2) The outstand element is divided into a fully effective part and a reduced part due to local buckling. The area of the effective cross-section of the outstand element is composed of an effective width $b_{e0}$ times the full element thickness $t$ and an element width ($b_p - b_{e0}$) times the effective thickness $t_{eff}$, see Table C.1.

(3) The reduction factor for local buckling is given by Formula (C.1):

$$ \rho = \begin{cases} \dfrac{1}{\bar{\lambda}_p} - \dfrac{0,188}{\bar{\lambda}_p^2} \le 1 & \text{if } 0,749 \le \bar{\lambda}_p < 1,2 \\[8pt] \dfrac{0,77}{\sqrt{\bar{\lambda}_p}} & \text{if } 1,2 \le \bar{\lambda}_p \le 3,2 \end{cases} \tag{C.1} $$

where

$\bar{\lambda}_p$ is the relative slenderness for local buckling of plane elements given in 7.6.2.

(4) The buckling factor $k_\sigma$ for different stress distributions may be determined with numerical methods. Conservatively, the values given in EN 1993-1-5:2024, Table 6.2, may be used.

(5) The stress ratio $\psi$ used in (4) and Table C.1 should be based on the properties of the gross cross-section.

(6) The cross-sectional resistance should be based on an elastic stress distribution in the effective cross-section.

**Table C.1 — Outstand compression elements** *(PDF 211, печатная с. 207)*

| Stress distribution | Effective width and thickness |
|---|---|
| **Maximum compression at free longitudinal edge** | |
| ![[images/en1993_3_schC1_r1.png]] | **$1 \ge \psi \ge 0$**<br>$b_{e0} = 0{,}42\,b_p$<br>$t_{eff} = (1{,}75\,\rho - 0{,}75)\,t$ |
| ![[images/en1993_3_schC1_r2.png]] | **$\psi < 0$**<br>$b_{e0} = \dfrac{0{,}42\,b_p}{(1 - \psi)} + b_t < b_p$<br>$b_t = \dfrac{\psi\,b_p}{(\psi - 1)}$<br>$t_{eff} = (1{,}75\,\rho - 0{,}75 - 0{,}15\,\psi)\,t$ |
| **Maximum compression at supported longitudinal edge** | |
| ![[images/en1993_3_schC1_r3.png]] | **$1 \ge \psi \ge 0$**<br>$b_{e0} = 0{,}42\,b_p$<br>$t_{eff} = (1{,}75\,\rho - 0{,}75)\,t$ |
| ![[images/en1993_3_schC1_r4.png]] | **$\psi < 0$**<br>$b_{e0} = \dfrac{0{,}42\,b_p}{(1 - \psi)}$<br>$b_t = \dfrac{\psi\,b_p}{(\psi - 1)}$<br>$t_{eff} = (1{,}75\,\rho - 0{,}75)\,t$ |

> Текст перенесен и сверен по растрам страниц PDF 210–211 (печатные с. 206–207) (2026-12-19). [[_Состояние сверки EN 1993-1-3-2024|Состояние сверки]].
