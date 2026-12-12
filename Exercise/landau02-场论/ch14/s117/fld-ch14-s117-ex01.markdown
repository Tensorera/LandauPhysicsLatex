## 题面

> [中文第 2 卷 · §117 · 第 1 题 · 原书 PDF 第 445 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s117-problems.tex) / [英文第 2 卷 · §103 · 第 1 题 · 原书 PDF 第 330 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s103-problems.tex)

在 §117 的真空度规中，各度规分量只依赖于坐标 $x^0$。当方程（117.6）中的实矩阵 $\lambda_{\alpha}^{\ \beta}$ 有一个实特征值 $p_3$ 和一对非实共轭特征值 $p_{1,2}=p'\pm \mathrm{i}p''$ 时，求该方程的实度规解。这里 $p''\ne 0$。

## 解答

### 解题思路

先用度规的对称性判断复特征值需要怎样的度规号差，再把共轭特征值合成一个实二阶矩阵块。这个矩阵块的指数给出度规中的对数振荡，真空方程的迹条件则确定实特征值的范围。

### 确定坐标的性质与真空约束

采用号差 $(+---)$，将度规写成
$$
ds^2=g_{00}(dx^0)^2+G_{\alpha\beta}(x^0)\,dx^\alpha dx^\beta,
\qquad G_{\alpha\beta}=g_{\alpha\beta}.
$$
在非平凡的幂律分支上，平移并适当归一化 $x^0$ 后，式（117.6）可按矩阵形式写作
$$
G'=\frac{2}{x}PG,\qquad
\operatorname{tr}P=1,\qquad \operatorname{tr}P^2=1,
$$
其中 $P$ 是由常系数矩阵给出的指数矩阵，特征值为题中的 $p_i$，撇号表示对单一自变量 $x$ 求导。具体地，令 $K=G'G^{-1}/2$，真空方程给出 $K'+(\operatorname{tr}K)K=0$ 和 $\operatorname{tr}(K'+K^2)=0$。代入 $K=P/x$ 即得两个迹条件，它们对类时和类空自变量都成立。

由 $G'=G'^{\,T}$ 可知 $PG=GP^T$，等价于 $P$ 关于双线性形式 $G^{-1}$ 自伴。如果 $x^0$ 是类时坐标，$G$ 为负定矩阵，这样的实自伴矩阵只能有实特征值。因此该分支要求 $x^0=x$ 为类空坐标，取 $g_{00}=-1$，$G$ 的号差为 $(+--)$。

### 解出实度规并限制指数

在共轭特征值张成的实平面内，可把 $P$ 写成 $p'\mathbf 1+p''J$，其中
$$
J=\begin{pmatrix}0&-1\\1&0\end{pmatrix},
\qquad J^2=-\mathbf 1.
$$
$PG=GP^T$ 使这个平面与第三方向的度规交叉项为零，并使平面内的对称块迹为零。平面内作常数旋转和缩放，可使该块在某个参考位置正比于 $\operatorname{diag}(-1,1)$。积分 $G'=2PG/x$ 时，用
$$
\exp(\theta J)=\mathbf 1\cos\theta+J\sin\theta,
\qquad \theta=2p''\ln(x/a).
$$
在 $x>0$ 取适当的坐标归一化，得到
$$
\begin{aligned}
g_{11}&=-x^{2p'}\cos\theta,&
g_{22}&=x^{2p'}\cos\theta,&
g_{12}&=-x^{2p'}\sin\theta,\\
g_{33}&=-x^{2p_3},&
g_{13}&=g_{23}=0,&
g_{00}&=-1.
\end{aligned}
$$
$a>0$ 是对数相位的参考尺度。单独缩放 $x$ 会同时改变径向度规的归一化和各幂律系数。平面内度规块的行列式为 $-x^{4p'}$，所以它始终有一正一负两个方向。全度规的行列式满足
$$
-g=-g_{00}\det G=x^{4p'+2p_3}=x^2.
$$

最后，两个迹条件给出
$$
2p'+p_3=1,\qquad 2(p'^2-p''^2)+p_3^2=1.
$$
消去 $p'$，得
$$
p'=\frac{1-p_3}{2},\qquad
p''^2=\frac{(3p_3+1)(p_3-1)}{4}.
$$
由于 $p''^2>0$，实根的范围是 $\boxed{p_3<-1/3\ \text{或}\ p_3>1}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In this case the parameter $x^0$ , on which all the quantities depend, must have spacelike character; we denote it by $x$ . Correspondingly, we must now have $g_{00} = -1$ in (102.2). Equations (103.3-4) are not changed.

The vectors $\mathbf{n}^{(1)}$ , $\mathbf{n}^{(2)}$ in (103.8) become complex: $\mathbf{n}^{(1,2)} = (\mathbf{n}' \pm i\mathbf{n}'')/\sqrt{2}$ , where $\mathbf{n}'$ , $\mathbf{n}''$ are unit vectors. Choosing the axes $x^1, x^2, x^3$ along the directions $\mathbf{n}'$ , $\mathbf{n}''$ , $\mathbf{n}^{(3)}$ , we obtain the solution in the form

$$
\begin{array}{c} - g _ {1 1} = g _ {2 2} = x ^ {2 p ^ {\prime}} \cos \left(2 p ^ {\prime \prime} \ln \frac {x}{a}\right), \qquad g _ {1 2} = - x ^ {2 p ^ {\prime}} \sin \left(2 p ^ {\prime \prime} \ln \frac {x}{a}\right), \\ g _ {3 3} = - x ^ {2 p _ {3}}, \qquad - g = - g _ {0 0} | g _ {\alpha \beta} | = x ^ {2}, \end{array}
$$

where a is a constant (which can no longer be eliminated by a scale change along the x axis, without changing other coefficients in the expressions given). The numbers, $p_{1}$ , $p_{2}$ , $p_{3}$ again satisfy the relations (103.10), where the real number $p_{3}$ is either < -1/3 or > 1.

[Source: The Classical Theory of Fields, §103, Problem 1, English PDF p. 330.]

---
