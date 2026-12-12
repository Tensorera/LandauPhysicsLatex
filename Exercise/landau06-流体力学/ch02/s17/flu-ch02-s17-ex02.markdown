## 题面

> [中文第 6 卷 · §17 · 第 2 题 · 原书 PDF 第 74 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex) / [英文第 6 卷 · §17 · 第 2 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch02-ex-s17-problems.tex)

求椭圆截面直管中的流动。设椭圆的两条半轴为 $a$ 和 $b$，管壁静止。在定常压差驱动下，求充分发展流动的速度分布和流量。

## 解答

### 解题思路

椭圆壁面满足 $y^2/a^2+z^2/b^2=1$，所以可把轴向速度写成与 $1-y^2/a^2-z^2/b^2$ 成正比的二次函数。这个形式自动满足无滑移条件，其拉普拉斯算子是常量，正好可用来匹配恒定压强梯度。

### 椭圆截面上的速度分布

取 $x$ 轴沿管道指向出口，$y$、$z$ 轴分别沿椭圆的两条半轴。设管长为 $l$，入口到出口的压降为 $\Delta p>0$，动力黏度为 $\eta$。轴向速度 $v(y,z)$ 与 $x$ 无关，且横向速度为零，因此轴向动量方程为

$$
\eta(\partial_y^2+\partial_z^2)v
=\frac{dp}{dx}=-\frac{\Delta p}{l}.
$$

设

$$
v=C\left(1-\frac{y^2}{a^2}-\frac{z^2}{b^2}\right),
$$

其中 $C$ 是截面中心的速度。该式在管壁上为零。取二阶导数后，动量方程成为

$$
-2\eta C\left(\frac1{a^2}+\frac1{b^2}\right)=-\frac{\Delta p}{l}.
$$

所以轴向速度为

$$
\boxed{
v(y,z)=\frac{\Delta p}{2\eta l}\frac{a^2b^2}{a^2+b^2}
\left(1-\frac{y^2}{a^2}-\frac{z^2}{b^2}\right).
}
$$

### 体积流量与质量流量

作变量代换 $y=as\cos\theta$、$z=bs\sin\theta$，其中 $0\le s\le1$、$0\le\theta<2\pi$。这样速度为 $C(1-s^2)$，面积元为 $ab\,s\,ds\,d\theta$。对截面积分得到

$$
Q_V=abC\int_0^{2\pi}d\theta\int_0^1(1-s^2)s\,ds
=\frac{\pi abC}{2}.
$$

代入 $C$，体积流量为

$$
\boxed{Q_V=\frac{\pi\Delta p}{4\eta l}\frac{a^3b^3}{a^2+b^2}.}
$$

若液体密度为 $\rho$，运动黏度为 $\nu=\eta/\rho$，则质量流量为

$$
\boxed{Q_m=\rho Q_V=\frac{\pi\Delta p}{4\nu l}\frac{a^3b^3}{a^2+b^2}.}
$$

题后给出的含 $\nu$ 的式子对应质量流量。令 $a=b=R$，速度分布化为 $v=\Delta p(R^2-y^2-z^2)/(4\eta l)$，体积流量化为 $\pi\Delta p R^4/(8\eta l)$，与圆管流动一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution of equation (17.7) in the form $v = Ay^{2} + Bz^{2} + C$ . The constants A, B, C are determined from the requirement that this expression must satisfy the boundary condition v = 0 on the circumference of the ellipse (i.e. $Ay^{2} + Bz^{2} + C = 0$ must be the same as the equation $y^{2}/a^{2} + z^{2}/b^{2} = 1$ , where a and b are the semi-axes of the ellipse). The result is

$$
v = \frac {\Delta p}{2 \eta l} \frac {a ^ {2} b ^ {2}}{a ^ {2} + b ^ {2}} \left(1 - \frac {y ^ {2}}{a ^ {2}} - \frac {z ^ {2}}{b ^ {2}}\right).
$$

<!-- Source PDF p. 66 -->

The discharge is

$$
Q = \frac {\pi \Delta p}{4 v l} \frac {a ^ {3} b ^ {3}}{a ^ {2} + b ^ {2}}.
$$

---
