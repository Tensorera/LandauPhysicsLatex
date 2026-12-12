## 题面

> [中文第 8 卷 · §91 · 第 1 题 · 原书 PDF 第 411 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s91-problems.tex) / [英文第 8 卷 · §91 · 第 1 题 · 原书 PDF 第 332 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s91-problems.tex)

试求沿矩形截面波导传播的各模式的横向波数 $\varkappa$ 和衰减系数。矩形两边长分别为 $a,b$，取 $z$ 轴沿波导。先按理想导体壁确定模式，再计算器壁有限电导引起的一阶衰减。波导内为真空。写出横向场分布时略去共同因子 $\exp[i(k_z z-\omega t)]$。

## 解答

### 解题思路

先对纵向场 $E_z$ 或 $H_z$ 解截面上的本征值问题。计算衰减时，用理想壁模式求轴向输运功率，再用壁上的切向磁场求每单位长度的耗散，以两者的比值确定场振幅的衰减。

### 横向波数和截止频率

采用高斯单位制，记 $k=\omega/c$，$\varkappa^2=k^2-k_z^2$。设 $\nabla_\perp$ 为横截面内的梯度。$E$ 波是横磁波，$H_z=0$，取 $\psi=E_z$。$H$ 波是横电波，$E_z=0$，取 $\psi=H_z$。从无源波动方程得到 $(\nabla_\perp^2+\varkappa^2)\psi=0$。理想壁上 $E_z$ 为切向分量，所以 $E$ 波满足 $E_z=0$。对 $H$ 波，横向电场正比于 $\hat{\mathbf z}\times\nabla_\perp H_z$，故壁上的切向电场为零等价于 $\partial_n H_z=0$。

在 $0\le x\le a$、$0\le y\le b$ 上分离变量，记 $k_x=n_1\pi/a$、$k_y=n_2\pi/b$。两组纵向场为

$$
\begin{aligned}
E_z&=A\sin k_xx\,\sin k_yy, & n_1,n_2&\ge 1,\\
H_z&=A\cos k_xx\,\cos k_yy, & n_1,n_2&\ge 0,\quad (n_1,n_2)\ne(0,0).
\end{aligned}
$$

双零指标只给出常量纵向函数。若 $\varkappa=0$，将法拉第方程的纵向分量在截面积分，壁上切向电场为零要求 $\int H_z\,dA=0$，故这个常量也为零。矩形截面为单连通区域，若两个纵向分量都为零，横向电场的势函数满足拉普拉斯方程且整个边界等势，也只能给出零场。允许的横向波数为

$$
\boxed{\displaystyle
\varkappa^2=k_x^2+k_y^2
=\pi^2\left(\frac{n_1^2}{a^2}+\frac{n_2^2}{b^2}\right)}.
$$

传播要求 $k_z=\sqrt{k^2-\varkappa^2}>0$，截止角频率为 $c\varkappa$。若 $a>b$，最低截止对应 $H_{10}$，$\varkappa_{\min}=\pi/a$。若 $b>a$，对应 $H_{01}$，$\varkappa_{\min}=\pi/b$。若 $a=b$，两者具有相同的最低截止频率。

### 功率与壁面损耗

将 $\partial_z=ik_z$ 代入两条麦克斯韦旋度方程，消去横向分量中的一个，得到

$$
\begin{aligned}
E\text{ 波}:\qquad
\mathbf E_\perp&=\frac{ik_z}{\varkappa^2}\nabla_\perp E_z,&
\mathbf H_\perp&=\frac{ik}{\varkappa^2}\hat{\mathbf z}\times\nabla_\perp E_z,\\
H\text{ 波}:\qquad
\mathbf H_\perp&=\frac{ik_z}{\varkappa^2}\nabla_\perp H_z,&
\mathbf E_\perp&=-\frac{ik}{\varkappa^2}\hat{\mathbf z}\times\nabla_\perp H_z .
\end{aligned}
$$

轴向平均功率 $P$ 由 $(c/8\pi)\operatorname{Re}(\mathbf E_\perp\times\mathbf H_\perp^*)_z$ 对截面积分得到。两类边界条件都使分部积分的边界项为零，故 $\int|\nabla_\perp\psi|^2\,dA=\varkappa^2\int|\psi|^2\,dA$，从而

$$
P=\frac{c}{8\pi}\frac{k k_z}{\varkappa^2}\int|\psi|^2\,dA.
$$

记 $\zeta'=\operatorname{Re}\zeta$ 为高斯单位制下表面阻抗的实部，$\mathbf H_t$ 为器壁的切向磁场。每单位长度的平均耗散是 $Q=(c/8\pi)\zeta'\oint|\mathbf H_t|^2\,dl$。若场振幅按 $e^{-\alpha z}$ 衰减，则 $-dP/dz=2\alpha P=Q$。因此在弱损耗近似下

