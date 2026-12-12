## 题面

> [中文第 7 卷 · §44 · 第 1 题 · 原书 PDF 第 215 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s44-problems.tex)

一层厚度为 $h$ 的层状相液晶具有两个平行于液晶层面的平面边界。沿垂直于层面的 $z$ 轴均匀拉伸液晶，求发生横向调制失稳的临界拉伸量。两平面边界固定在拉伸后的位置，因而扰动在边界上为零。（W. Helfrich，1971）

## 解答

### 解题思路

横向起伏使层面倾斜，可以释放一部分预先储存的拉伸能，同时又要付出弯曲能。把弹性能展开到起伏振幅的二阶，找出哪个允许的波数最先使二阶能量降到零。

### 拉伸态附近的二阶弹性能

以液晶层的中面为 $z=0$，用 $u$ 表示液晶层沿 $z$ 方向的位移。均匀拉伸对应 $u=\gamma z$，其中 $\gamma>0$ 是相对伸长。记 $M=\rho_0 B'$ 为层间伸缩模量，$K_1$ 为层的弯曲弹性常数。由于层内各向同性，可以把横向波矢取在 $x$ 方向。

在小应变、长波弹性近似下，层间伸缩应变为 $\partial_z u-\tfrac12(\partial_x u)^2$。这个倾斜项可由层面方程 $z-u=\text{常数}$ 看出：局部法向层距与 $|\nabla(z-u)|$ 成反比，横向斜率会减小法向层距。保留所需阶数的弹性能密度为

$$
F=\frac{M}{2}
\left[\partial_z u-\frac12(\partial_xu)^2\right]^2
+\frac{K_1}{2}(\partial_x^2u)^2.
$$

令 $u=\gamma z+w(x,z)$，其中 $w(x,\pm h/2)=0$。将 $F$ 展开到 $w$ 的二阶，一阶项 $M\gamma\,\partial_z w$ 对 $z$ 的积分由边界条件消去。每单位 $y$ 方向长度的二阶能量变化为

$$
\Delta E^{(2)}
=\frac12\int \mathrm dx\,\mathrm dz\,
\left[
M(\partial_z w)^2
-M\gamma(\partial_x w)^2
+K_1(\partial_x^2w)^2
\right].
$$

中间项为负，定量体现了层面倾斜对预拉伸能的释放。

### 最先失稳的模式

取满足两端固定条件的模态

$$
w=a\sin\!\left[\frac{n\pi}{h}\left(z+\frac h2\right)\right]\cos(k_xx),
\qquad
k_z=\frac{n\pi}{h},\qquad n=1,2,\ldots .
$$

这组厚度方向的本征函数同时包含关于中面的偶模和奇模。若用 $\cos(k_z z)$ 表示厚度方向的形状，则只有奇数 $n$ 满足边界条件。对一个横向周期及整个厚度积分后，二阶能量的符号由下式决定

$$
M k_z^2-M\gamma k_x^2+K_1k_x^4.
$$

$k_x=0$ 时能量始终为正。对于 $k_x\ne0$，给定 $k_z$ 的模态达到临界时满足

$$
\gamma=\frac{k_z^2}{k_x^2}+\frac{K_1}{M}k_x^2.
$$

层面横向无界时，$k_x$ 可连续取值。令 $\ell=\sqrt{K_1/M}$，对 $k_x^2$ 求极小值得

$$
k_x^2=\frac{k_z}{\ell},
\qquad
\gamma_{\mathrm{cr}}(n)=2\ell k_z.
$$

因此最先失稳的是 $n=1$ 的模态，临界相对伸长和相应的横向波数为

$$
\boxed{
\gamma_{\mathrm{cr}}=\frac{2\pi}{h}
\sqrt{\frac{K_1}{\rho_0 B'}},
\qquad
k_{\mathrm{cr}}^2=\frac{\pi}{h}
\sqrt{\frac{\rho_0 B'}{K_1}}.
}
$$

若用两边界间距的增量表示，临界伸长为 $\Delta h_{\mathrm{cr}}=h\gamma_{\mathrm{cr}}=2\pi\ell$。所给材料末行的 $k_{\mathrm{cr}}$ 与其上方的稳定性条件不一致。由临界模态的二阶能量对 $k_x^2$ 取极小，必须有 $k_{\mathrm{cr}}=\sqrt{\pi/(h\ell)}$。这也给出了小应变近似的适用条件 $\gamma_{\mathrm{cr}}\ll1$，即 $h\gg 2\pi\ell$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:均匀拉伸表明形变 $u=\gamma z$ ，其中 $\gamma>0$ 。为了研究稳定性，我们令 $u=\gamma z+\delta u(x,z)$ ，其中 $\delta u$ 为满足边界条件 $z=\pm h/2$ 时 $\delta u=0(xy$ 平面选在液晶层中间）的小扰动。准确到二阶项，沿 y 轴单位长度的总扰动弹性能为：

$$
\int \delta F _ {\mathrm{d}} \mathrm{d} x \mathrm{d} z = \frac {1}{2} \int \left\{B ^ {\prime} \rho_ {0} \left(\frac {\partial \delta u}{\partial z}\right) ^ {2} - B ^ {\prime} \rho_ {0} \gamma \left(\frac {\partial \delta u}{\partial x}\right) ^ {2} + K _ {1} \left(\frac {\partial^ {2} \delta u}{\partial x ^ {2}}\right) ^ {2} \right\} \mathrm{d} x \mathrm{d} z\tag{1}
$$

(式中原有的含 $\gamma\partial\delta u/\partial z$ 的项在对 dz 积分时因边界条件而为零).

我们考虑形如

$$
\delta u = \text { const } \cdot \cos k _ {z} z \cdot \cos k _ {x} x, \quad k _ {z} = \pi n / h, \quad n = 1, 2, \dots
$$

的扰动(层状结构的横向调制). 层状结构的稳定性条件是能量表达式(1)为正. 将被积函数中所有 $\sin^{2}, \cos^{2}$ 因子均用其平均值 1/2 代替, 我们得到形为

$$
B ^ {\prime} \rho_ {0} (k _ {z} ^ {2} - \gamma k _ {x} ^ {2}) + K _ {1} k _ {x} ^ {4} > 0
$$

的稳定性条件. 随着 $\gamma$ 增大, 稳定性的边界由以上不等式左端的三项式出现 $k_{x}^{2}$ 的实根来确定 ( $k_{x}$ 取复数值不满足在全 $xy$ 平面上扰动有限的条件). 首先出现 $k_{x}^{2}$ 实根的是 $n = 1$ 的扰动. 对于此一扰动, 我们得到的临界拉伸 $\gamma_{\mathrm{cr}}$ 和相应的 $k_{x} = k_{\mathrm{cr}}$ ②为

$$
\gamma_ {\mathrm{cr}} = \frac {2 \pi}{h} \left(\frac {K _ {1}}{\rho_ {0} B ^ {\prime}}\right) ^ {1 / 2}, \quad k _ {\mathrm{cr}} = \frac {\pi}{4} \left(\frac {\rho_ {0} B ^ {\prime}}{K _ {1}}\right) ^ {1 / 2}.
$$

---
