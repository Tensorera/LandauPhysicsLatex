## 题面

> [中文第 1 卷 · §24 · 第 3 题 · 原书 PDF 第 90 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex) / [英文第 1 卷 · §24 · 第 3 题 · 原书 PDF 第 101 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s24-problems.tex)

求线性非对称三原子分子 $ABC$ 的小振动频率（图 30）。与第 1 题一样，假设势能只依赖于两条键的长度和键角。平衡键长 $AB$、$BC$ 分别为 $l_1,l_2$，平衡键角 $\angle ABC$ 为 $\pi$。

![原书图 30](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0090-1319.jpg>)

## 解答

### 解题思路

两条键的一阶伸长只取决于轴向位移差，可直接用这两个差建立耦合振动方程。横向则先写出键角变化，它对平移和刚体转动都为零，因此可从各原子对这一角度的贡献直接求弯曲频率。

### 两个纵向伸缩频率

从左到右给 $A,B,C$ 编号 $1,2,3$，记总质量为 $\mu=m_A+m_B+m_C$。令轴向位移为 $x_i$，两条键的伸长量为 $e_1=x_2-x_1$、$e_2=x_3-x_2$。一般的伸缩谐势能为
$$
U_{\mathrm{伸}}=\frac12 k_1 e_1^2+\frac12 k_1'e_2^2+h e_1e_2.
$$
其中 $k_1,k_1'$ 是两条键各自的刚度，$h$ 是混合刚度。题面允许 $h\ne0$，所附解答相当于取 $h=0$。

写 $\boldsymbol e=(e_1,e_2)^{\mathsf T}$，并定义
$$
B=\begin{pmatrix}-1&1&0\\0&-1&1\end{pmatrix},\qquad
M=\operatorname{diag}(m_A,m_B,m_C),\qquad
K=\begin{pmatrix}k_1&h\\ h&k_1'\end{pmatrix}.
$$
于是 $\boldsymbol e=B\boldsymbol x$，牛顿方程为 $M\ddot{\boldsymbol x}=-B^{\mathsf T}K\boldsymbol e$。整体平移在取键长差时已经消去，两条键的方程为
$$
\ddot{\boldsymbol e}+GK\boldsymbol e=0,\qquad
G=BM^{-1}B^{\mathsf T}=
\begin{pmatrix}
1/m_A+1/m_B&-1/m_B\\
-1/m_B&1/m_B+1/m_C
\end{pmatrix}.
$$
非对角元来自同一个中间原子 $B$，它沿轴移动时一条键伸长，另一条缩短。若取质心系，原子位移由 $\boldsymbol e$ 和 $m_Ax_1+m_Bx_2+m_Cx_3=0$ 唯一确定。

