## 题面

> [中文第 6 卷 · §68 · 第 1 题 · 原书 PDF 第 315 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex) / [英文第 6 卷 · §68 · 第 1 题 · 原书 PDF 第 278 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s68-problems.tex)

介质以速度分布 $\boldsymbol u(x,y,z)$ 作定常运动，其中有声波传播，且处处满足 $|\boldsymbol u|\ll c$，其中 $c$ 为介质静止时的声速。设流速只有在远大于声波波长的距离上才有显著变化，求声线的形状。

## 解答

### 解题思路

声线沿实验室系的群速度延伸，流动会使这个方向偏离波矢方向。将波矢和群速度的演化合在一起，一阶的流速梯度项会部分抵消，剩下的垂直分量决定声线的曲率。

### 波矢与群速度的声线方程

按本题解法取介质本身的声速 $c$ 为空间常量。设 $\boldsymbol r(t)$ 是声线上的点，$\boldsymbol k$ 是局部波矢，$k=|\boldsymbol k|$。在几何声学近似下，实验室系的频率为

$$
\omega(\boldsymbol r,\boldsymbol k)=ck+\boldsymbol u(\boldsymbol r)\cdot\boldsymbol k.
$$

由声线方程，沿声线的时间导数满足

$$
\begin{aligned}
\dot{\boldsymbol r}
&=\frac{\partial\omega}{\partial\boldsymbol k}
=c\frac{\boldsymbol k}{k}+\boldsymbol u
\equiv\boldsymbol v,\\
\dot{\boldsymbol k}
&=-\nabla_{\boldsymbol r}\omega
=-\nabla(\boldsymbol k\cdot\boldsymbol u)\\
&=-(\boldsymbol k\cdot\nabla)\boldsymbol u
-\boldsymbol k\times(\nabla\times\boldsymbol u).
\end{aligned}
$$

对 $\boldsymbol r$ 求偏导时，$\boldsymbol k$ 保持固定。若 $c$ 还随位置改变，$\dot{\boldsymbol k}$ 中会多出 $-k\nabla c$，因而也会有由声速梯度产生的折射。以下推导针对均匀的 $c$。

### 以声线弧长表示曲率

因为 $k\boldsymbol v=c\boldsymbol k+k\boldsymbol u$，沿声线求导得

$$
\frac{\mathrm d(k\boldsymbol v)}{\mathrm dt}
=c\dot{\boldsymbol k}+\dot k\,\boldsymbol u
+k(\boldsymbol v\cdot\nabla)\boldsymbol u.
$$

定常条件消去了 $\partial\boldsymbol u/\partial t$。保留流速的一阶项时，$\dot k\,\boldsymbol u$ 是二阶小量，最后一项里的 $\boldsymbol v$ 可取零阶值 $c\boldsymbol k/k$。因此

$$
\begin{aligned}
\frac{\mathrm d(k\boldsymbol v)}{\mathrm dt}
&\simeq -c(\boldsymbol k\cdot\nabla)\boldsymbol u
-c\boldsymbol k\times(\nabla\times\boldsymbol u)
+c(\boldsymbol k\cdot\nabla)\boldsymbol u\\
&=-c\boldsymbol k\times(\nabla\times\boldsymbol u).
\end{aligned}
$$

令 $v=|\boldsymbol v|$，$\boldsymbol n=\boldsymbol v/v$。由于 $c\boldsymbol k=kv\boldsymbol n-k\boldsymbol u$，上式右边在一阶精度下等于 $kv(\nabla\times\boldsymbol u)\times\boldsymbol n$。另一方面，

$$
\frac{\mathrm d(kv\boldsymbol n)}{\mathrm dt}
=\boldsymbol n\frac{\mathrm d(kv)}{\mathrm dt}
+kv\frac{\mathrm d\boldsymbol n}{\mathrm dt}.
$$

将方程投影到垂直于 $\boldsymbol n$ 的方向，并用 $\mathrm dl=v\,\mathrm dt$、$v=c+O(|\boldsymbol u|)$，得

$$
\boxed{
\frac{\mathrm d\boldsymbol r}{\mathrm dl}=\boldsymbol n,\qquad
\frac{\mathrm d\boldsymbol n}{\mathrm dl}
=\frac{1}{c}(\nabla\times\boldsymbol u)\times\boldsymbol n.
}
$$

给定声线的起点和初始切向后，这组方程确定其形状。均匀流动会改变群速度，但其旋度为零，声线仍是直线。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Substituting (68.1) in (67.4), we obtain the equations of propagation of the rays in the form

$$
\dot {\mathbf {k}} = - (\mathbf {k} \cdot \text { grad }) \mathbf {u} - \mathbf {k} \times \text { curl }   \mathbf {u}, \quad \dot {\mathbf {r}} \equiv \mathbf {v} = c \mathbf {k} / k + \mathbf {u}.
$$

Using these equations, and also

$$
\mathrm{d} \mathbf {u} / \mathrm{d} t \equiv \partial \mathbf {u} / \partial t + (\mathbf {v} \cdot \operatorname{grad}) \mathbf {u} = (\mathbf {v} \cdot \operatorname{grad}) \mathbf {u} \cong (c / k) (\mathbf {k} \cdot \operatorname{grad}) \mathbf {u},
$$

we calculate the derivative $\mathrm{d}(kv) / \mathrm{d}t$ , retaining only terms as far as the first order in $\mathbf{u}$ . The result is $\mathrm{d}(kv) / \mathrm{d}t = -kv \times \mathrm{curl} \mathbf{u}$ , when $\mathbf{n}$ is a unit vector in the direction of $\mathbf{v}$ . But $\mathrm{d}(kv) / \mathrm{d}t = \mathrm{nd}(kv) / \mathrm{d}t + kv\mathrm{dn} / \mathrm{d}t$ . Since $\mathbf{n}$ and $\mathrm{dn} / \mathrm{d}t$ are perpendicular (because $\mathbf{n}^2 = 1$ , and therefore $\mathbf{n} \cdot \dot{\mathbf{n}} = 0$ ), it follows from the above equations that $\dot{\mathbf{n}} = -\mathbf{n} \times \mathrm{curl} \mathbf{u}$ . Introducing the element of length along the ray $\mathrm{d}l = c\mathrm{d}t$ , we can write finally

$$
\mathrm{dn} / \mathrm{dl} = - \mathbf {n} \times \operatorname{curl} \mathbf {u} / c.\tag{1}
$$

This equation determines the form of the rays; n is a unit tangential vector (and is no longer in the same direction as k).

---
