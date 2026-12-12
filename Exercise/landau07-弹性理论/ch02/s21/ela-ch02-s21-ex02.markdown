## 题面

> [中文第 7 卷 · §21 · 第 2 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 2 题 · 原书 PDF 第 108 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根长为 $l$ 的直杆受轴向压缩，两端均固支，如图 19(b) 所示。求临界压缩力。

![原书图 19](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0110-1989.jpg>)

## 解答

### 解题思路

固支端同时限制位移和转角。先用一端的两个条件消去通解中的两个常数，再由另一端的两个条件得到允许压力的方程。

### 固支条件与最小正根

设 $P>0$ 为压力大小，$X(z)$ 为某一主弯曲平面内的横向位移，$EI$ 为该平面的弯曲刚度。令 $k^2=P/(EI)$，小挠度方程为 $EI X^{(4)}+P X''=0$，两端均满足 $X=X'=0$。

将 $z=0$ 的两个条件代入通解，得

$$
X=C(\sin kz-kz)+D(\cos kz-1).
$$

令 $u=kl$。在 $z=l$，位移和斜率条件分别给出

$$
\begin{aligned}
C(\sin u-u)+D(\cos u-1)&=0,\\
C(\cos u-1)-D\sin u&=0.
\end{aligned}
$$

存在非零解时，系数行列式为零，即

$$
u\sin u-2(1-\cos u)
=2\sin\frac u2\left(u\cos\frac u2-2\sin\frac u2\right)=0.
$$

在 $0<u<2\pi$，第一因子非零。令 $v=u/2$，则 $v\cos v-\sin v$ 在 $v=0$ 为零，其导数为 $-v\sin v$，在 $0<v<\pi$ 严格为负。因此最小正根为 $u=2\pi$。此时 $C=0$，最低模态可取为 $X\propto 1-\cos(2\pi z/l)$。

取截面的较小主面积惯性矩 $I_{\min}$，得到

$$
\boxed{T_{\mathrm c}=\frac{4\pi^2 E I_{\min}}{l^2}.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. $T_{cr} = 4\pi^{2}EI_{2}/l^{2}$

![Fig. 19](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/images/p0108-1828.jpg)

---
