## 题面

> [中文第 7 卷 · §19 · 第 6 题 · 原书 PDF 第 99 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 6 题 · 原书 PDF 第 98 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

一根圆截面杆受到均匀扭转，单位长度上的扭转角为 $\tau$，杆的中心线弯成圆柱螺旋线。求维持这一状态所需施加在杆两端的力和力矩。

## 解答

### 解题思路

圆截面杆的内力矩是弯曲力矩与沿切线的扭转力矩之和。先由螺旋线的切线及其导数算出这两项，再用力矩平衡从内力矩沿弧长的变化求出恒定内力。

### 螺旋线的内力矩

取 $z$ 轴沿螺旋线所在圆柱的轴线。设圆柱半径为 $R$，切线与垂直于 $z$ 轴的平面所成的有向角为 $\alpha$。若方位角为 $\varphi$，则

$$
x=R\cos\varphi,\quad y=R\sin\varphi,\quad
z=R\varphi\tan\alpha,\qquad
h=2\pi R\tan\alpha,
$$

其中 $h$ 为有向螺距，弧长 $l$ 随 $\varphi$ 增大，且 $dl=R\,d\varphi/\cos\alpha$。以 $\mathbf e_r,\mathbf e_\varphi,\mathbf e_z$ 表示柱坐标单位矢量，得到

$$
\mathbf t=\cos\alpha\,\mathbf e_\varphi+\sin\alpha\,\mathbf e_z,\qquad
\frac{d\mathbf t}{dl}=-\frac{\cos^2\alpha}{R}\mathbf e_r.
$$

设 $EI$ 为弯曲刚度，$C$ 为扭转刚度。由 $\mathbf M=EI\,\mathbf t\times d\mathbf t/dl+C\tau\mathbf t$ 得

$$
\begin{aligned}
M_r&=0,\\
M_\varphi&=C\tau\cos\alpha-\frac{EI}{R}\cos^2\alpha\sin\alpha,\\
M_z&=C\tau\sin\alpha+\frac{EI}{R}\cos^3\alpha.
\end{aligned}
$$

$M_\varphi$ 和 $M_z$ 是常量，但 $\mathbf e_\varphi$ 随截面位置转动，所以 $\mathbf M$ 随弧长变化。

### 轴向力与两端载荷

由 $d\mathbf e_\varphi/dl=-(\cos\alpha/R)\mathbf e_r$ 和截面平衡方程得

$$
\frac{d\mathbf M}{dl}=-\frac{\cos\alpha}{R}M_\varphi\mathbf e_r
=\mathbf F\times\mathbf t.
$$

$\mathbf F=(M_\varphi/R)\mathbf e_z$ 满足此式。杆身无外力，故 $\mathbf F$ 必为一个恒矢量。若再加一个恒矢量，它必须同时平行于各处的切线，而螺旋线的切线方向随位置变化，故附加矢量只能为零。于是

$$
\boxed{
F_z=\frac{C\tau}{R}\cos\alpha
-\frac{EI}{R^2}\cos^2\alpha\sin\alpha,\qquad
M_\varphi=RF_z,\qquad
M_z=C\tau\sin\alpha+\frac{EI}{R}\cos^3\alpha.
}
$$

给定材料的轴向力公式把扭转项写成了 $(C\tau/R)\sin\alpha$。扭转力矩沿切线，其方位分量是 $C\tau\cos\alpha$；因此由 $M_\varphi=RF_z$ 得到的轴向力扭转项也必须含 $\cos\alpha$。例如在 $\alpha=0$ 的圆弧极限，扭转力矩仍沿不断转向的圆周切线，此时需要 $F_z=C\tau/R$ 才能满足力矩平衡。

若杆的两端为 $l=0$ 和 $l=L$，则在 $L$ 端施加 $\mathbf F$ 与 $\mathbf M(L)$，在 $0$ 端施加 $-\mathbf F$ 与 $-\mathbf M(0)$。两端力偶中的方位分量分别沿各端所在位置的 $\mathbf e_\varphi$ 取向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $R$ be the radius of the cylinder on whose surface the spiral lies (and along whose axis we take the $z$ -direction) and $\alpha$ the angle between the tangent to the spiral and a plane perpendicular to the $z$ -axis; the pitch $h$ of the spiral is related to $\alpha$ and $R$ by $h = 2\pi R \tan \alpha$ . The equation of the spiral is $x = R \cos \phi$ , $y = R \sin \phi$ , $z = \phi R \tan \alpha$ , where $\phi$ is the angle of rotation about the $z$ -axis. The element of length is $dl = (R / \cos \alpha)d\phi$ . Substituting these expressions in (19.7), we calculate the components of the vector $\mathbf{M}$ , and then the force $\mathbf{F}$ from formula (19.3); $\mathbf{F}$ is constant everywhere on the rod. The result is that the force $\mathbf{F}$ is parallel to the $z$ -axis and its magnitude is $F = F_z = (C\tau / R)\sin \alpha - (EI / R^2)\cos^2\alpha \sin \alpha$ . The moment $\mathbf{M}$ has a $z$ -component $M_z = C\tau \sin \alpha + (EI / R)\cos^3\alpha$ and a $\phi$ -component, along the tangent to the cross-section of the cylinder, $M_\phi = FR$ .

---
