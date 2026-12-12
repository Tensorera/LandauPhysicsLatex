## 题面

> [中文第 7 卷 · §26 · 第 1 题 · 原书 PDF 第 136 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s26-problems.tex) / [英文第 7 卷 · §26 · 第 1 题 · 原书 PDF 第 132 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch03-ex-s26-problems.tex)

将各向同性物体的弹性能写成三阶近似下的一般形式。

## 解答

### 解题思路

各向同性要求能量只依赖应变张量的标量不变量。先用应变的三个主值找齐二次和三次不变量，再代入含位移梯度二次项的有限应变，因为该二次项与线性应变相乘也会产生三阶能量。

### 用应变不变量写出弹性能

以无应力状态为参考构形，并把该状态的能量密度取为零。设 $u_i$ 为位移分量，$G_{ik}=\partial u_i/\partial x_k$ 为对参考坐标的位移梯度。记有限应变张量为 $\boldsymbol U$，

$$
U_{ik}=\frac12(G_{ik}+G_{ki}+G_{li}G_{lk}).
$$

以下重复指标从 $1$ 到 $3$ 求和。设 $\boldsymbol U$ 的三个主值为 $\eta_1,\eta_2,\eta_3$。旋转不会改变各向同性材料的能量，因此其各阶项都是这三个主值的对称多项式。令 $p_j=\sum_a\eta_a^j=\operatorname{tr}(\boldsymbol U^j)$。二次项有两种单项式类型 $\eta_i^2$、$\eta_i\eta_j$，可用 $p_2,p_1^2$ 表示。三次项有三种类型 $\eta_i^3$、$\eta_i^2\eta_j$、$\eta_1\eta_2\eta_3$，可用 $p_3,p_1p_2,p_1^3$ 表示。例如 $p_1p_2-p_3$ 给出所有 $\eta_i^2\eta_j$ 项，而 $p_1^3-3p_1p_2+2p_3=6\eta_1\eta_2\eta_3$。

无应力参考态使一次项为零。二次能量由剪切模量 $\mu$ 和体积模量 $K$ 决定，将它写成 $\mu(p_2-p_1^2/3)+Kp_1^2/2$，便可分别识别偏应变和体积应变的贡献。于是每单位参考体积的弹性能密度为

$$
\boxed{\mathcal E=
\mu U_{ik}U_{ik}
+\left(\frac K2-\frac{\mu}{3}\right)(U_{ll})^2
+\frac A3 U_{ik}U_{il}U_{kl}
+B\,U_{ik}U_{ik}\,U_{ll}
+\frac C3(U_{ll})^3+O(G^4).}
$$

$A,B,C$ 是三阶弹性常数，量纲与 $\mu,K$ 相同。$A$ 项是 $\operatorname{tr}(\boldsymbol U^3)$，其缩并为 $U_{ik}U_{il}U_{kl}$。英文材料中写出的 $U_{ik}U_{ll}U_{kl}$ 留下了自由指标，须按上述三次标量修正。

### 展开为位移梯度的三次式

记 $\boldsymbol S=(\boldsymbol G+\boldsymbol G^{\mathsf T})/2$、$\boldsymbol Q=\boldsymbol G^{\mathsf T}\boldsymbol G/2$，则 $\boldsymbol U=\boldsymbol S+\boldsymbol Q$。二次能量需要保留 $\boldsymbol S$ 与 $\boldsymbol Q$ 的交叉项，三次能量只需代入 $\boldsymbol S$。具体地，

$$
\begin{aligned}
\operatorname{tr}(\boldsymbol U^2)
&=\frac14(G_{ik}+G_{ki})^2
+G_{ik}G_{li}G_{lk}+O(G^4),\\
(\operatorname{tr}\boldsymbol U)^2
&=(G_{ll})^2+G_{ll}G_{ik}G_{ik}+O(G^4),\\
(\operatorname{tr}\boldsymbol U)\operatorname{tr}(\boldsymbol U^2)
&=\frac12G_{ll}(G_{ik}G_{ik}+G_{ik}G_{ki})+O(G^4).
\end{aligned}
$$

