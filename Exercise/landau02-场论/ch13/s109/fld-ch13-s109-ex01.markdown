## 题面

> [中文第 2 卷 · §109 · 第 1 题 · 原书 PDF 第 404 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch13-ex-s109-problems.tex)

在 $c=1$ 的单位制下，求使度规
$$
\mathrm ds^2=\mathrm dt^2-\mathrm dx^2-\mathrm dy^2-\mathrm dz^2
+f(t-x,y,z)(\mathrm dt-\mathrm dx)^2
$$
成为真空爱因斯坦场方程严格解的条件（A. Peres，1960）。

## 解答

### 解题思路

用 $t-x$ 和 $t+x$ 作为两个零方向坐标。附加的度规项便只出现在一个分量中，可直接计算其产生的曲率，再用逆度规缩并得到真空条件。

### 曲率和真空条件

令
$$
u=\frac{t-x}{\sqrt2},\qquad v=\frac{t+x}{\sqrt2},
\qquad F(u,y,z)=f(\sqrt2u,y,z).
$$
由于 $\mathrm dt^2-\mathrm dx^2=2\,\mathrm du\,\mathrm dv$，度规化为
$$
\mathrm ds^2=2\,\mathrm du\,\mathrm dv+2F\,\mathrm du^2-\mathrm dy^2-\mathrm dz^2.
$$
在 $u,v$ 子块中，
$$
(g_{ab})=\begin{pmatrix}2F&1\\1&0\end{pmatrix},\qquad
(g^{ab})=\begin{pmatrix}0&1\\1&-2F\end{pmatrix}.
$$
横向分量为 $g_{AB}=g^{AB}=-\delta_{AB}$，这里 $A,B=y,z$，四维行列式为 $g=-1$。

只有 $g_{uu}$ 随坐标改变。代入克里斯托夫符号公式，得到可能非零的符号
$$
\Gamma^v_{uu}=F_{,u},\qquad
\Gamma^v_{uA}=\Gamma^v_{Au}=F_{,A},\qquad
\Gamma^A_{uu}=F_{,A}.
$$
采用 $R^i{}_{klm}=\partial_l\Gamma^i_{mk}-\partial_m\Gamma^i_{lk} +\Gamma^i_{lj}\Gamma^j_{mk}-\Gamma^i_{mj}\Gamma^j_{lk}$。在 $R^A{}_{uBu}$ 中，连接系数的乘积项因 $\Gamma^u_{ij}=0$ 以及所有带下标 $v$ 的连接系数为零而消失，导数项只剩 $\partial_B\Gamma^A_{uu}=\partial_A\partial_B F$。降下第一个指标得到
$$
R_{AuBu}=-\partial_A\partial_B F.
$$
其余分量为零或由曲率对称性得到。由于 $g^{uu}=0$，缩并后只有
$$
R_{uu}=g^{AB}R_{AuBu}=\partial_y^2F+\partial_z^2F
$$
可能非零。所得条件是精确的，因为计算没有对 $F$ 作小量展开。因此
$$
\boxed{(\partial_y^2+\partial_z^2)f(t-x,y,z)=0.}
$$
也就是说，对每个固定的 $t-x$，$f$ 必须是横向坐标 $y,z$ 的调和函数。材料中写在 $f$ 后的等号应属于 $\Delta_\perp f=0$。

### 平直情形与平面波

若 $F$ 对 $y,z$ 至多为一次，横向二阶导数全部为零，时空局部平直。若取
$$
F(u,y,z)=yzF_1(u)+\frac12(y^2-z^2)F_2(u),
$$
横向拉普拉斯自动为零，并且
$$
R_{yuzu}=-F_1(u),\qquad R_{yuyu}=-R_{zuzu}=-F_2(u).
$$
此时曲率在每个波面 $t-x=\text{常数}$ 上相同。波面随时间沿 $x$ 轴正向传播，任意函数 $F_1,F_2$ 分别给出两个独立的偏振分量。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：在坐标 $u = (t - x) / \sqrt{2}, v = (t + x) / \sqrt{2}, y, z$ 中最容易计算里奇张量，在其中

$$
\mathrm{d} s ^ {2} = - \mathrm{d} y ^ {2} - \mathrm{d} z ^ {2} + 2 \mathrm{d} u \mathrm{d} v + 2 f (u, y, z) \mathrm{d} u ^ {2}.
$$

除了 $g_{22} = g_{33} = -1$ 之外，只有下列度规张量的分量不为零： $g_{uu} = 2f, g_{uv} = 1$ ；在这种情况下 $g^{vv} = -2f, g^{uv} = 1$ ，而行列式 $g = -1$ 。按照（92.1）进行直接计算，针对不为零的曲率张量的分量，给出下列结果：

$$
R _ {y u y u} = - \frac {\partial^ {2} f}{\partial y ^ {2}}, \quad R _ {z u z u} = - \frac {\partial^ {2} f}{\partial z ^ {2}}, \quad R _ {y u z u} = - \frac {\partial^ {2} f}{\partial y \partial z}.
$$

里奇张量唯一的非零分量是： $R_{uu} = \Delta f$ ，其中 $\Delta$ 是关于坐标 $y, z$ 的拉普拉斯算符。这样一来，爱因斯坦方程是： $\Delta f = 0$ ，就是说，函数 $f(t - x, y, z) = 0$ 应该是关于变量 $y, z$ 的调和函数。

如果函数 $f$ 不依赖于 $y, z$ 或者和这些变量是线性关系，那么场就不存在——时空是平直的（曲率张量为零）. 关于 $y, z$ 的二次函数

$$
f (u, y, z) = y z f _ {1} (u) + \frac {1}{2} (y ^ {2} - z ^ {2}) f _ {2} (u)
$$

对应向 $x$ 轴的正方向传播的平面波；实际上，曲率张量在这样的场中只依赖于 $t - x$ ：

$$
R _ {y u z u} = - f _ {1} (u), \quad R _ {y u y u} = - R _ {z u z u} = - f _ {2} (u).
$$

对应于波的两个可能的偏振，在这种情况下度规包含两个任意的函数 $f_{1}(u)$ 和 $f_{2}(u)$ .

---
