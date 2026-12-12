## 题面

> [中文第 10 卷 · §31 · 第 2 题 · 原书 PDF 第 134 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex) / [英文第 10 卷 · §31 · 第 2 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s31-problems.tex)

在高斯单位制中，计算无外磁场的麦克斯韦等离体的横向电容率。

## 解答

### 解题思路

横向电容率由垂直于波矢的电流响应决定。选波矢为 $z$ 轴后，共振分母只含 $v_z$，所以可以先积掉两个横向动量分量，把问题化为一维麦克斯韦分布上的积分。

### 从线性电流求横向响应

取扰动为 $\exp(\mathrm{i}\boldsymbol{k}\cdot\boldsymbol{r}-\mathrm{i}\omega t)$，记 $k=|\boldsymbol{k}|>0$。对任一粒子组分 $s$，记其质量、电荷、数密度和温度为 $m_s,q_s,N_s,T_s$，温度以能量为单位。平衡分布 $f_s$ 满足 $\int f_s\,\mathrm{d}^3p=N_s$。由于 $f_s$ 各向同性，磁力项与 $\partial f_s/\partial\boldsymbol p$ 的点积为零。线性无碰撞动理方程给出因果响应

$$
\delta f_s
=\frac{\mathrm{i}q_s E_\beta}{\boldsymbol{k}\cdot\boldsymbol{v}-\omega-\mathrm{i}0}
\frac{\partial f_s}{\partial p_\beta}.
$$

由 $j_\alpha=\sum_s q_s\int v_\alpha\delta f_s\,\mathrm{d}^3p$、$\boldsymbol j=-\mathrm{i}\omega\boldsymbol P$ 以及 $\boldsymbol D=\boldsymbol E+4\pi\boldsymbol P$，得到

$$
\varepsilon_{\alpha\beta}
=\delta_{\alpha\beta}
-\sum_s\frac{4\pi q_s^2}{\omega}
\int\frac{v_\alpha}{\boldsymbol{k}\cdot\boldsymbol v-\omega-\mathrm{i}0}
\frac{\partial f_s}{\partial p_\beta}\,\mathrm{d}^3p.
$$

英文材料中的极化关系漏了 $\mathrm{i}$。在这里采用的时间约定下，$\boldsymbol P=-\boldsymbol j/(\mathrm{i}\omega)$。横向子空间有两个方向，因此用横向投影张量取迹后还要除以 $2$。以 $\perp$ 表示垂直于 $\boldsymbol k$ 的分量，有

$$
\begin{aligned}
\varepsilon_t
&=\frac12(\delta_{\alpha\beta}-\hat k_\alpha\hat k_\beta)
\varepsilon_{\alpha\beta},\\
\varepsilon_t-1
&=-\sum_s\frac{2\pi q_s^2}{\omega}
\int
\frac{\boldsymbol v_\perp\cdot
\partial f_s/\partial\boldsymbol p_\perp}
{kv_z-\omega-\mathrm{i}0}\,\mathrm{d}^3p .
\end{aligned}
$$

非相对论性粒子满足 $\boldsymbol v_\perp=\boldsymbol p_\perp/m_s$。在固定 $p_z$ 时分部积分，分布在无穷远处衰减，故

$$
\int\boldsymbol v_\perp\cdot
\frac{\partial f_s}{\partial\boldsymbol p_\perp}\,\mathrm{d}^2p_\perp
=-\frac{2}{m_s}\int f_s\,\mathrm{d}^2p_\perp.
$$

定义 $v_{Ts}=\sqrt{T_s/m_s}$、$\Omega_s^2=4\pi N_s q_s^2/m_s$ 和 $a_s=v_{Ts}/\Omega_s$。剩下的积分以 $v_z$ 为变量，其归一化权重为 $\exp[-v_z^2/(2v_{Ts}^2)]/(\sqrt{2\pi}v_{Ts})$。令 $y=v_z/(\sqrt{2}v_{Ts})$，得到

$$
\boxed{
\varepsilon_t(\omega,k)-1
=\sum_s\frac{\Omega_s^2}{\omega^2}F(x_s),
\qquad
x_s=\frac{\omega}{\sqrt{2}\,k v_{Ts}},
\qquad
F(x)=\frac{x}{\sqrt{\pi}}
\int_{-\infty}^{\infty}
\frac{\mathrm{e}^{-y^2}}{y-x-\mathrm{i}0}\,\mathrm{d}y .
}
$$

### 高频与低频极限

对实频率，利用 $1/(y-x-\mathrm{i}0)=\operatorname{PV}[1/(y-x)]+\mathrm{i}\pi\delta(y-x)$，得 $\operatorname{Im}F(x)=\sqrt{\pi}x\mathrm{e}^{-x^2}$。在 $|x|\gg1$ 时，对主值积分作渐近展开，高斯分布的零阶和二阶矩给出

