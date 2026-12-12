## 题面

> [中文第 6 卷 · §109 · 第 2 题 · 原书 PDF 第 487 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch11-ex-s109-problems.tex) / [英文第 6 卷 · §109 · 第 2 题 · 原书 PDF 第 431 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch11-ex-s109-problems.tex)

一个二维定常中心稀疏波由两个弱间断面界定。已知气体在第一个弱间断面上的速率 $v_1$ 和声速 $c_1$，求两个弱间断面之间的最大可能夹角。气体为比热比 $\gamma$ 恒定的理想气体。

## 解答

### 解题思路

两个弱间断面在流动平面内对应稀疏扇的两条边界射线。用给定的 $v_1,c_1$ 确定第一条射线，再把第二条射线推进到膨胀所能达到的极限，即声速随密度一同趋于零的状态。

### 两条边界射线的最大夹角

令 $a=\sqrt{(\gamma-1)/(\gamma+1)}$，以扇内解外推到声速状态的射线为极角零点。中心稀疏波中，垂直于径向射线的速度分量等于声速，且 $c(\varphi)=c_*\cos(a\varphi)$，其中 $c_*$ 为同一伯努利常数下的临界声速。给定边界上的伯努利关系为

$$
\frac{c_1^2}{\gamma-1}+\frac{v_1^2}{2}
=\frac{\gamma+1}{2(\gamma-1)}c_*^2,
\qquad
c_*=\sqrt{\frac{2c_1^2+(\gamma-1)v_1^2}{\gamma+1}}.
$$

因此第一条射线的极角为 $\varphi_1=a^{-1}\arccos(c_1/c_*)$。沿膨胀方向，$c$ 随 $\varphi$ 增大而降低。极限 $c\to 0$ 对应 $\varphi_2\to\pi/(2a)$，此时气体趋于真空。两边界的最大夹角为

$$
\boxed{
(\varphi_2-\varphi_1)_{\max}
=\sqrt{\frac{\gamma+1}{\gamma-1}}\,
\arcsin\frac{c_1}{c_*}
}.
$$

若要求第二个弱间断面处仍有正密度，这个值是从有气体一侧趋近的上限。

### 气流本身的最大偏转

速度与径向射线之间的夹角为 $\beta=\arcsin(c/v)$，因为 $v_\varphi=c$。因此速度方向角为 $\varphi+\beta$。从第一条射线转到极限射线时，$\beta$ 从 $\arcsin(c_1/v_1)$ 降到零，气流的最大偏转角为

$$
\boxed{
\chi_{\max}
=\sqrt{\frac{\gamma+1}{\gamma-1}}\,
\arcsin\frac{c_1}{c_*}
-\arcsin\frac{c_1}{v_1}
}.
$$

令 $M=v_1/c_1\ge 1$。由 $c_1/c_*=\sqrt{(\gamma+1)/(2+(\gamma-1)M^2)}$ 可得

$$
\frac{\mathrm d\chi_{\max}}{\mathrm dM}
=-\frac{2\sqrt{M^2-1}}{M\bigl(2+(\gamma-1)M^2\bigr)}.
$$

因此偏转角在 $M=1$ 时取最大值 $\frac{\pi}{2}\left(\sqrt{(\gamma+1)/(\gamma-1)}-1\right)$。当 $M\to\infty$ 时，两项反正弦的自变量都趋于零，取其一阶项得到

$$
\chi_{\max}\sim\frac{2}{\gamma-1}\frac{c_1}{v_1}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The angle $\phi$ corresponding to the first discontinuity is, by (109.12),

$$
\phi_ {1} = \sqrt {\frac {\gamma + 1}{\gamma - 1}} \cos^ {- 1} \frac {c _ {1}}{c _ {*}}.
$$

The value of $\phi_{2}$ is $\phi_{max}$ , so that the angle required is

$$
\phi_ {2} - \phi_ {1} = \sqrt {\frac {\gamma + 1}{\gamma - 1}} \sin^ {- 1} \frac {c _ {1}}{c _ {*}}.
$$

The critical velocity $c_*$ is given in terms of $v_1$ and $c_1$ by Bernoulli's equation:

$$
w _ {1} + \frac {1}{2} v _ {1} ^ {2} = \frac {c _ {1} {} ^ {2}}{\gamma - 1} + \frac {1}{2} v _ {1} ^ {2} = \frac {\gamma + 1}{2 (\gamma - 1)} c _ {*} ^ {2}.
$$

The maximum possible angle through which the gas velocity can turn in a rarefaction wave is accordingly, by (109.15), the difference $\chi_{\max} = \chi(\phi_{1}) - \chi(\phi_{2})$ :

$$
\chi_ {\max} = \sqrt {\frac {\gamma + 1}{\gamma - 1}} \sin^ {- 1} \frac {c _ {1}}{c _ {*}} - \sin^ {- 1} \frac {c _ {1}}{v _ {1}}.
$$

As a function of $v_{1} / c_{1}, \chi_{\max}$ is greatest for $v_{1} / c_{1} = 1$ :

$$
\chi_ {\max} = \frac {1}{2} \pi \left(\sqrt {\frac {\gamma + 1}{\gamma - 1}} - 1\right).
$$

For $v_{1} / c_{1} \to \infty$ , $\chi_{\max}$ tends to zero:

$$
\chi_ {\max} = \frac {2}{\gamma - 1} \frac {c _ {1}}{v _ {1}}.
$$

---
