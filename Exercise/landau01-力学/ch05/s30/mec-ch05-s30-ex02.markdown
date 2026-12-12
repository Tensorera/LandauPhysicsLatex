## 题面

> [中文第 1 卷 · §30 · 第 2 题 · 原书 PDF 第 111 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s30-problems.tex) / [英文第 1 卷 · §30 · 第 2 题 · 原书 PDF 第 122 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s30-problems.tex)

同上一题，摆长为 $l$，重力加速度为 $g$，悬挂点以振幅 $a$ 和角频率 $\gamma$ 做简谐振动，且 $\gamma\gg\sqrt{g/l}$。现在振动方向为水平，求摆在快速振动近似下的稳定平衡位置。

## 解答

### 解题思路

悬挂点的水平加速度沿摆球切线投影后，周期广义力正比于 $\cos\varphi$。因此高频平均产生的势能修正正比于 $\cos^2\varphi$，随驱动增强，竖直向下的势能极小值可能分成两个倾斜的极小值。

### 水平驱动的有效势能

令悬挂点的水平位移为 $a\cos\gamma t$，取摆角 $\varphi$ 使摆球相对悬挂点的水平坐标为 $l\sin\varphi$。在随悬挂点平动的参考系中，水平惯性力为 $ma\gamma^2\cos\gamma t$，乘以 $\partial(l\sin\varphi)/\partial\varphi$ 得到周期广义力
$$
F(\varphi)\cos\gamma t=mla\gamma^2\cos\varphi\cos\gamma t.
$$
用上一题导出的平均势能修正 $F^2/(4I\gamma^2)$，其中 $I=ml^2$，得到
$$
U_{\mathrm{eff}}(\Phi)=mgl\left(-\cos\Phi+\frac{a^2\gamma^2}{4gl}\cos^2\Phi\right).
$$
这里 $\Phi$ 为慢变摆角，快振幅的量级为 $a/l$。水平驱动下，慢变平衡角附近一般还有随悬挂点振动的小幅快摆。

### 稳定平衡角与临界情形

记 $K=a^2\gamma^2$。驻点满足
$$
U_{\mathrm{eff}}'(\Phi)=m\sin\Phi\left(gl-\frac K2\cos\Phi\right)=0.
$$
向上位置 $\Phi=\pi$ 的曲率为 $-m(gl+K/2)$，始终不稳定。向下位置 $\Phi=0$ 的曲率为 $m(gl-K/2)$，故 $K<2gl$ 时稳定，$K>2gl$ 时不稳定。

当 $K>2gl$ 时，另有两个平衡角
$$
\boxed{\Phi=\pm\arccos\left(\frac{2gl}{a^2\gamma^2}\right)\pmod{2\pi}.}
$$
在这两点，曲率为 $mK\sin^2\Phi/2>0$，因此两点均稳定。

在领先阶有效势能中，$K=2gl$ 时两个倾斜平衡位置并入 $\Phi=0$。此时
$$
U_{\mathrm{eff}}(\Phi)-U_{\mathrm{eff}}(0)
=\frac{mgl}{2}(1-\cos\Phi)^2
=\frac{mgl}{8}\Phi^4+O(\Phi^6).
$$
因此向下位置仍是势能极小值，但线性小振动频率为零。临界值取自高频展开的领先阶。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the Lagrangian derived in §5, Problem 3(b), we find $f = mla\gamma^2 \cos \gamma t \cos \phi$ and $U_{eff} = mgl[-\cos \phi + (a^2\gamma^2 / 4gl)\cos^2\phi]$ . If $a^2\gamma^2 < 2gl$ , the position $\phi = 0$ is stable. If $a^2\gamma^2 > 2gl$ , on the other hand, the stable equilibrium position is given by $\cos \phi = 2gl / a^2\gamma^2$ .

[Source: Mechanics, §30, Problem 2, English PDF p. 122.]

---
