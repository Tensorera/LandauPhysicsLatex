## 题面

> [中文第 6 卷 · §109 · 第 1 题 · 原书 PDF 第 487 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch11-ex-s109-problems.tex) / [英文第 6 卷 · §109 · 第 1 题 · 原书 PDF 第 431 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch11-ex-s109-problems.tex)

求二维定常中心稀疏波中流线的形状。气体为比热比 $\gamma$ 恒定的理想气体。

## 解答

### 解题思路

以稀疏扇的顶点为极点，中心波内的速度分量只随极角变化。因此只要求出径向速度与周向速度的比，就可把流线方程化为关于 $\ln r$ 的直接积分。

### 稀疏扇内的速度分量

记 $v_r,v_\varphi$ 为速度的径向和周向分量，选取极角 $\varphi$ 的方向使 $v_\varphi>0$。以下用撇号表示对 $\varphi$ 求导。由于流动变量只依赖 $\varphi$，连续性方程和周向欧拉方程分别为

$$
\rho v_r+(\rho v_\varphi)'=0,\qquad
v_\varphi(v_\varphi'+v_r)=-\frac{c^2}{\rho}\rho',
$$

其中 $c$ 是绝热声速，使用了等熵关系 $p'=c^2\rho'$。第一式给出 $v_\varphi'+v_r=-v_\varphi\rho'/\rho$。在扇内 $\rho'\ne 0$，因此 $v_\varphi=c$。径向压强梯度为零，径向欧拉方程给出 $v_r'=v_\varphi=c$。

令 $c_*$ 为同一伯努利常数下的临界声速，即气体速率等于声速时的声速。理想气体的比焓为 $c^2/(\gamma-1)$，所以

$$
\frac{c^2}{\gamma-1}+\frac{v_r^2+c^2}{2}
=\frac{\gamma+1}{2(\gamma-1)}c_*^2.
$$

令 $a=\sqrt{(\gamma-1)/(\gamma+1)}$，上式即 $c^2+a^2v_r^2=c_*^2$。结合 $v_r'=c$，并以声速状态 $v_r=0$ 的射线为 $\varphi=0$，得到

$$
v_r=\frac{c_*}{a}\sin(a\varphi),\qquad
v_\varphi=c=c_*\cos(a\varphi).
$$

实际的稀疏扇可以只占这个解的一段。

### 流线的积分与形状

流线的切线方向与速度方向一致，因而

$$
\frac{1}{r}\frac{\mathrm dr}{\mathrm d\varphi}
=\frac{v_r}{v_\varphi}
=\frac{1}{a}\tan(a\varphi).
$$

积分得

$$
\boxed{
r=r_0\left(\cos\left(\sqrt{\frac{\gamma-1}{\gamma+1}}\,\varphi\right)\right)^{-(\gamma+1)/(\gamma-1)}
},
$$

其中 $r_0$ 是随流线而异的长度常数。改变 $r_0$ 只会相对于极点等比例缩放曲线。

设 $\beta$ 为速度相对径向的夹角，$v^2=v_r^2+c^2$。由 $v_r'=c$ 和 $c'=-a^2v_r$ 可得 $\beta'=-c_*^2/v^2$，所以流线切线的方向角 $\varphi+\beta$ 随 $\varphi$ 的变化率为 $1-c_*^2/v^2\ge 0$。在超声速段，曲线沿流向向左弯，而由 $v_\varphi>0$ 可知极点也在流线左侧。因此这族相似曲线凹向共同的极点。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The equation of the streamlines for two-dimensional flow is, in polar coordinates, $dr/v_{r} = rd\phi/v_{\phi}$ . Substituting (109.12) and (109.13) and integrating, we obtain

$$
r = r _ {0} \cos^ {- (\gamma + 1) / (\gamma - 1)} \sqrt {[ (\gamma - 1) / (\gamma + 1) ]} \phi .
$$

These streamlines form a family of similar curves concave toward the origin, which is the centre of similarity.

---
