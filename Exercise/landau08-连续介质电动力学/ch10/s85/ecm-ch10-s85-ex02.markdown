## 题面

> [中文第 8 卷 · §85 · 第 2 题 · 原书 PDF 第 378 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s85-problems.tex) / [英文第 8 卷 · §85 · 第 2 题 · 原书 PDF 第 306 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s85-problems.tex)

求相对于观察者运动的介质中的光传播速度。设介质在自身静止系中各向同性，具有频率相关的折射率。计算保留介质速度与光速之比的一阶项，并给出波矢平行和垂直于介质速度时的群速度，以及相速度。

## 解答

### 解题思路

先把介质静止系中的色散关系变换到观察者参考系，再对变换后的关系求梯度。介质静止系的频率会发生多普勒偏移，因此即使在一阶近似下，群速度也会包含折射率色散带来的修正。

### 观察者参考系中的色散关系

设介质相对于观察者参考系 $K$ 以 $\mathbf v$ 运动，$K'$ 为介质静止系。以 $\omega,\mathbf k$ 和 $\omega',\mathbf k'$ 分别表示两系中的频率和波矢，记 $k=|\mathbf k|$、$\mathbf l=\mathbf k/k$。介质静止系中的色散关系为

$$
ck'=\omega'n(\omega').
$$

将波四矢量变换保留到一阶，得到

$$
\omega'=\omega-\mathbf k\cdot\mathbf v,\qquad
\mathbf k'=\mathbf k-\frac{\omega}{c^2}\mathbf v,\qquad
k'=k-\frac{\omega}{c^2}\mathbf v\cdot\mathbf l.
$$

以下 $n$ 及其频率导数均在观察者测得的 $\omega$ 处计算。记 $n_g=\mathrm d(\omega n)/\mathrm d\omega$，则

$$
\omega'n(\omega')=\omega n-n_g\,\mathbf k\cdot\mathbf v
$$

成立到一阶。在已经乘有 $\mathbf v$ 的项中可代入零阶波数 $k=\omega n/c$，于是

$$
\boxed{
k=\frac{\omega n}{c}
+\frac{\omega}{c^2}(1-n n_g)\,\mathbf v\cdot\mathbf l.
}
$$

### 群速度及其两个特例

定义 $u_0(\omega)=c/n_g$，即静止介质中频率为 $\omega$ 时的群速度标量，$\mathbf u_0=u_0\mathbf l$。令 $A(\omega)=1/(cn)-1/u_0$，则上一节的色散式可改写为

$$
k=\frac{\omega n}{c}+A(\omega)\,\mathbf k\cdot\mathbf v.
$$

固定介质速度 $\mathbf v$，对 $\mathbf k$ 求梯度，得到

$$
\mathbf l
=\left[\frac{1}{u_0}+\frac{\mathrm dA}{\mathrm d\omega}\,\mathbf k\cdot\mathbf v\right]\mathbf u
+A\mathbf v,\qquad
\mathbf u=\nabla_{\mathbf k}\omega.
$$

将括号的倒数展开到一阶，并在修正项中取 $\mathbf k=(\omega n/c)\mathbf l$。利用

$$
\frac{\mathrm dA}{\mathrm d\omega}
=-\frac{1}{cn^2}\frac{\mathrm dn}{\mathrm d\omega}
+\frac{1}{u_0^2}\frac{\mathrm du_0}{\mathrm d\omega},
\qquad
\omega\frac{\mathrm dn}{\mathrm d\omega}=n_g-n,
$$

可得

$$
\boxed{
\begin{aligned}
\mathbf u={}&u_0\mathbf l
+\left(1-\frac{u_0}{cn}\right)\mathbf v\\
&+(\mathbf l\cdot\mathbf v)\mathbf l
\left(
\frac{u_0}{cn}-\frac{u_0^2}{c^2}
-\frac{n\omega}{c}\frac{\mathrm du_0}{\mathrm d\omega}
\right).
\end{aligned}
}
$$

若波矢沿介质运动方向，即 $\mathbf v=v\mathbf l$，两个与 $u_0/(cn)$ 有关的项相消，给出沿 $\mathbf l$ 的群速度

$$
\boxed{
u=u_0+v\left(1-\frac{u_0^2}{c^2}\right)
-\frac{vn\omega}{c}\frac{\mathrm du_0}{\mathrm d\omega}.
}
$$

最后一项中的分母为 $c$。它也可由上一题直接核对。先用 $\omega'=\omega-vn\omega/c$ 展开静止系群速度 $u_0(\omega')$，再作速度合成，便得到同一项。中文材料该处写成 $c^2$，既与多普勒偏移式冲突，也使该项失去速度量纲。

