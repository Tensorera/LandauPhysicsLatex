## 题面

> [中文第 7 卷 · §7 · 第 6 题 · 原书 PDF 第 35 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 6 题 · 原书 PDF 第 32 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

一均匀各向同性实心球受到非均匀加热，球内温度按球对称分布。求其形变。设球的半径为 $R$，球面无外加面力。将球在某一参考温度下均匀受热的状态取作未变形状态，温差记为 $T(r)$。可取球面温度为参考温度，此时 $T(R)=0$。

## 解答

### 解题思路

温度梯度通过热弹性平衡方程决定体积应变随半径的变化。先积分求出径向位移，再用球面的零径向应力确定其中均匀胀缩的部分。

### 热弹性平衡与积分

设 $\alpha$ 为体膨胀系数，自由均匀升温 $T$ 时，每个方向的应变均为 $\alpha T/3$。记 $\lambda,\mu$ 为拉梅常数，$K=\lambda+2\mu/3$ 为体积模量，$M=\lambda+2\mu$，$\nu$ 为泊松比。令 $e=\nabla\cdot\mathbf u$，热弹性本构关系为

$$
\sigma_{ij}=2\mu\varepsilon_{ij}+(\lambda e-K\alpha T)\delta_{ij}.
$$

球对称位移 $\mathbf u=u(r)\mathbf e_r$ 无旋，无体力平衡方程化为 $M e'=K\alpha T'$。于是

$$
e=\beta T+c,\qquad
\beta=\frac{K\alpha}{M}=\frac{\alpha(1+\nu)}{3(1-\nu)}.
$$

由 $(r^2u)'=r^2e$ 从球心起积分。球心处位移有限，排除了 $1/r^2$ 项，故

$$
u(r)=\frac{\beta}{r^2}I(r)+\frac{c}{3}r,\qquad
I(r)=\int_0^r T(s)s^2\,\mathrm ds.
$$

### 自由球面与最终位移

用 $u'=e-2u/r$ 改写径向应力，

$$
\sigma_{rr}
=2\mu u'+\lambda e-K\alpha T
=Me-4\mu\frac{u}{r}-K\alpha T
=Kc-4\mu\beta\frac{I(r)}{r^3}.
$$

这里，局部温度项因 $M\beta=K\alpha$ 而抵消。由 $\sigma_{rr}(R)=0$，得到 $c=4\mu\beta I(R)/(KR^3)$。因此

$$
u(r)=\frac{\alpha(1+\nu)}{3(1-\nu)}
\left[
\frac{1}{r^2}\int_0^r T(s)s^2\,\mathrm ds
+\frac{2(1-2\nu)}{1+\nu}\frac{r}{R^3}
\int_0^R T(s)s^2\,\mathrm ds
\right].
$$

式中第一个积分取到所考察的半径 $r$，第二个积分取遍整个球的半径范围。球面膨胀量可写成 $u(R)=\alpha R\langle T\rangle/3$，其中 $\langle T\rangle=3I(R)/R^3$ 是球内体积平均温差。公式也适用于相对于其他统一参考温度定义的 $T$。例如 $T(r)=T_*$ 时，给出自由均匀膨胀 $u(r)=\alpha T_*r/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In spherical co-ordinates, equation (7.8) for a purely radial deformation is

$$
\frac {\mathrm{d}}{\mathrm{d} r} \left(\frac {1}{r ^ {2}} \frac {\mathrm{d} (r ^ {2} u)}{\mathrm{d} r}\right) = \alpha \frac {1 + \sigma}{3 (1 - \sigma)} \frac {\mathrm{d} T}{\mathrm{d} r}.
$$

The solution which is finite for r = 0 and satisfies the condition $\sigma_{rr} = 0$ for r = R is

$$
u = \alpha \frac {1 + \sigma}{3 (1 - \sigma)} \left\{\frac {1}{r ^ {2}} \int_ {0} ^ {r} T (r) r ^ {2} d r + \frac {2 (1 - 2 \sigma)}{1 + \sigma} \frac {r}{R ^ {3}} \int_ {0} ^ {R} T (r) r ^ {2} d r \right\}.
$$

The temperature $T(r)$ is measured from the value for which the sphere, if uniformly heated, is regarded as undeformed. In the above formula the temperature in question is taken as that of the outer surface of the sphere, so that $T(R) = 0$ .

---
