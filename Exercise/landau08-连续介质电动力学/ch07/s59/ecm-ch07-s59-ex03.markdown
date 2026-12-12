## 题面

> [中文第 8 卷 · §59 · 第 3 题 · 原书 PDF 第 274 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex) / [英文第 8 卷 · §59 · 第 3 题 · 原书 PDF 第 221 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex)

求第 2 题中导电圆柱的磁极化率，但将均匀周期外磁场改为与柱轴平行。圆柱半径为 $a$，按无限长处理，电导率为 $\sigma$，磁导率取为 $1$。采用高斯单位制和磁准静态近似，外场写成 $\operatorname{Re}(H_0e^{-i\omega t})\mathbf e_z$，其中 $\mathbf e_z$ 沿柱轴。

## 解答

### 解题思路

轴向外场在圆柱内激发环向涡流。先用柱面处的轴向磁场确定柱内场，再由安培定律求环向电流，对电流的磁矩密度积分。

### 轴向磁场与环向电流

轴对称且沿轴平移不变的轴向场在柱外满足 $\mathrm dH_z^{(e)}/\mathrm dr=0$，因此 $H_z^{(e)}=H_0$。柱内轴向场满足

$$
\frac1r\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm dH_z}{\mathrm dr}\right)+k^2H_z=0,
\qquad
k=\frac{1+i}{\delta},
\qquad
\delta=\frac{c}{\sqrt{2\pi\sigma\omega}}.
$$

用轴上正则及柱面切向磁场连续这两个条件，得到

$$
H_z(r)=H_0\frac{J_0(kr)}{J_0(ka)}.
$$

安培定律给出环向电流密度的复振幅。负号来自柱坐标中 $(\nabla\times\mathbf H)_\varphi=-\mathrm dH_z/\mathrm dr$，所以

$$
j_\varphi(r)=-\frac{c}{4\pi}\frac{\mathrm dH_z}{\mathrm dr}.
$$

### 积分求单位长度的磁矩

由高斯单位制中的电流磁矩公式，单位长度的轴向磁矩为

$$
\mathcal M_z
=\frac{1}{2c}\int_S rj_\varphi\,\mathrm dS
=-\frac14\int_0^a r^2\frac{\mathrm dH_z}{\mathrm dr}\,\mathrm dr.
$$

其中 $\mathrm dS=2\pi r\,\mathrm dr$ 是积分过方位角后的面积元。英文 OCR 把积分中的 $r^2$ 误并成了场导数的平方。磁矩对电流密度是线性的，且上式的 $r^2$ 分别来自力臂和面积元。

分部积分，利用 $H_z(a)=H_0$ 和轴上 $r^2H_z\to0$，得

$$
\mathcal M_z=-\frac{a^2H_0}{4}+\frac12\int_0^a rH_z(r)\,\mathrm dr.
$$

由 $\mathrm d[rJ_1(kr)]/\mathrm dr=krJ_0(kr)$，剩下的积分为

$$
\int_0^a rH_z(r)\,\mathrm dr
=\frac{H_0aJ_1(ka)}{kJ_0(ka)}.
$$

以 $\mathcal M_z=\pi a^2\alpha_\parallel H_0$ 定义 $\alpha_\parallel$，则单位长度的纵向磁极化率为 $\pi a^2\alpha_\parallel$，其中

$$
\boxed{\alpha_\parallel=-\frac{1}{4\pi}
\left[1-\frac{2}{ka}\frac{J_1(ka)}{J_0(ka)}\right]
=\frac12\alpha_\perp.}
$$

纵向极化率的实部与虚部在所有适用频率下都分别等于第 2 题横向结果的一半。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The magnetic field is everywhere parallel to the axis of the cylinder. Outside the cylinder we have $\mathbf{H}^{(0)} = \mathfrak{H}$ , and inside it $\mathbf{H}^{(0)} = f\mathfrak{H}$ , where $f$ is the symmetrical solution of the two-dimensional equation $\int_{+|k|^{2}}f = 0$ which is 1 for $r = a$ and finite for $r = 0$ . $\mathbf{H}^{(0)} = \mathfrak{H}_0 / k(r) / J_0(ka)$ . The eddy currents in the cylinder are an unmutual (i.e. the only non-zero component is $j_0$ ), and are given in terms of the field $H_{z} = H$ by $4\pi j / c = -\partial H / \partial r$ . The magnetic moment generated per unit length of the cylinder by the conduction currents is $\mathcal{M} = \pi a^{\alpha}\mathcal{H}$ , $= (1 / 2c)\int jr\mathrm{d}V = -\frac{1}{2}\int (\partial H / \partial r)^{2}\mathrm{d}r$ , it is parallel to the axis. Evaluating the integral, we have

$$
\alpha = - \frac {1}{4 \pi} \left[ 1 - \frac {2}{k a} \frac {J _ {1} (k a)}{J _ {0} (k a)} \right].
$$

Thus the longitudinal polarizability of the cylinder is half the transverse polarizability derived in Problem 2.

---
