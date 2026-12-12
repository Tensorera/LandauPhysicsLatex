## 题面

> [中文第 8 卷 · §42 · 第 2 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s42-problems.tex) / [英文第 8 卷 · §42 · 第 2 题 · 原书 PDF 第 160 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s42-problems.tex)

一铁磁性椭球处在量级为 $\mathfrak H\sim4\pi M$ 的外磁场中，外场平行于椭球的一条主轴。材料为立方晶体，$M$ 为自发磁化强度的大小。求磁致伸缩引起的体积变化。采用高斯单位制。

本题可忽略立方晶体的磁各向异性能。对于同一场强量级下的单轴铁磁体，则须计入该能量。计算沿用 §12 定义的磁场引起的热力学势增量 $\widetilde\phi$。该定义适用于本题所用的宏观形变近似，显著非均匀的形变超出其适用范围。

## 解答

### 解题思路

先用退磁因子求平均磁化强度随外场的变化，区分磁畴比例可调和磁化已饱和两个区间。把平均磁矩对外场积分得到热力学势增量，再在固定外场下对压强求导，即得体积变化。

### 磁畴区间与饱和区间

以 $n$ 表示沿外场主轴的退磁因子，采用三条主轴的退磁因子之和为 $1$ 的约定。横杠表示对椭球体积取平均，以下各磁量均取沿外场的分量。椭球的退磁关系与高斯单位制下的磁感应关系给出

$$
\overline H=\mathfrak H-4\pi n\overline M,
\qquad
\overline B=\overline H+4\pi\overline M,
\qquad
n\overline B+(1-n)\overline H=\mathfrak H.
$$

忽略各向异性能及畴壁能对宏观磁化的影响时，各畴可借体积分数的变化调节 $\overline M$。在尚未饱和的区间，平衡条件为 $\overline H=0$，因此

$$
\overline M=\frac{\mathfrak H}{4\pi n}.
$$

这里 $n\overline B=4\pi n\overline M$。若把右端误写成 $4\pi nM$，等式就只在饱和阈值成立。由于 $\overline M\le M$，有

$$
\mathfrak H_s=4\pi nM,
\qquad
\overline M=
\begin{cases}
\mathfrak H/(4\pi n),&0\le\mathfrak H\le\mathfrak H_s,\\
M,&\mathfrak H\ge\mathfrak H_s.
\end{cases}
$$

### 从磁场热力学势求体积变化

设 $V=V(T,P)$ 为同温、同压下的零外场参考体积。使用磁致伸缩的一阶近似，在计算磁场势时用参考状态的 $V$ 和 $M$。固定温度、压强，积分关系为

$$
\widetilde\phi=-V\int_0^{\mathfrak H}\overline M(h)\,\mathrm dh.
$$

在磁畴区间直接积分，得 $\widetilde\phi=-V\mathfrak H^2/(8\pi n)$。在饱和区间把积分在 $\mathfrak H_s$ 处分开，得

$$
\widetilde\phi
=-V\left[\frac{\mathfrak H_s^2}{8\pi n}
+M(\mathfrak H-\mathfrak H_s)\right]
=-MV\mathfrak H+2\pi nM^2V.
$$

以压强 $P$ 为自然变量的热力学势满足 $(\partial\phi/\partial P)_{T,\mathfrak H}=V_{\mathfrak H}$，所以 $\delta V=V_{\mathfrak H}-V=(\partial\widetilde\phi/\partial P)_{T,\mathfrak H}$。立方晶体在静水压下的参考应变各向同性，椭球的轴比保持不变，因此此处对 $P$ 求导时 $n$ 固定。结果为

$$
\boxed{
\delta V=
\begin{cases}
\displaystyle -\frac{\mathfrak H^2}{8\pi n}
\left(\frac{\partial V}{\partial P}\right)_T,
&\mathfrak H<4\pi nM,\\[8pt]
\displaystyle -\mathfrak H
\left(\frac{\partial(MV)}{\partial P}\right)_T
+2\pi n
\left(\frac{\partial(M^2V)}{\partial P}\right)_T,
&\mathfrak H>4\pi nM.
\end{cases}}
$$

在阈值处，第二式中含 $(\partial M/\partial P)_T$ 的两项恰好抵消，两式均给出 $-2\pi nM^2(\partial V/\partial P)_T$。普通材料有 $(\partial V/\partial P)_T<0$，故磁畴区间内体积随外场增大而增加。当 $\mathfrak H\gg4\pi nM$ 时，强场结果的场依赖项为 $-\mathfrak H(\partial(MV)/\partial P)_T$，即正文式 (42.8) 的形式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When the anisotropy energy is neglected, the range for which the domain structure exists is given by $\overline{B} < 4\pi M$ when $H = 0$ . The bar denotes averaging over the volume of the body; cf. §41. In an ellipsoid $nB + (1 - n)\overline{H} = \mathfrak{H}$ ; putting $H = 0$ , we find that the domain structure exists when $\mathfrak{H} < 4\pi nM$ . Since $n\overline{B} = 4\pi nM = \mathfrak{H}$ , the mean magnetization is $\overline{M} = \mathfrak{H}/4\pi n$ . Hence the thermodynamic potential is

$$
\tilde {g} \rho = - V \int_ {0} ^ {\mathfrak {H}} \overline {{M}}   \mathrm{d} \mathfrak {H} = - \mathfrak {H} ^ {2} V / 8 \pi n.\tag{1}
$$

If $\mathfrak{H} > 4\pi nM$ , the ellipsoid is magnetized entirely in the direction of the field, and $\overline{M} = M$ . Then

$$
\tilde {g} ^ {p} = - M \mathfrak {H} V + 2 \pi M ^ {2} V n.\tag{2}
$$

The expressions (1) and (2) are the same for $\mathfrak{H} = 4\pi Mn$ .

The required change in volume is obtained by differentiating go with respect to pressure:

$$
\delta V = - \frac {\mathfrak {H} ^ {2}}{8 \pi n} \frac {\partial V}{\partial P} \quad \mathrm{for} \mathfrak {H} <   4 \pi n M,
$$

$$
\delta V = - \mathfrak {H} \frac {\partial (M V)}{\partial P} + 2 \pi n \frac {\partial (M ^ {2} V)}{\partial P} \quad \text { for } \mathfrak {H} > 4 \pi n M.
$$

For $\mathfrak{H} \gg 4\pi nM$ we obtain (42.8).

<!-- Source footnote, PDF p. 160 -->
§ In a uniaxial ferromagnet with $H \sim 4\pi M$ the anisotropy energy would have to be taken into account, but this is not necessary in a cubic crystal.

---