令 $\lambda=\omega^2$，特征方程为
$$
\begin{aligned}
0={}&\lambda^2-
\lambda\left[
k_1\left(\frac1{m_A}+\frac1{m_B}\right)
+k_1'\left(\frac1{m_B}+\frac1{m_C}\right)
-\frac{2h}{m_B}\right]\\
&+\frac{\mu}{m_A m_B m_C}(k_1k_1'-h^2).
\end{aligned}
$$
这里一次项系数由 $\operatorname{tr}(GK)$ 给出，常数项由 $\det G\det K$ 给出。两个根的正平方根就是稳定平衡时的纵向频率 $\omega_{\ell1},\omega_{\ell2}$。取 $h=0$ 即得所附解答的特征方程。

### 二重简并的横向弯曲频率

取一个通过分子轴的平面，记横向位移为 $\boldsymbol y=(y_1,y_2,y_3)^{\mathsf T}$。设 $l=(l_1+l_2)/2$，有符号的弯曲角及其系数向量为
$$
\delta=\frac{y_1-y_2}{l_1}+\frac{y_3-y_2}{l_2}
=\boldsymbol d^{\mathsf T}\boldsymbol y,\qquad
\boldsymbol d=
\begin{pmatrix}
1/l_1\\
-(1/l_1+1/l_2)\\
1/l_2
\end{pmatrix}.
$$
对整体平移 $\boldsymbol y\propto(1,1,1)^{\mathsf T}$ 和绕 $B$ 的微小刚体转动 $\boldsymbol y\propto(-l_1,0,l_2)^{\mathsf T}$，都有 $\delta=0$。在质心固定的振动中，两条刚体约束为
$$
m_Ay_1+m_By_2+m_Cy_3=0,\qquad
m_A l_1 y_1=m_C l_2 y_3.
$$
向量 $M^{-1}\boldsymbol d$ 同时满足这两条条件，给出了这一平面内唯一的弯曲振型。

取弯曲势能 $U_{\mathrm{弯}}=k_2l^2\delta^2/2$。共线平衡构型绕分子轴的旋转对称性排除了伸缩和一阶横向弯曲之间的谐耦合。横向牛顿方程和由它导出的角度方程为
$$
M\ddot{\boldsymbol y}=-k_2l^2\boldsymbol d\,\delta,
\qquad
\ddot\delta=-k_2l^2\boldsymbol d^{\mathsf T}M^{-1}\boldsymbol d\,\delta.
$$
于是
$$
\begin{aligned}
\omega_{\mathrm t}^2
&=k_2l^2
\left[
\frac{1}{m_A l_1^2}
+\frac{1}{m_B}\left(\frac1{l_1}+\frac1{l_2}\right)^2
+\frac{1}{m_C l_2^2}
\right]\\
&=\frac{k_2l^2}{l_1^2l_2^2}
\left(\frac{l_2^2}{m_A}+\frac{l_1^2}{m_C}+\frac{4l^2}{m_B}\right).
\end{aligned}
$$
两个互相垂直的横向方向具有相同的弯曲频率，故 $\omega_{\mathrm t}$ 二重简并。置 $m_C=m_A$、$l_1=l_2=l$ 后，得到 $\omega_{\mathrm t}^2=2k_2(2m_A+m_B)/(m_A m_B)$，与对称线性分子的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The longitudinal $(x)$ and transverse $(y)$ displacements of the atoms are related by

$$
\begin{array}{r} m _ {A} x _ {1} + m _ {B} x _ {2} + m _ {C} x _ {3} = 0, \qquad m _ {A} y _ {1} + m _ {B} y _ {2} + m _ {C} y _ {3} = 0, \\ m _ {A} l _ {1} y _ {1} = m _ {C} l _ {2} y _ {3}. \end{array}
$$

The potential energy of stretching and bending can be written as $\frac{1}{2} k_1(\delta l_1)^2 +\frac{1}{2} k_1'(\delta l_2)^2 +\frac{1}{2} k_2l^2\delta^2$ where $2l = l_{1} + l_{2}$ . Calculations similar to those in Problem 1 give

$$
\omega_ {1} ^ {2} = \frac {k _ {2} l ^ {2}}{l _ {1} ^ {2} l _ {2} ^ {2}} \left(\frac {l _ {1} ^ {2}}{m _ {C}} + \frac {l _ {2} ^ {2}}{m _ {A}} + \frac {4 l ^ {2}}{m _ {B}}\right)
$$

for the transverse vibrations and the quadratic (in $\omega^2$ ) equation

$$
\omega^ {4} - \omega^ {2} \left[ k _ {1} \left(\frac {1}{m _ {A}} + \frac {1}{m _ {B}}\right) + k _ {1} ^ {\prime} \left(\frac {1}{m _ {B}} + \frac {1}{m _ {C}}\right) \right] + \frac {\mu k _ {1} k _ {1} ^ {\prime}}{m _ {A} m _ {B} m _ {C}} = 0
$$

for the frequencies $\omega_{11}$ , $\omega_{12}$ of the longitudinal vibrations.

[Source: Mechanics, §24, Problem 3, English PDF p. 101.]

---
