## 题面

> [中文第 2 卷 · §72 · 第 2 题 · 原书 PDF 第 230 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s72-problems.tex)

求局域电荷体系通过电磁波的电偶极辐射损失角动量的速率。采用高斯单位制和长波偶极近似，即源的尺度 $a$ 远小于特征波长 $\lambda$。用远处球面上的场计算角动量通量。

## 解答

### 解题思路

球面上的角动量通量由麦克斯韦应力给出，其中只有切向应力产生力矩。纯横向的 $1/R_0$ 辐射场给不出这一应力，必须将它与 $1/R_0^2$ 的径向场配对。

### 从应力张量求向外通量

令 $\mathbf n$ 为半径 $R_0$ 的球面的外法向，$\mathrm d\Omega$ 为立体角元。高斯单位制下的麦克斯韦应力张量为

$$
\sigma_{ij}=\frac1{4\pi}\left(E_iE_j+H_iH_j
-\frac12\delta_{ij}(E^2+H^2)\right).
$$

向外的动量通量密度为 $-\boldsymbol\sigma\cdot\mathbf n$。取力臂 $R_0\mathbf n$，再乘面积元 $R_0^2\mathrm d\Omega$，得到电荷体系因辐射而产生的角动量变化率

$$
\left.\frac{\mathrm d\mathbf M}{\mathrm dt}\right|_{\mathrm{rad}}
=\frac{R_0^3}{4\pi}\int
\left[
(\mathbf n\times\mathbf E)(\mathbf n\cdot\mathbf E)
+(\mathbf n\times\mathbf H)(\mathbf n\cdot\mathbf H)
\right]\mathrm d\Omega.
$$

这里以向外通量的负值记体系的辐射变化率。应力中的各向同性项沿球面法向，力矩为零。

### 保留径向感应场并积分

设 $\mathbf d$ 为电偶极矩，以下各源量均取 $t'=t-R_0/c$。在偶极近似下，电场的 $1/R_0$ 和 $1/R_0^2$ 项为

$$
\mathbf E=
\frac{\mathbf n\times(\mathbf n\times\ddot{\mathbf d})}{c^2R_0}
+\frac{3\mathbf n(\mathbf n\cdot\dot{\mathbf d})-\dot{\mathbf d}}{cR_0^2}
+O(R_0^{-3}).
$$