$$
\operatorname{Re}F(x)=-1-\frac{1}{2x^2}+O(x^{-4}).
$$

所以在 $\omega\gg kv_{T\mathrm e}\gg kv_{T\mathrm i}$ 时，若取电子主导项，

$$
\varepsilon_t-1\simeq
-\frac{\Omega_{\mathrm e}^2}{\omega^2}
\left[1+\left(\frac{k v_{T\mathrm e}}{\omega}\right)^2\right]
+\mathrm{i}\sqrt{\frac{\pi}{2}}\,
\frac{\Omega_{\mathrm e}}{\omega k a_{\mathrm e}}
\exp\left(-\frac{\omega^2}{2k^2v_{T\mathrm e}^2}\right).
$$

保留离子时，对实部和虚部分别加上相应的离子项。通常离子的 $\Omega_{\mathrm i}^2$ 小于电子的 $\Omega_{\mathrm e}^2$，且在所给热速排序下，离子虚部的指数抑制更强。

在 $|x|\ll1$ 时，记 $H(x)=\operatorname{Re}F(x)/x$。先令 $y=x+s$，再对主值积分求导，可得 $H'=-2-2xH$，而奇偶性给出 $H(0)=0$。因此 $\operatorname{Re}F=-2x^2+O(x^4)$。当 $\omega\ll kv_{T\mathrm i}\ll kv_{T\mathrm e}$ 时，两组分的最低阶结果是

$$
\boxed{
\varepsilon_t-1\simeq
-\frac{1}{(ka_{\mathrm e})^2}-\frac{1}{(ka_{\mathrm i})^2}
+\frac{\mathrm{i}}{\omega k}\sqrt{\frac{\pi}{2}}
\left(\frac{\Omega_{\mathrm e}}{a_{\mathrm e}}
+\frac{\Omega_{\mathrm i}}{a_{\mathrm i}}\right).
}
$$

所给低频式的虚部只保留电子项，它还要求 $\Omega_{\mathrm i}^2/v_{T\mathrm i}\ll\Omega_{\mathrm e}^2/v_{T\mathrm e}$。例如，对单电荷离子且电子与离子温度相当，两项之比约为 $\sqrt{m_{\mathrm e}/m_{\mathrm i}}$。若离子温度很低，仅靠所给频率排序无法判定离子虚部可略。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. With the electron polarization $P = -j/\omega$ calculated by using j from (29.3), we obtain for the permittivity tensor†

$$
\epsilon_ {e \phi} = \delta_ {e \phi} - \frac {4 \pi e ^ {2}}{\omega} \int \frac {v _ {o}}{\mathbf {k} . \mathbf {v} - \omega - i 0} \frac {\partial f}{\partial p _ {p}} d ^ {3} p.\tag{1}
$$

The transverse part of $\epsilon_{\mathrm{ap}}$ is separated as

$$
\epsilon_ {t} = \frac {1}{2} [ \epsilon_ {\mathrm{on}} - \epsilon_ {\alpha \beta} k _ {\alpha} k _ {\beta} / k ^ {2} ],
$$

and is given by the integral

$$
\epsilon_ {t} = 1 - \frac {2 \pi e ^ {2}}{\omega} \int v _ {1} \cdot \frac {\partial f}{\partial p _ {1}} \frac {d ^ {3} p}{k . v - \omega - i 0},\tag{2}
$$

where $p_{1}=mv_{1}$ is the momentum component transverse to k. For a Maxwellian distribution f, integration over $d^{2}p_{1}$ gives finally

$$
\epsilon_ {t} - 1 = \frac {\Omega_ {e} ^ {2}}{\omega^ {2}} F \left(\frac {\omega}{\sqrt {2 k v _ {R e}}}\right)\tag{3}
$$

†This expression does not assume that the plasma is isotropic.

<!-- Source PDF p. 141 -->

with the function $F$ given by (31.3); the ions make an analogous contribution to $\epsilon_t - 1$ . In the limiting cases,

$$
\epsilon_ {t} - 1 = - \frac {\Omega_ {e} ^ {2}}{\omega^ {2}} \left[ 1 + \left(\frac {k v _ {T e}}{\omega}\right) ^ {2} \right] + i \sqrt {\frac {\pi}{2}} \frac {\Omega_ {e}}{\omega k a _ {e}} \exp \left(- \frac {\omega^ {2}}{2 k ^ {2} v _ {T e} ^ {2}}\right)\tag{4}
$$

$$
(\omega \gg k v _ {T e} \gg k v _ {T i}),
$$

$$
\epsilon_ {t} - 1 = - \frac {1}{(k a _ {e}) ^ {2}} - \frac {1}{(k a _ {i}) ^ {2}} + i \sqrt {\frac {\pi}{2}} \frac {\Omega_ {e}}{\omega k a _ {e}}\tag{5}
$$

$$
(\omega \ll k v _ {Ti} \ll k v _ {Te}).
$$

---
