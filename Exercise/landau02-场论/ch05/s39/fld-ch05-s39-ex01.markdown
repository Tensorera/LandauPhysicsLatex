## 题面

> [中文第 2 卷 · §39 · 第 1 题 · 原书 PDF 第 120 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s39-problems.tex) / [英文第 2 卷 · §39 · 第 1 题 · 原书 PDF 第 107 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch05-ex-s39-problems.tex)

求一个电荷在排斥的库仑场 $U(r)=\alpha/r$（$\alpha>0$）中飞行时的偏转角。

## 解答

### 解题思路

由相对论能量守恒写出径向动量，再用角动量守恒把径向运动换成极角积分。从最近点积分到无穷远，所得角度由轨道对称性决定入射与出射速度的夹角。

### 从守恒量得到偏转角积分

设粒子质量为 $m$，无穷远处的速率、动量大小分别为 $v$、$p$，守恒的总能量为 $\mathcal E=\sqrt{m^2c^4+p^2c^2}$，角动量大小为 $M$。由相对论能量关系，

$$
\mathcal E=\sqrt{m^2c^4+c^2\left(p_r^2+\frac{M^2}{r^2}\right)}+\frac{\alpha}{r}.
$$

令 $u=1/r$，平方并整理得

$$
p_r^2=p^2-2qu-Bu^2,\qquad
q=\frac{\mathcal E\alpha}{c^2},\qquad
B=M^2-\frac{\alpha^2}{c^2}.
$$

取最近点的极角为零，出射段上 $p_r>0$。径向速度和切向速度与相应动量分量的比值相同，因此 $\mathrm d\varphi/\mathrm dr=M/(r^2p_r)$。设 $u_{\rm m}$ 对应最近点，即沿入射方向从 $u=0$ 遇到的第一个 $p_r=0$ 的点，则出射渐近方向的极角为

$$
\varphi_0=M\int_0^{u_{\rm m}}\frac{\mathrm du}{\sqrt{p^2-2qu-Bu^2}}.
$$

入射和出射的两条渐近射线相对于最近点方向的极角分别为 $-\varphi_0$、$\varphi_0$。入射速度指向散射中心一侧，出射速度指向远方，因此两速度的夹角为 $\chi=\pi-2\varphi_0$。材料中的英文释义把两条渐近射线所夹的角写成了 $\varphi_0$，这里应为 $2\varphi_0$。

### 计算偏转角

当 $B>0$ 时，配方得

$$
p^2-2qu-Bu^2=\frac{q^2+Bp^2-(q+Bu)^2}{B}.
$$

以 $q+Bu$ 为积分变量，其上限为 $\sqrt{q^2+Bp^2}$，所以

$$
\varphi_0
=\frac{M}{\sqrt B}
\left(\frac{\pi}{2}-\arcsin\frac{q}{\sqrt{q^2+Bp^2}}\right)
=\frac{M}{\sqrt B}\arctan\frac{p\sqrt B}{q}.
$$

利用 $v=pc^2/\mathcal E$，得到

$$
\boxed{
\chi=\pi-\frac{2cM}{\sqrt{c^2M^2-\alpha^2}}
\arctan\frac{v\sqrt{c^2M^2-\alpha^2}}{c\alpha},
\qquad cM>\alpha.
}
$$

排斥势在较小角动量下仍可使粒子折返。若 $B=0$，积分上限为 $u_{\rm m}=p^2/(2q)$，直接积分给出 $\varphi_0=Mp/q$，故 $\chi=\pi-2v/c$。若 $B<0$，令 $b=-B>0$，则

$$
p^2-2qu+bu^2=\frac{(q-bu)^2-(q^2-bp^2)}{b},
\qquad
q^2-bp^2=\alpha^2m^2+M^2p^2>0.
$$

用 $q-bu$ 积分，下限与上限分别对应 $q$ 和 $\sqrt{q^2-bp^2}$，于是

$$
\varphi_0
=\frac{M}{\sqrt b}\operatorname{arcosh}\frac{q}{\sqrt{q^2-bp^2}}
=\frac{M}{\sqrt b}\operatorname{artanh}\frac{p\sqrt b}{q}.
$$

因此

$$
\boxed{
\chi=\pi-\frac{2cM}{\sqrt{\alpha^2-c^2M^2}}
\operatorname{artanh}\frac{v\sqrt{\alpha^2-c^2M^2}}{c\alpha},
\qquad cM<\alpha.
}
$$

两侧结果在 $cM=\alpha$ 处连续。$M=0$ 对应正面入射，粒子沿原路折返，$\chi=\pi$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The angle of deflection $\chi$ equals $\chi = \pi - 2\phi_{0}$ , where $\phi_{0}$ is the angle between the two asymptotes of the trajectory (39.4). We find

$$
\chi = \pi - \frac {2 c M}{\sqrt {c ^ {2} M ^ {2} - a ^ {2}}} \tan^ {- 1} \left(\frac {v \sqrt {c ^ {2} M ^ {2} - a ^ {2}}}{c a}\right),
$$

where v is the velocity of the charge at infinity.

[Source: The Classical Theory of Fields, §39, Problem 1, English PDF p. 107.]

---
