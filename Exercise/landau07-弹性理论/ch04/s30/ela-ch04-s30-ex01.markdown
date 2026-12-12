## 题面

> [中文第 7 卷 · §30 · 第 1 题 · 原书 PDF 第 157 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s30-problems.tex) / [英文第 7 卷 · §30 · 第 1 题 · 原书 PDF 第 153 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s30-problems.tex)

一群平行刃型位错可沿同一滑移面上的一段直线滑移。外加剪切应力均匀，$p(x)=p_0$。求线段只有一端设有障碍物时，以及两端均设有障碍物时，位错的连续分布。

## 解答

### 解题思路

分布区内每条可动位错都满足外加剪切应力与其他位错产生的剪切应力相抵消，因此密度满足一个主值积分方程。用一个解析函数表示这项积分，其实部给出平衡条件，虚部给出密度，再用总伯格斯矢量和端点条件确定解。

### 平衡方程与总量条件

令 $\rho(x)$ 为单位长度的带符号伯格斯矢量密度，$B=\int\rho(x)\,\mathrm dx$ 为其总量。设 $\mu$ 为剪切模量，$\nu$ 为泊松比，并记 $D=\mu/[2\pi(1-\nu)]$。同一滑移面上的一条刃型位错在相距 $x-t$ 处产生的剪切应力为 $Db/(x-t)$。叠加后，分布区内满足

$$
p_0+D\,\operatorname{PV}\int_{a_1}^{a_2}\frac{\rho(t)}{x-t}\,\mathrm dt=0.
$$

定义 $q=p_0/D$ 和函数

$$
F(z)=\int_{a_1}^{a_2}\frac{\rho(t)}{z-t}\,\mathrm dt.
$$

由 $1/(x-t+i0)=\operatorname{PV}[1/(x-t)]-i\pi\delta(x-t)$，区间上侧边界值和无穷远条件为

$$
F(x+i0)=-q-i\pi\rho(x),\qquad
F(z)=\frac{B}{z}+O(z^{-2}).
$$

因此只要构造出满足这些条件及端点行为的 $F$，就能从它的虚部读出密度。若每条位错的伯格斯分量相同且为 $b$，则数密度为 $\rho/b$。

### 只有右端有障碍物

设右端 $a_2$ 是障碍物，左端 $a_1$ 为自由端。自由端的密度趋于零，障碍物处允许出现可积分的逆平方根发散。取

$$
F(z)=q\left(\sqrt{\frac{z-a_1}{z-a_2}}-1\right),
$$

其中根号在无穷远趋于 $1$。在区间内从上半平面取极限时，根号为 $-i\sqrt{(x-a_1)/(a_2-x)}$，给出

$$
\boxed{\rho(x)=\frac{p_0}{\pi D}\sqrt{\frac{x-a_1}{a_2-x}},
\qquad a_1<x<a_2.}
$$

将根号在无穷远展开，$F(z)=q(a_2-a_1)/(2z)+O(z^{-2})$。与总量条件比较得到

$$
\boxed{a_2-a_1=\frac{2BD}{p_0}.}
$$

右端堆积要求 $B/p_0>0$，此时外应力推动该符号的位错向右。若推动方向相反，单端堆积应由左端障碍物阻挡，分布可通过反射坐标得到。

障碍物右侧 $x>a_2$ 的总剪切应力为

$$
\sigma_{xy}(x)=p_0+DF(x)=p_0\sqrt{\frac{x-a_1}{x-a_2}}.
$$

因此当 $0<x-a_2\ll a_2-a_1$ 时，

$$
\sigma_{xy}(x)\simeq p_0\sqrt{\frac{a_2-a_1}{x-a_2}}.
$$

### 两端都有障碍物

令线段为 $[-L,L]$。两端都允许有可积分的逆平方根发散，取

$$
F(z)=-q+\frac{qz+B}{\sqrt{z^2-L^2}},
$$

其中平方根在无穷远与 $z$ 同阶且比值趋于 $1$。这个分支保证 $F(z)=B/z+O(z^{-2})$。在区间上侧，平方根为 $i\sqrt{L^2-x^2}$，从而

$$
\boxed{
\rho(x)=\frac{1}{\pi\sqrt{L^2-x^2}}
\left(B+\frac{p_0}{D}x\right),
\qquad -L<x<L.
}
$$

含 $x$ 的项为奇函数，对总量的贡献为零。若位错全为同号，并且占据整个区间，密度必须全程同号，要求 $|B|\ge |p_0|L/D$。若同号位错的总量更小，分布会从上游端脱开，成为只有下游端受阻的堆积。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When there is an obstacle at one end $(a_{2})$ the calculation of the integral (30.13) gives

$$
\rho (x) = \frac {p _ {0}}{\pi D} \sqrt {\frac {x - a _ {1}}{a _ {2} - x}}.
$$

The condition (30.9) determines the length of the segment occupied by dislocations: $a_{2}-a_{1}=2BD/P_{0}$ . Beyond the obstacle there is a concentration of stresses near it according to

$$
\sigma_ {x y} \cong p _ {0} \sqrt {\frac {a _ {2} - a _ {1}}{x - a _ {2}}}.
$$

For a segment of length $2L$ bounded by two obstacles we take the origin of $x$ at the midpoint and obtain from (30.12)

$$
\rho (x) = \frac {1}{\pi \sqrt {(L ^ {2} - x ^ {2})}} \left(\frac {p _ {0}}{D} x + B\right).
$$

---
