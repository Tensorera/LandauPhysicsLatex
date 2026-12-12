## 题面

> [中文第 8 卷 · §34 · 第 5 题 · 原书 PDF 第 177 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 5 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

求环形螺旋管的自感。图20所示螺旋管有 $N$ 匝，每匝电流为 $J$。环形管的圆形截面半径为 $a$，截面圆心到旋转轴的距离为 $b$，且 $b>a$。采用高斯单位制，外部介质的磁导率为 $\mu_e=1$，管内无磁芯。

## 解答

### 解题思路

把密绕线圈视为连续的面电流，用绕旋转轴的安培环路求管内磁场。磁场随柱坐标半径 $r$ 按 $1/r$ 变化，因此求磁能时需要在整个圆形截面上保留这个径向变化。

### 管内外的磁场

取柱坐标 $(r,\varphi,z)$，用 $D$ 表示环形管的子午截面，

$$
D=\{(r,z):(r-b)^2+z^2\le a^2\}.
$$

面电流沿子午截面的周界流动。半径为 $r$ 的纬圆长度为 $2\pi r$，穿过它的总电流为 $NJ$，故面电流密度的大小为 $g=NJ/(2\pi r)$。取电流方向使管内磁场沿 $\boldsymbol e_\varphi$。位于管内、绕旋转轴一周的圆形安培环路所链的电流为 $NJ$，于是

$$
2\pi rH_\varphi=\frac{4\pi}{c}NJ,
\qquad
H_\varphi=\frac{2NJ}{cr}.
$$

管外的同轴圆形环路所链的净电流为零。取管外 $\boldsymbol H=0$ 时，管内外的场在无电流区域均满足静磁方程，且在管壁上，法向磁感应强度连续，切向场的跃变大小为 $4\pi g/c=2NJ/(cr)$。这一求场方法也适用于子午截面为其他形状的理想环形螺旋管。

### 磁能积分与自感

绕轴积分后的体积元为 $2\pi r\,\mathrm dr\,\mathrm dz$，总磁能为

$$
W=\int\frac{H_\varphi^2}{8\pi}\,\mathrm dV
=\frac{N^2J^2}{c^2}\iint_D\frac{\mathrm dr\,\mathrm dz}{r}.
$$

写 $I_D=\iint_D\mathrm dr\,\mathrm dz/r$。沿截面周界顺时针积分时，格林公式给出 $I_D=\oint z\,\mathrm dr/r$。参数化 $r=b+a\cos\theta$、$z=a\sin\theta$ 随 $\theta$ 增大走的是逆时针方向，因此用这组参数计算时要在周界积分前取负号。结果是

$$
I_D=\int_0^{2\pi}\frac{a^2\sin^2\theta}{b+a\cos\theta}\,\mathrm d\theta.
$$

利用

$$
\frac{a^2\sin^2\theta}{b+a\cos\theta}
=b-a\cos\theta-\frac{b^2-a^2}{b+a\cos\theta},
$$

以及由半角代换 $t=\tan(\theta/2)$ 得到的积分

$$
\int_0^{2\pi}\frac{\mathrm d\theta}{b+a\cos\theta}
=2\int_{-\infty}^{\infty}
\frac{\mathrm dt}{(b+a)+(b-a)t^2}
=\frac{2\pi}{\sqrt{b^2-a^2}},
$$

得到 $I_D=2\pi(b-\sqrt{b^2-a^2})$。由 $W=LJ^2/(2c^2)$，

$$
\boxed{L=4\pi N^2\left(b-\sqrt{b^2-a^2}\right)}.
$$

中文材料中的 $2\pi$ 系数对应于磁能中的截面积分 $I_D$，从磁能换算成自感时还需乘以 $2$。当 $a\ll b$ 时，结果化为 $L\simeq 2\pi N^2a^2/b$，与截面内取近似均匀磁场 $H_\varphi\simeq 2NJ/(cb)$ 得到的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We regard the solenoid as a toroidal conducting surface carrying surface currents with density $g = NJ / 2\pi r$ , where $N$ is the total number of turns and $J$ the current; the coordinates and dimensions are as shown in Fig. 20 (p. 126). The magnetic field outside the solenoid is zero, and inside the solenoid $H_{tr} = H_{iz} = 0$ , $H_{4t} = 2NJ / cr$ , where $r, z, \phi$ are cylindrical polar coordinates; for this solution satisfies the equations $\mathrm{div}\mathbf{H} = 0$ , $\mathrm{curl}\mathbf{H} = 0$ and the boundary condition (34.2).† The energy of the magnetic field in the solenoid is

$$
\int (H _ {i} ^ {2} / 8 \pi) \mathrm{d} V = (N ^ {2} J ^ {2} / c ^ {2}) \oint z \mathrm{d} r / r,
$$

where the integration is taken along the perimeter of the cross-section, and is easily effected by putting $z = a\sin \theta$ , $r = b + a\cos \theta$ . The self-inductance is found to be

$$
L = 4 \pi N ^ {2} [ b - \sqrt {(b ^ {2} - a ^ {2})} ].
$$

<!-- Source PDF p. 140 -->

<!-- Source figure: PDF p. 140, v08_0001_0160, block 2647, bbox [305, 59, 747, 245] -->
FIG. 20

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

<!-- Source footnote, PDF p. 139 -->
† It is valid also for an annular solenoid with any cross-section.

---