$$
\alpha=\frac{\zeta'\varkappa^2}{2k k_z}\,
\frac{\oint|\mathbf H_t|^2\,dl}{\int|\psi|^2\,dA}.
$$

### $E$ 波的衰减

壁面上 $|\mathbf H_t|^2=(k^2/\varkappa^4)|\partial_n E_z|^2$。两条 $x$ 壁的法向导数平方积分合计 $|A|^2k_x^2 b$，两条 $y$ 壁合计 $|A|^2k_y^2 a$。截面积分为 $\int|E_z|^2\,dA=|A|^2ab/4$，所以

$$
\boxed{\displaystyle
\alpha_E=\frac{2\omega\zeta'}{c\varkappa^2 k_z ab}
(k_x^2b+k_y^2a)}.
$$

英文转录在此式分母写成 $k_x$，功率积分明确给出的是轴向波数 $k_z$。

### $H$ 波的衰减

壁上的两个磁场分量分别沿 $z$ 方向和沿截面边界，因而

$$
|\mathbf H_t|^2=|H_z|^2+\frac{k_z^2}{\varkappa^4}|\partial_s H_z|^2,
$$

其中 $\partial_s$ 是沿截面边界的切向导数。当 $n_1,n_2$ 均非零时，两条 $x$ 壁总长为 $2b$，$H_z$ 在其上按 $\cos k_yy$ 变化，给出 $\oint_{x\text{ 壁}}|H_z|^2dl=|A|^2 b$ 和 $\oint_{x\text{ 壁}}|\partial_s H_z|^2dl=|A|^2 b k_y^2$。两条 $y$ 壁上按 $\cos k_xx$ 变化，相应积分为 $|A|^2a$ 和 $|A|^2a k_x^2$。再用 $\int |H_z|^2dA=|A|^2ab/4$，得到

$$
\boxed{\displaystyle
\alpha_{H_{n_1n_2}}
=\frac{2c\varkappa^2\zeta'}{\omega k_zab}
\left[a+b+\frac{k_z^2}{\varkappa^4}(a k_x^2+b k_y^2)\right],
\qquad n_1,n_2\ge1}.
$$

对 $H_{n_1 0}$，$H_z=A\cos k_xx$ 在两条 $x$ 壁上为常量，沿壁导数为零。两条 $y$ 壁上的 $|H_z|^2$ 和 $|\partial_s H_z|^2$ 积分之和分别为 $|A|^2a$ 和 $|A|^2\varkappa^2a$。于是壁面积分为 $|A|^2[2b+a(1+k_z^2/\varkappa^2)]$，截面积分为 $|A|^2ab/2$。对 $H_{0 n_2}$，常量分布出现在两条 $y$ 壁，壁面积分变为 $|A|^2[2a+b(1+k_z^2/\varkappa^2)]$，截面积分仍为 $|A|^2ab/2$。利用 $k_z^2+\varkappa^2=k^2$ 化简得

$$
\boxed{\begin{aligned}
\alpha_{H_{n_1 0}}&=\frac{\omega\zeta'}{c k_z ab}
 \left(a+\frac{2\varkappa^2}{k^2}b\right), &\varkappa&=\frac{n_1\pi}{a},\\
\alpha_{H_{0 n_2}}&=\frac{\omega\zeta'}{c k_z ab}
 \left(b+\frac{2\varkappa^2}{k^2}a\right), &\varkappa&=\frac{n_2\pi}{b}.
\end{aligned}}
$$

这些衰减系数的量纲为长度的倒数。它们适用于 $k_z>0$ 且壁损耗可作小扰动的传播模。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In $E$ waves $\dagger$ $E_z = \text{constant} \times \sin k_x x \sin k_y y$ , where $k_x = n_1 \pi / a$ , $k_y = n_2 \pi / b$ , with $n_1$ and $n_2$ positive integers $\geqslant 1$ . In $H$ waves $H_1 = \text{constant} \times \cos k_x x \cos k_y y$ , and one of $n_1$ and $n_2$ may be zero. In both types of wave $\kappa^2 = k_x^2 + k_y^2 = \pi^2 (n_1^2 / a^2 + n_2^2 / b^2)$ . The smallest value of $\kappa$ corresponds to an $H_{10}$ wave (the suffixes show the values of $n_1$ and $n_2$ ) and is $\kappa_{\min} = \pi / a$ (we assume that $a > b$ ).

The damping coefficients are calculated from formulae (91.12) and (91.13) and are: for $E$ waves

$$
\alpha = 2 \zeta^ {\prime} \omega (k _ {x} ^ {2} b + k _ {y} ^ {2} a) / c \kappa^ {2} k _ {x} a b,
$$

for $H_{n_10}$ waves

$$
\alpha = \frac {\zeta^ {\prime} \omega}{c k _ {s} a b} \bigg (a + \frac {2 \kappa^ {2}}{k ^ {2}} b \bigg),
$$

<!-- Source PDF p. 333 -->

and for $H_{n_1n_2}$ waves $(n_1,n_2\neq 0)$

$$
\alpha = \frac {2 c \kappa^ {2} \zeta^ {\prime}}{\omega k _ {z} a b} \left[ a + b + \frac {k _ {z} ^ {2}}{\kappa^ {4}} (k _ {x} ^ {2} a + k _ {y} ^ {2} b) \right].
$$

<!-- Source footnote, PDF p. 332 -->
† We everywhere omit the factor $\exp(ik_{z}z-i\omega t)$ .

---
