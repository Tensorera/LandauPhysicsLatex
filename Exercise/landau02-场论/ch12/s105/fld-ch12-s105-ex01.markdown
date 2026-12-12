## 题面

> [中文第 2 卷 · §105 · 第 1 题 · 原书 PDF 第 385 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s105-problems.tex)

证明在慢转动条件 $M\ll cmr_{\mathrm g}$ 下，即使场的中心对称部分很强，式（105.16）对旋转椭球体外部整个空间的场仍然有效。这里 $m$、$M$ 分别为天体的质量和角动量，$r_{\mathrm g}=2km/c^2$。取 $x^0=ct$，在球坐标 $(r,\theta,\varphi)$ 中，待证的线性转动项为

$$
h_{03}=\frac{2kM}{rc^2}\sin^2\theta.
$$

（A. G. Doroshkevich、Ya. B. Zel'dovich、I. D. Novikov，1965；V. Gurovich，1965）

## 解答

### 解题思路

将不转动时的外部场保留为精确的史瓦西场，只对旋转产生的 $g_{0\varphi}$ 作一阶展开。对由球形静态构型刚性慢转而成的天体，一阶转动场具有角动量偶极的角向形式。把这一形式代入真空方程，即可检验其 $1/r$ 径向规律是否依赖远场近似。

### 史瓦西背景上的线性转动方程

记 $A=1-r_{\mathrm g}/r$，$h=h_{03}$。在慢转展开中，反转转动方向会反转 $h$ 的符号，离心变形则从转动的二阶开始。因此到一阶，旋转修正由 $h$ 给出，空间三度规和 lapse 函数可用背景值

$$
\gamma_{ij}\,\mathrm dx^i\mathrm dx^j
=\frac{\mathrm dr^2}{A}+r^2\mathrm d\theta^2
+r^2\sin^2\theta\,\mathrm d\varphi^2,
\qquad N=\sqrt A.
$$

这里 $\gamma_{ij}$ 取正定号型。写 $h=r^2\sin^2\theta\,\omega(r,\theta)$。在线元的空间部分用 $\mathrm d\varphi-\omega\,\mathrm dx^0$ 表示转动，则一阶方位移位为 $\beta^\varphi=-\omega$。空间切片的外挠曲率 $K_{ij}$ 在一阶只含 $K_{i\varphi}=K_{\varphi i}$，其中 $i=r,\theta$。取一套一致的外挠曲率符号，有

$$
K_{i\varphi}=-\frac{r^2\sin^2\theta}{2N}\,\partial_i\omega,
\qquad
K^i{}_i=0.
$$

真空爱因斯坦方程的方位动量约束是 $D_iK^i{}_\varphi=0$，其中 $D_i$ 为 $\gamma_{ij}$ 的协变导数。由于空间度规与 $\varphi$ 无关，且 $K_{ij}$ 对称，该式可写为 $\partial_i(\sqrt{\gamma}K^i{}_\varphi)=0$。代入 $\sqrt{\gamma}=r^2\sin\theta/\sqrt A$，得到

$$
\partial_r\left(r^4\sin^3\theta\,\partial_r\omega\right)
+\partial_\theta\left(\frac{r^2\sin^3\theta}{A}\,\partial_\theta\omega\right)
=0.
$$

其余场方程在这个平稳、轴对称的转动扰动下没有独立的一阶修正。把 $\omega=h/(r^2\sin^2\theta)$ 代回，上式等价于线性化的 $R_{03}=0$

$$
A\frac{\partial^2h}{\partial r^2}
+\frac{2r_{\mathrm g}}{r^3}h
+\frac{\sin\theta}{r^2}
\frac{\partial}{\partial\theta}
\left(\frac{1}{\sin\theta}\frac{\partial h}{\partial\theta}\right)=0.
$$

### 固定外部解并检验其适用范围

球形背景上的刚性慢转只激发一阶轴对称转动偶极，对应 $h=H(r)\sin^2\theta$，即 $\omega$ 只依赖 $r$。于是 $\partial_r(r^4\omega')=0$，积分给出

$$
\omega=\omega_\infty+\frac{C}{r^3},
\qquad
h=\left(\omega_\infty r^2+\frac Cr\right)\sin^2\theta.
$$

取在无穷远处不转动的坐标系，$\omega_\infty=0$。再以式（105.16）的远场角动量系数定出 $C=2kM/c^2$。也可直接核对，对 $h=C\sin^2\theta/r$，线性方程的三个项之和为

$$
\frac{2C\sin^2\theta}{r^3}
\left[\left(1-\frac{r_{\mathrm g}}r\right)+\frac{r_{\mathrm g}}r-1\right]=0.
$$

所以在慢转的一阶精度内，

$$
\boxed{h_{03}=\frac{2kM}{rc^2}\sin^2\theta}
$$

在所考虑的整个史瓦西外部真空区都成立，推导保留了 $r_{\mathrm g}/r$ 的完整依赖。这里的旋转椭球体按球形静态构型的慢转变形处理。若零转动时已具有独立的非球形多极矩，或一阶物质流另有高阶电流多极矩，上式仍给出角动量偶极项，完整外场还取决于那些多极矩。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：在空间球坐标中 $(x^{1} = r, x^{2} = \theta, x^{3} = \varphi)$ ，公式（105.16）写为：

$$
h _ {0 3} = \frac {2 k M}{r c ^ {2}} \sin^ {2} \theta .\tag{1}
$$

① 从（92.7）我们有

$$
R _ {0} ^ {0} = g ^ {0 i} R _ {i 0} = g ^ {0 i} \left(\frac {\partial \Gamma_ {i 0} ^ {l}}{\partial x ^ {l}} + \Gamma_ {i 0} ^ {l} \Gamma_ {l m} ^ {m} - \Gamma_ {i l} ^ {m} \Gamma_ {0 m} ^ {l}\right),
$$

用（86.5）和（86.8）我们发现，这个表达式可以写为

$$
R _ {0} ^ {0} = \frac {1}{\sqrt {- g}} \frac {\partial}{\partial x ^ {i}} (\sqrt {- g} g ^ {0 i} \Gamma_ {i 0} ^ {l}) + g ^ {i m} \Gamma_ {m l} ^ {0} \Gamma_ {i 0} ^ {l};
$$

用相同关系（86.8）容易证明，右边第二项恒等于 $-\frac{1}{2}\Gamma_{lm}^{0}\frac{\partial g^{lm}}{\partial x^{0}}$ ，因所有的量都与 $x^0$ 无关，故等于零.最后将第一项中对 $l$ 的求和换成对 $\alpha$ 求和，我们就得到（105.22）.

把这个量看成是对史瓦西度规（100.14）的小修正，我们必须验证按 $h_{03}$ 线性化的方程 $R_{03} = 0$ 得以满足（因为在其他场方程中修正项恒为零）。 $R_{03}$ 可用 §95 习题中的公式（4）计算，此处线性化意味着，三维张量运算应该用“未扰动”的度规（100.15）进行。结果我们得到如下方程

$$
\left(1 - \frac {r _ {\mathrm{g}}}{r}\right) \frac {\partial^ {2} h _ {0 3}}{\partial r ^ {2}} + \frac {2 r _ {\mathrm{g}}}{r ^ {3}} h _ {0 3} + \frac {\sin \theta}{r ^ {2}} \frac {\partial}{\partial \theta} \left(\frac {1}{\sin \theta} \frac {\partial h _ {0 3}}{\partial \theta}\right) = 0,
$$

表达式（1）确实满足它.

---
