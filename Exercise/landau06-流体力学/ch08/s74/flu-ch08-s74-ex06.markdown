## 题面

> [中文第 6 卷 · §74 · 第 6 题 · 原书 PDF 第 340 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 6 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的球体起初静止，在 $t=0$ 时突然开始以恒定速度 $\boldsymbol u_0$ 平动。流体原先静止，是密度为 $\rho$、声速为 $c$ 的理想可压缩流体，且 $u_0=|\boldsymbol u_0|\ll c$。求启动时激发的声辐射。

## 解答

### 解题思路

球体平动时，球面的法向速度为 $\boldsymbol n\cdot\boldsymbol u(t)$，因此要解的是球面偶极波。把阶跃速度代入球面边界条件，求出偶极响应，再用远区速度计算辐射功率及其时间积分。

### 球体启动后的偶极波

在线性近似下，把球面边界条件施加在初始位置 $r=R$。令 $\boldsymbol n$ 为从球心指向观察点的单位矢量，并用
$$
t'=t-\frac{r-R}{c}
$$
表示从球面传来的延迟时间。向外传播的偶极速度势可写为
$$
\varphi(\boldsymbol r,t)
=-\boldsymbol n\cdot
\left(\frac{\boldsymbol f(t')}{r^2}
+\frac{\dot{\boldsymbol f}(t')}{cr}\right).
$$
这一形式可由出射球面波 $\boldsymbol f(t')/r$ 取散度得到，点号表示对函数的时间自变量求导。对 $r$ 求导，在 $r=R$ 处令流体法向速度等于球面的法向速度，得到
$$
\ddot{\boldsymbol f}
+\frac{2c}{R}\dot{\boldsymbol f}
+\frac{2c^2}{R^2}\boldsymbol f
=Rc^2\boldsymbol u(t).
$$

启动前流体静止，故 $\boldsymbol f(0)=\dot{\boldsymbol f}(0)=0$。启动后右端为常量 $Rc^2\boldsymbol u_0$，常值特解是 $R^3\boldsymbol u_0/2$，齐次解的特征根为 $(-1\pm\mathrm i)c/R$。代入初始条件，令 $s=ct'/R$，得到
$$
\boldsymbol f(t')
=\frac{R^3\boldsymbol u_0}{2}
\left[1-\mathrm e^{-s}(\cos s+\sin s)\right],
\qquad t'>0.
$$
远区梯度中衰减最慢的一项来自对 $\dot{\boldsymbol f}(t')$ 求径向导数。由 $\partial_r t'=-1/c$ 得
$$
\begin{aligned}
\boldsymbol v_{\mathrm{rad}}
&=\frac{\boldsymbol n\,(\boldsymbol n\cdot\ddot{\boldsymbol f}(t'))}{c^2r}\\
&=\boldsymbol n(\boldsymbol n\cdot\boldsymbol u_0)
\frac{R}{r}\mathrm e^{-s}(\cos s-\sin s)\\
&=-\boldsymbol n(\boldsymbol n\cdot\boldsymbol u_0)
\frac{\sqrt{2}\,R}{r}\mathrm e^{-s}\sin(s-\pi/4).
\end{aligned}
$$
波前尚未到达时，即 $t'<0$，辐射速度为零。英文转录中的 $\sqrt{2R}/r$ 应为 $\sqrt{2}\,R/r$，因为乘在速度 $\boldsymbol u_0$ 前的这个因子必须无量纲。

### 瞬时功率与总辐射能量

远区出射波满足 $p'=\rho c\,v_r$，故瞬时径向能流密度为 $\rho c\,v_r^2$。利用 $\int(\boldsymbol n\cdot\boldsymbol u_0)^2\,\mathrm d\Omega=4\pi u_0^2/3$，得到穿过远区球面的总功率
$$
I(t')=\frac{8\pi}{3}\rho c R^2u_0^2
\,\mathrm e^{-2s}\sin^2(s-\pi/4),
\qquad t'>0.
$$
在观察球面上，波前刚到达时的功率为 $I(0^+)=4\pi\rho cR^2u_0^2/3$。整个脉冲的能量由 $\mathrm dt'=(R/c)\,\mathrm ds$ 给出
$$
\begin{aligned}
E
&=\frac{4\pi}{3}\rho R^3u_0^2
\int_0^\infty \mathrm e^{-2s}(1-\sin 2s)\,\mathrm ds\\
&=\frac{4\pi}{3}\rho R^3u_0^2
\left(\frac12-\frac14\right)
=\frac{\pi}{3}\rho R^3u_0^2.
\end{aligned}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Putting in formula (3) of Problem 5 $\mathbf{u}(\tau) = 0$ for $\tau < 0$ and $\mathbf{u}(\tau) = \mathbf{u}_0$ for $\tau > 0$ , and substituting in formula (2) (retaining only the last term, which decreases least rapidly with increasing $r$ ), we find the fluid velocity far from the sphere:

$$
\mathbf {v} = - \mathbf {n} (\mathbf {n} \cdot \mathbf {u} _ {0}) \frac {\sqrt {2 R}}{r} e ^ {- c t ^ {\prime} / R} \sin \left(\frac {c t ^ {\prime}}{R} - \frac {1}{4} \pi\right),
$$

where $t' > 0$ . The total intensity diminishes with time according to

$$
I = (8 \pi / 3) c \rho R ^ {2} u _ {0} ^ {2} e ^ {- 2 c t ^ {\prime} / R} \sin^ {2} (c t ^ {\prime} / R - \frac {1}{4} \pi).
$$

The total amount of energy emitted is $\frac{1}{3}\pi\rho R^{3}u_{0}^{2}$ .

---