第一项是横向辐射场，第二项来自对推迟偶极势中的 $1/R_0$ 和推迟时刻分别微分。偶极磁场由 $\nabla\times[\dot{\mathbf d}(t')/(cR_0)]$ 得到，因而 $\mathbf n\cdot\mathbf H=0$。给定材料中的脚注所指的非零径向磁场来自超出电偶极近似的高阶项。计算通量所需的两个电场因子为

$$
\mathbf n\cdot\mathbf E=\frac{2\,\mathbf n\cdot\dot{\mathbf d}}{cR_0^2}
 +O(R_0^{-3}),
\qquad
\mathbf n\times\mathbf E=-\frac{\mathbf n\times\ddot{\mathbf d}}{c^2R_0}
 +O(R_0^{-2}).
$$

因此在 $R_0\gg\lambda$ 的极限下，

$$
\left.\frac{\mathrm d\mathbf M}{\mathrm dt}\right|_{\mathrm{rad}}
=-\frac{1}{2\pi c^3}
 \int(\mathbf n\times\ddot{\mathbf d})
       (\mathbf n\cdot\dot{\mathbf d})\,\mathrm d\Omega.
$$

利用 $\int n_i n_j\,\mathrm d\Omega=(4\pi/3)\delta_{ij}$，得到

$$
\boxed{\displaystyle
\left.\frac{\mathrm d\mathbf M}{\mathrm dt}\right|_{\mathrm{rad}}
=-\frac{2}{3c^3}\dot{\mathbf d}\times\ddot{\mathbf d}.}
$$

向外辐射的角动量通量取相反符号。转录中的积分和末式把叉积误写成了点积，按应力力矩的指标结构 $\epsilon_{ijk}n_j\ddot d_k n_\ell\dot d_\ell$ 可恢复。对线性振子 $\mathbf d=\mathbf d_0\cos\omega t$，$\dot{\mathbf d}$ 与 $\ddot{\mathbf d}$ 共线，角动量通量处处随时间为零。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：按照（32.9），电磁场角动量流密度由四维张量 $x^{i}T^{kl}-x^{k}T^{il}$ 的空间分量给出。变到三维符号，我们引入分量为 $e_{\alpha\beta\gamma}M^{\beta\gamma}/2$ 的三维角动量矢量；流密度由如下三维张量给出

$$
- \frac {1}{2} e _ {\alpha \beta \gamma} (x _ {\beta} \sigma_ {\gamma \delta} - x _ {\gamma} \sigma_ {\beta \delta}) = - e _ {\alpha \beta \gamma} x _ {\beta} \sigma_ {\gamma \delta},
$$

式中 $\sigma_{\alpha\beta} \equiv -T^{\alpha\beta}$ 是三维电磁场应力张量（按照常用的三维符号，我们将所有指标写成下标）。体系在单位时间内的总角动量损失，等于穿过半径 $R_{0}$ 球面的辐射场的角动量流：

$$
\frac {\mathrm{d} M _ {\alpha}}{\mathrm{d} t} = \oint e _ {\alpha \beta \gamma} x _ {\beta} \sigma_ {\gamma \delta} n _ {\delta} \mathrm{d} f,
$$

式中 $\mathrm{df} = R_0^2\mathrm{do}$ ， $\pmb{n}$ 是 $R_{0}$ 方向的单位矢量.从（33.3）用张量 $\sigma_{\alpha \beta}$ ，我们得到：

$$
\frac {\mathrm{d} \pmb {M}}{\mathrm{d} t} = \frac {R _ {0} ^ {3}}{4 \pi} \int \{(\pmb {n} \times \pmb {E}) (\pmb {n} \cdot \pmb {E}) + (\pmb {n} \times \pmb {H}) (\pmb {n} \cdot \pmb {H}) \} \mathrm{d} o.\tag{1}
$$

将这个式子应用于体系远距离处的辐射场，不过，绝不能只保留到 $\sim 1 / R_0$ 的项；在这个近似下 $\pmb{n} \cdot \pmb{E} = \pmb{n} \cdot \pmb{H} = 0$ ，以至被积式为零。这些项（由(67.5)和(67.6)给出）只有对于计算因子 $\pmb{n} \times \pmb{E}$ 和 $\pmb{n} \times \pmb{H}$ 才是足够的；纵场分量 $\pmb{n} \cdot \pmb{E}$ 和 $\pmb{n} \cdot \pmb{H}$ 来自 $\sim 1 / R_0^2$ 的项（其结果是，(1)中的被积式变为 $\sim 1 / R_0^3$ 而距离 $R_0$ 自然就不出现在答案中了）。在偶极近似中 $\lambda \gg a$ ，我们必须将含有附加因子 $\sim \lambda / R_0$ 或 $\sim a / R_0$ 的项（相对于(67.5)和(67.6)）进行区分；只保留前者就够了。这些项可以从(72.3)和(72.5)获得；精确到 $1 / R_0$ 二阶的计算给出①：

$$
\boldsymbol {E} \cdot \boldsymbol {n} = \frac {2}{c R _ {0} ^ {2}} \boldsymbol {n} \cdot \dot {\boldsymbol {d}}, \quad \boldsymbol {H} \cdot \boldsymbol {n} = 0.\tag{2}
$$

将（2）和（67.6）代入（1），我们得到：

$$
\frac {\mathrm{d} M}{\mathrm{d} t} = - \frac {1}{2 \pi c ^ {3}} \int (\boldsymbol {n} \cdot \ddot {\boldsymbol {d}}) (\boldsymbol {n} \cdot \dot {\boldsymbol {d}}) \mathrm{d} o.
$$

最后将被积式写成 $e_{\alpha \beta \gamma}n_{\beta}\ddot{d}_{\gamma}n_{\delta}\dot{d}_{\delta}$ 的形式，并对 $\pmb{n}$ 的方向作平均，我们得到：

$$
\frac {\mathrm{d} M}{\mathrm{d} t} = - \frac {2}{3 c ^ {3}} \dot {\boldsymbol {d}} \cdot \ddot {\boldsymbol {d}},\tag{3}
$$

我们注意到，对于线性振子 $(\pmb{d} = \pmb{d}_0\cos \omega t$ ，振幅 $d_0$ 为实数），(3)式为零：在辐射中没有角动量损失.

原书脚注

① 仅当包含 $a / R_0$ 的较高阶项时，才会得到非零的 $\pmb{n} \cdot \pmb{H}$ 值.

---
