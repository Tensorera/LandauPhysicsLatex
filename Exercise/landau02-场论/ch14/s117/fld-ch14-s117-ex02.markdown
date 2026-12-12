## 题面

> [中文第 2 卷 · §117 · 第 2 题 · 原书 PDF 第 446 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s117-problems.tex) / [英文第 2 卷 · §103 · 第 2 题 · 原书 PDF 第 330 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s103-problems.tex)

在上一题的真空度规问题中，改取指数矩阵 $\lambda_{\alpha}^{\ \beta}$ 有两个相同的特征值 $p_2=p_3$。求式（117.6）的度规解。

## 解答

### 解题思路

重根需要分两种情形处理。若重根有两个独立的特征向量，各方向仍是幂律。若重根只有一个独立的特征向量，约当块会在积分时产生 $\ln x$，而度规的对称性将决定哪些分量含有这个对数。

### 指数与可对角化的解

记重根为 $p$。方程（117.6）为 $G'=2PG/x$，其中 $G=(g_{\alpha\beta})$，$P$ 是常数指数矩阵，撇号表示对 $x$ 求导。真空约束 $\operatorname{tr}P=\operatorname{tr}P^2=1$ 给出
$$
p_1+2p=1,\qquad p_1^2+2p^2=1.
$$
代入 $p_1=1-2p$，得 $2p(3p-2)=0$，故
$$
\boxed{(p_1,p_2,p_3)=(1,0,0)\quad\text{或}\quad(-1/3,2/3,2/3).}
$$
若 $P$ 可对角化，重根子空间内的常数度规块也能选基对角化。取自变量为类时坐标 $t$，便得到通常的卡斯纳解
$$
ds^2=dt^2-t^{2p_1}(dx^1)^2
-t^{2p}\bigl[(dx^2)^2+(dx^3)^2\bigr].
$$
若取类空自变量 $x$，同样的幂律积分给出 $g_{00}=-1$、$g_{\alpha\alpha}=\epsilon_\alpha x^{2p_\alpha}$，其中恰有一个 $\epsilon_\alpha=+1$，其余为 $-1$。

### 含约当块的对数解

若重根只有一个独立特征向量，就在重根子空间中取实约当基。不同特征值的子空间在度规下正交，因此 $g_{12}=g_{13}=0$。归一化非零的约当项后，方程组可写为
$$
g'_{11}=\frac{2p_1}{x}g_{11},\qquad
g'_{2\alpha}=\frac{2p}{x}g_{2\alpha},\qquad
g'_{3\alpha}=\frac{2p}{x}g_{3\alpha}+\frac{1}{x}g_{2\alpha},
\qquad \alpha=2,3.
$$
第二式直接给出 $g_{2\alpha}=A_\alpha x^{2p}$。把第三式乘以积分因子 $x^{-2p}$，就得到 $(x^{-2p}g_{3\alpha})'=A_\alpha/x$。于是
$$
g_{3\alpha}=x^{2p}\bigl[A_\alpha\ln(x/x_*)+B_\alpha\bigr],
$$
其中 $x_*>0$ 是参考尺度。要求 $g_{32}=g_{23}$ 对所有 $x$ 成立，便有 $A_2=0$、$B_2=A_3$。二阶度规块的行列式因此为 $-A_3^2x^{4p}$。度规非退化要求 $A_3\ne0$，而负行列式说明这个块已含一个类时方向，所以自变量 $x$ 和第一坐标方向均为类空。

用 $x^1$ 的标度归一化 $g_{11}$，用 $x^2,x^3$ 的标度归一化 $|A_3|$，再把 $B_3$ 吸收到对数的常数中。最终得到
$$
\boxed{
ds^2=-dx^2-x^{2p_1}(dx^1)^2
+\epsilon x^{2p}\left[2\,dx^2\,dx^3+\ln(x/a)(dx^3)^2\right],
\qquad \epsilon=\pm1.
}
$$
这里 $dx$ 是单一自变量 $x$ 的微分，$dx^2$ 在交叉项中是坐标 $x^2$ 的微分。$a>0$，两个带符号的项在上述归一化下取同一个 $\epsilon$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We know from the general theory of linear differential equations that in this case the system (103.7) can be brought to the following canonical form:

$$
g _ {1 1} = \frac {2 p _ {1}}{x} g _ {1 1}, \quad \dot {g} _ {2 \alpha} = \frac {2 p _ {2}}{x} g _ {2 \alpha}, \quad \dot {g} _ {3 \alpha} = \frac {2 p _ {2}}{x} g _ {3 \alpha} + \frac {\lambda}{x} g _ {2 \alpha}, \quad a = 2, 3,
$$

where $\lambda$ is a constant. If $\lambda = 0$ , we return to (103.9). If $\lambda \neq 0$ , we can put $\lambda = 1$ ; then

$$
g _ {1 1} = - t ^ {2 p _ {1}}, \quad g _ {2 \alpha} = a _ {\alpha} x ^ {2 p _ {2}}, \quad g _ {3 \alpha} = b _ {\alpha} t ^ {2 p _ {2}} + a _ {\alpha} x ^ {2 p _ {2}} \ln x.
$$

From the condition $g_{23}=g_{32}$ , we find that $a_{2}=0$ , $a_{3}=b_{2}$ . By appropriate choice of scale along the $x^{2}$ and $x^{3}$ axes, we finally bring the metric to the following form:

$$
d s ^ {2} = - d x ^ {2} - x ^ {2 p _ {1}} (d x ^ {1}) ^ {2} \pm 2 x ^ {2 p _ {2}} d x ^ {2} d x ^ {3} \pm x ^ {2 p _ {2}} \ln \frac {x}{a} (d x ^ {3}) ^ {2}.
$$

The numbers $p_{1}, p_{2}$ can have the values 1,0 or -1/3, 2/3.

[Source: The Classical Theory of Fields, §103, Problem 2, English PDF p. 330.]

---
