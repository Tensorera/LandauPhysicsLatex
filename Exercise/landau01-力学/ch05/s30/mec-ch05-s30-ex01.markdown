## 题面

> [中文第 1 卷 · §30 · 第 1 题 · 原书 PDF 第 110 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s30-problems.tex) / [英文第 1 卷 · §30 · 第 1 题 · 原书 PDF 第 122 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s30-problems.tex)

摆的悬挂点沿竖直方向做振幅为 $a$、角频率为 $\gamma$ 的简谐振动。已知 $\gamma\gg\sqrt{g/l}$，其中 $l$ 为摆长，$g$ 为重力加速度。求摆在快速振动近似下的稳定平衡位置。

## 解答

### 解题思路

把摆角分成慢变部分和随悬挂点的高频振动而产生的小幅快变部分。快变部分与周期力相乘后留下非零平均力，因此可以通过求有效势能的极小值来确定稳定位置。

### 高频平均与有效势能

设 $\varphi$ 从竖直向下方向量起，摆球质量为 $m$，对悬挂点的转动惯量为 $I=ml^2$。取悬挂点沿竖直向下的位移为 $a\cos\gamma t$。在随悬挂点平动的参考系中，角坐标所受的周期广义力为
$$
F(\varphi)\cos\gamma t,\qquad
F(\varphi)=-mla\gamma^2\sin\varphi,
$$
重力势能为 $U(\varphi)=-mgl\cos\varphi$。

令 $\varphi=\Phi+\xi$，其中 $\Phi$ 是慢变角，$\xi$ 是小的快振动。一个驱动周期内把 $\Phi$ 视为常量，由 $I\ddot\xi=F(\Phi)\cos\gamma t$ 得
$$
\xi=-\frac{F(\Phi)}{I\gamma^2}\cos\gamma t.
$$
将周期力展开到 $\xi$ 的一阶并取平均，利用 $\langle\cos^2\gamma t\rangle=1/2$，得到
$$
\left\langle F'(\Phi)\xi\cos\gamma t\right\rangle
=-\frac{F'(\Phi)F(\Phi)}{2I\gamma^2}.
$$
它等于势能修正 $F(\Phi)^2/(4I\gamma^2)$ 的负导数。因此
$$
U_{\mathrm{eff}}(\Phi)=-mgl\cos\Phi+\frac{ma^2\gamma^2}{4}\sin^2\Phi.
$$
这一近似要求快摆角足够小，取 $a/l\ll1$ 即可使展开适用于全角度范围。在 $\gamma\gg\sqrt{g/l}$ 时，该条件仍允许 $a^2\gamma^2$ 与 $gl$ 同量级。

### 判定各平衡位置

记 $K=a^2\gamma^2$。有效势能的一阶导数为
$$
U_{\mathrm{eff}}'(\Phi)=m\sin\Phi\left(gl+\frac K2\cos\Phi\right).
$$
向下位置 $\Phi=0$ 的势能曲率为 $m(gl+K/2)>0$，因此始终稳定。向上位置 $\Phi=\pi$ 的曲率为 $m(K/2-gl)$，所以它在
$$
\boxed{a^2\gamma^2>2gl}
$$
时也稳定。若严格满足此不等式，还存在 $\cos\Phi=-2gl/K$ 的倾斜平衡位置，但此处的曲率为 $-mK\sin^2\Phi/2<0$，故不稳定。

在领先阶有效势能中，$K=2gl$ 时，向上位置的二次项消失。令 $\Phi=\pi+\eta$，则 $U_{\mathrm{eff}}(\pi+\eta)-U_{\mathrm{eff}}(\pi)=-mgl\,\eta^4/8+O(\eta^6)$，该点仍非极小值。临界值本身取自高频展开的领先阶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the Lagrangian derived in §5, Problem 3(1), we see that in this case the variable force is $f = -m\alpha y^2 \cos \gamma t \sin \phi$ (the quantity $x$ being here represented by the angle $\phi$ ). The "effective potential energy" is therefore $U_{eff} = mgI[-\cos \phi + (a^2\gamma^2 / 4gl)\sin^2\phi]$ . The positions of stable equilibrium correspond to the minima of this function. The vertically downward position ( $\phi = 0$ ) is always stable. If the condition $a^2\gamma^2 > 2gl$ holds, the vertically upward position ( $\phi = \pi$ ) is also stable.

[Source: Mechanics, §30, Problem 1, English PDF p. 122.]

---
