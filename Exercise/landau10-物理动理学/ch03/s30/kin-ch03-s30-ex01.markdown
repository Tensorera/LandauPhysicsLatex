## 题面

> [中文第 10 卷 · §30 · 第 1 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s30-problems.tex) / [英文第 10 卷 · §30 · 第 1 题 · 原书 PDF 第 136 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s30-problems.tex)

证明在各向同性等离子体中，无碰撞耗散 $Q$ 总是正的。

## 解答

### 解题思路

朗道共振固定了粒子沿波矢方向的速度。判断能量交换的符号时，必须把所有满足该纵向速度的粒子一起计入。先对横向动量积分，就能用各向同性直接确定纵向边缘分布的斜率。

### 纵向边缘分布的斜率

取 $x$ 轴沿波矢 $\boldsymbol k$，令 $k=|\boldsymbol k|>0$。设某一粒子组分的非相对论平衡分布为 $f(p^2)$，其中 $p^2=p_x^2+p_\perp^2$。把两个横向动量分量积分掉，得到纵向分布

$$
F(p_x)=
\int f(p_x^2+p_\perp^2)\,\mathrm d^2p_\perp
=\pi\int_{p_x^2}^\infty f(s)\,\mathrm ds.
$$

第二步用到了 $\mathrm d^2p_\perp=\pi\,\mathrm d(p_\perp^2)$。对下限求导便得

$$
F'(p_x)=-2\pi p_x f(p_x^2).
$$

因此在 $p_x>0$ 处，$F'(p_x)\leq0$。这个结论只要求三维分布各向同性且非负，即使 $f(p^2)$ 在某段区间内随 $p^2$ 增大，纵向边缘分布仍有这一性质。

### 共振吸收的符号

设纵向电场为 $\operatorname{Re}[E_x e^{i(kx-\omega t)}]$，取 $\omega>0$。线性无碰撞响应的共振分母为 $\omega-kv_x+i0$。由 $1/(a+i0)=\operatorname{PV}(1/a)-i\pi\delta(a)$，对电流与电场的乘积取周期平均，得到单个粒子组分的共振吸收功率密度

$$
Q=-\frac{\pi q^2|E_x|^2}{2}
\int v_x F'(p_x)\,
\delta(\omega-kv_x)\,\mathrm dp_x,
\qquad v_x=\frac{p_x}{m},
$$

其中 $q$ 和 $m$ 分别是该组分的电荷和质量。共振动量是 $p_* = m\omega/k$，所以

$$
Q=-\frac{\pi q^2|E_x|^2}{2}\frac{\omega}{k}\frac{m}{k}
F'(p_*)\geq0.
$$

原解直接写 $p_x=\omega/k$，而在这里的非相对论动量记号下，$\omega/k$ 是共振速度，须乘以质量才是共振动量。各组分的功率相加后仍非负。若共振处有粒子且纵向场非零，则相应吸收严格为正。

若场还有横向分量，线性磁力项与各向同性分布的动量梯度点乘为零。横向电场的共振吸收在对动量方位角积分后，符号由 $-\int_0^\infty u f'(p_*^2+u)\,\mathrm du$ 决定，其中 $u=p_\perp^2$，$f'$ 表示对动量平方求导。对充分衰减的物理分布，分部积分给出 $\int_0^\infty f(p_*^2+u)\,\mathrm du\geq0$。所以任一偏振的无碰撞耗散都非负，严格为正需要相应的共振粒子与场发生耦合。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In an isotropic plasma, $f$ is a function only of $p^2 = p_x^2 + p_x^2$ , where $p_x$ and $p_y$ are the longitudinal and transverse (with respect to $k$ ) components of $p$ . We write

$$
\begin{array}{r l} \frac {d f (p _ {x})}{d p _ {x}} & = \frac {d}{d p _ {x}} \int_ {0} ^ {\infty} f (p _ {x} ^ {2} + p _ {-} ^ {2}) \pi d (p _ {\perp} ^ {2}) \\ & = 2 \pi p _ {x} \int_ {0} ^ {\infty} f ^ {\prime} (p _ {x} ^ {2} + p _ {-} ^ {2}) d (p _ {\perp} ^ {2}), \end{array}
$$

and, since $f(p^2) \to 0$ as $p^2 \to \infty$ , obtain

$$
d f (p _ {s}) / d p _ {s} = - 2 \pi p _ {s} f (p _ {s} ^ {2}),
$$

so that $df/dp_x < 0$ when $p_x = \omega/k > 0$ .

†The intuitive derivation of (30.6) given above does not depend on the isotropy of the distribution, nor does the expression (30.2) (see §32).

---
