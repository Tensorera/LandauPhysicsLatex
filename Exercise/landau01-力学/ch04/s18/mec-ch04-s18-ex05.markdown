## 题面

> [中文第 1 卷 · §18 · 第 5 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 5 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

同习题 4，求从无穷远入射的质点坠落到场中心的有效截面。势能改为 $U(r)=-\alpha/r^n$，其中 $n>2$、$\alpha>0$。有效势的形状见图 20。

## 解答

### 解题思路

小半径处吸引项占优，大半径处离心项占优，非零角动量的入射轨道因而要越过一道有效势垒。把势垒顶的能量与入射能量相等作为临界条件，可以直接求出最大瞄准距离。

### 势垒顶与临界瞄准距离

设质点质量为 $m$，无穷远处速率为 $v_\infty$，瞄准距离为 $\rho$，角动量大小 $L=m\rho v_\infty$。径向运动的有效势和能量为

$$
U_{\mathrm{eff}}(r)=\frac{L^2}{2mr^2}-\frac{\alpha}{r^n},
\qquad
E=\frac12mv_\infty^2.
$$

当 $L>0$ 时，$U_{\mathrm{eff}}$ 在大半径处从正侧趋于零，在小半径处趋于 $-\infty$。它只有一个驻点 $r_b$，由下式确定，

$$
-\frac{L^2}{m r_b^3}+\frac{n\alpha}{r_b^{n+1}}=0,
\qquad
r_b^{n-2}=\frac{n\alpha m}{L^2}.
$$

这个驻点就是图 20 所示的极大值点。利用驻点条件消去离心项，得到势垒高度

$$
U_b=\frac{(n-2)\alpha}{2r_b^n}
=\frac{(n-2)\alpha}{2}
\left(\frac{m\rho^2v_\infty^2}{n\alpha}\right)^{n/(n-2)}.
$$

当 $E>U_b$ 时，质点越过势垒并坠落至中心。当 $E<U_b$ 时，质点在势垒外折返。恰有 $E=U_b$ 时，入射质点渐近接近势垒顶的临界圆轨道。$\rho=0$ 时没有势垒，质点径直坠落。

### 坠落截面

用 $U_b=E$ 确定临界值。记临界势垒半径为 $r_c$，则

$$
r_c^n=\frac{(n-2)\alpha}{mv_\infty^2},
\qquad
\rho_{\max}^2
=\frac{n\alpha}{mv_\infty^2 r_c^{n-2}}
=n(n-2)^{(2-n)/n}
\left(\frac{\alpha}{mv_\infty^2}\right)^{2/n}.
$$

由于势垒高度随 $\rho$ 增大而升高，坠落轨道占据半径为 $\rho_{\max}$ 的瞄准圆盘，故

$$
\sigma=\pi n(n-2)^{(2-n)/n}
\left(\frac{\alpha}{mv_\infty^2}\right)^{2/n}.
$$

$\alpha/(mv_\infty^2)$ 的量纲为长度的 $n$ 次方。令 $n\to2^+$ 并保持该势族在固定参考长度处的势能连续，结果趋于习题 4 的截面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The effective potential energy $U_{eff} = m\rho^{2}v_{\infty}^{2}/2r^{2}-\alpha/r^{n}$ depends on r in the manner shown in Fig. 20. Its maximum value is

$$
U _ {\mathrm{eff,max}} \equiv U _ {0} = \frac {1}{2} (n - 2) \alpha (m \rho^ {2} v _ {\infty} ^ {2} / \alpha n) ^ {n / (n - 2)}.
$$

Fig. 20 [English PDF p. 78]

The particles which "fall" to the centre are those for which $U_0 < E$ . The condition $U_0 = E$ gives $\rho_{\mathrm{max}}$ , whence

$$
\sigma = \pi n (n - 2) ^ {(2 - n) / n} (\alpha / m v _ {\infty}) ^ {2}) ^ {2 / n}.
$$

[Source: Mechanics, §18, Problem 5, English PDF p. 78.]

---