若 $\mathbf v\perp\mathbf l$，则

$$
\boxed{
\mathbf u=u_0\mathbf l+\left(1-\frac{u_0}{cn}\right)\mathbf v.
}
$$

此时群速度沿波矢的分量在一阶保持为 $u_0$，并可出现沿介质运动方向的分量。

### 相速度及一阶修正消失的情形

直接对色散式中的 $\omega/k$ 作一阶展开，得到沿波矢方向的相速度

$$
\boxed{
\frac{\omega}{k}
=\frac{c}{n}
+(\mathbf v\cdot\mathbf l)
\left(1-\frac{1}{n^2}+\frac{\omega}{n}\frac{\mathrm dn}{\mathrm d\omega}\right).
}
$$

当 $\mathbf v\perp\mathbf l$ 时，相速度的一阶修正为零。若 $\mu=1$ 且 $n^2=\varepsilon=1-C/\omega^2$，其中 $C$ 为常数，则在可传播频段由 $(\omega n)^2=\omega^2-C$ 得到 $n n_g=1$。这样，色散关系对 $\mathbf v$ 的一阶修正对任意传播方向都恒等于零，相速度和群速度的一阶修正也随之消失。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\omega$ and $k$ be the frequency and wave vector of the light wave in a fixed frame of reference $K$ , and $\omega'$ , $k'$ the corresponding quantities in a frame $K'$ moving with the medium at velocity $v$ relative to $K$ . In the frame $K'$ the medium is at rest, and $\omega'$ and $k'$ are therefore related by

$$
c k ^ {\prime} = \omega^ {\prime} n (\omega^ {\prime}).\tag{1}
$$

According to the Lorentz transformation formulae for a wave four-vector we have, as far as terms of the first order in $v/c, \omega' = \omega - \mathbf{k} \cdot \mathbf{v}, \mathbf{k}' = \mathbf{k} - \omega v/c^2, k' = k - \omega v \cdot l/c^2$ , where $l = k/k$ . Substituting these expressions in (1) and expanding the function $n(\omega')$ in powers of $v$ . we obtain to the same accuracy†

<!-- Source PDF p. 307 -->

$$
k = n \frac {\omega}{c} + \frac {\mathbf {v} \cdot \mathbf {l} \omega}{c ^ {2}} \left(1 - n \frac {\mathrm{d} (n \omega)}{d \omega}\right).\tag{2}
$$

The velocity of propagation (the group velocity) in a medium at rest is found by differentiating the relation $c_{h} = \omega n(\omega)$ :

$$
\mathbf {u} _ {0} = \frac {c}{\mathrm{d} (n \omega) / \mathrm{d} \omega} \mathbf {l}.\tag{3}
$$

In a moving medium, it is found by differentiating the relation (2), which we first rewrite as

$$
k = \omega n / c + \mathbf {k} \cdot \mathbf {v} \left(\frac {1}{c n} - \frac {1}{u _ {0}}\right).
$$

Again as far as the first-order terms,

$$
\mathbf {u} = \mathbf {u} _ {0} + \mathbf {l} (\mathbf {l} \cdot \mathbf {v}) \left(\frac {u _ {0}}{c n} - \frac {u _ {0} ^ {2}}{c ^ {2}} - \frac {n \omega}{c} \frac {\mathrm{d} u _ {0}}{\mathrm{d} \omega}\right) + \mathbf {v} \left(1 - \frac {u _ {0}}{c n}\right).\tag{4}
$$

For propagation in the direction of motion (vII), we therefore have‡

$$
u = u _ {0} + v (1 - u _ {0} ^ {2} / c ^ {2}) - (v n \omega / c) \mathrm{d} u _ {0} / \mathrm{d} \omega .
$$

(5)

The first two terms can be derived by simply applying the relativistic expression for the addition of velocities. If v and l are mutually perpendicular, then

$$
\mathbf {u} = \mathbf {u} _ {0} + \mathbf {v} (1 - u _ {0} / c n).\tag{6}
$$

The phase velocity of the wave is given by (2):

$$
\frac {\omega}{k} = \frac {c}{n} + \nu \cdot \mathbb {I} \left(1 - \frac {1}{n ^ {2}} + \frac {\omega}{n} \frac {\mathrm{d} n}{\mathrm{d} \omega}\right);
$$

when $\mathbf{v}\perp\mathbf{l}$, there is no first-order effect.

---