计算 $\operatorname{tr}(\boldsymbol S^3)$ 时，利用迹在循环置换和转置下不变，把展开式中的八项合并，得到

$$
\operatorname{tr}(\boldsymbol S^3)
=\frac14 G_{ik}G_{kl}G_{li}
+\frac34 G_{ik}G_{li}G_{lk}.
$$

代入并整理，得到所求的位移梯度形式

$$
\boxed{
\begin{aligned}
\mathcal E={}&
\frac{\mu}{4}(G_{ik}+G_{ki})^2
+\left(\frac K2-\frac{\mu}{3}\right)(G_{ll})^2\\
&+\left(\mu+\frac A4\right)G_{ik}G_{li}G_{lk}
+\left(\frac{B+K}{2}-\frac{\mu}{3}\right)G_{ll}G_{ik}G_{ik}\\
&+\frac A{12}G_{ik}G_{kl}G_{li}
+\frac B2 G_{ll}G_{ik}G_{ki}
+\frac C3(G_{ll})^3+O(G^4).
\end{aligned}}
$$

其中 $(G_{ik}+G_{ki})^2$ 表示对 $i,k$ 求和的平方缩并。英文材料中的 $1/i2$ 对应 $1/12$，它来自 $A/3$ 乘以 $\operatorname{tr}(\boldsymbol S^3)$ 中的 $1/4$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. From the components of a symmetrical tensor of rank two we can form two quadratic scalars ( $u_{ik}^2$ and $u_{ii}^2$ ) and three cubic scalars ( $u_{ii}^3$ , $u_{ii}u_{ik}^2$ and $u_{ik}u_{ii}u_{ki}$ ). Hence the most general scalar containing terms quadratic and cubic in $u_{ik}$ , with scalar coefficients (since the body is isotropic), is

$$
\mathcal {E} = \mu u _ {i k} ^ {2} + (\frac {1}{2} K - \frac {1}{3} \mu) u _ {l l} ^ {2} + \frac {1}{3} A u _ {i k} u _ {l l} u _ {k l} + B u _ {i k} ^ {2} u _ {l l} + \frac {1}{3} C u _ {l l} ^ {3};
$$

the coefficients of $u_{ik}^{2}$ and $u_{ii}^{2}$ have been expressed in terms of the moduli of compression and rigidity, and A, B, C are three new constants. Substituting the expression (26.1) for $u_{ik}$ and retaining terms up to and including the third order, we find the elastic energy to be

$$
\begin{array}{r l} & {\mathcal {E} = \frac {1}{4} \mu \bigg (\frac {\partial u _ {i}}{\partial x _ {k}} + \frac {\partial u _ {k}}{\partial x _ {i}} \bigg) ^ {2} + (\frac {1}{2} K - \frac {1}{3} \mu) \bigg (\frac {\partial u _ {l}}{\partial x _ {l}} \bigg) ^ {2} +} \\ & {+ (\mu + \frac {1}{4} A) \frac {\partial u _ {i}}{\partial x _ {k}} \frac {\partial u _ {l}}{\partial x _ {i}} \frac {\partial u _ {l}}{\partial x _ {k}} + (\frac {1}{2} B + \frac {1}{2} K - \frac {1}{3} \mu) \frac {\partial u _ {l}}{\partial x _ {l}} \bigg (\frac {\partial u _ {i}}{\partial x _ {k}} \bigg) ^ {2} +} \\ & {+ \frac {1}{i 2} A \frac {\partial u _ {i}}{\partial x _ {k}} \frac {\partial u _ {k}}{\partial x _ {l}} \frac {\partial u _ {l}}{\partial x _ {i}} + \frac {1}{2} B \frac {\partial u _ {i}}{\partial x _ {k}} \frac {\partial u _ {k}}{\partial x _ {i}} \frac {\partial u _ {l}}{\partial x _ {l}} + \frac {1}{3} C \bigg (\frac {\partial u _ {l}}{\partial x _ {l}} \bigg) ^ {3}.} \end{array}
$$

---
