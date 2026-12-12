## 题面

> [中文第 7 卷 · §10 · 第 2 题 · 原书 PDF 第 55 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s10-problems.tex)

试求立方晶体的弹性能对任意非零小应变均为正的条件。取坐标轴沿立方晶体的棱边，记 $\lambda_1=\lambda_{xxxx}$、$\lambda_2=\lambda_{xxyy}$、$\lambda_3=\lambda_{xyxy}$。

## 解答

### 解题思路

立方对称性使三个剪切应变与三个法向应变在能量中分开。法向应变可再分成三个方向共同伸缩的部分和体积一阶不变的部分，分别检查这些独立变形的能量即可。

### 分解弹性能并判断正定性

用 $u_{ik}$ 表示应变张量，记 $e_i=u_{ii}$，其中 $i=x,y,z$。立方晶体的弹性能密度为

$$
F=\frac{\lambda_1}{2}\sum_i e_i^2
+\lambda_2\sum_{i<j}e_i e_j
+2\lambda_3\sum_{i<j}u_{ij}^2.
$$

令 $\bar e=(e_x+e_y+e_z)/3$。由 $2\sum_{i<j}e_i e_j=(\sum_i e_i)^2-\sum_i e_i^2$，以及 $\sum_i(e_i-\bar e)=0$，有

$$
F=\frac32(\lambda_1+2\lambda_2)\bar e^2
+\frac12(\lambda_1-\lambda_2)\sum_i(e_i-\bar e)^2
+2\lambda_3\sum_{i<j}u_{ij}^2.
$$

共同伸缩、零和的法向变形和纯剪切均可单独发生，所以各项的系数必须为正。这也足以保证任意非零应变的能量为正。因此

$$
\boxed{\lambda_1+2\lambda_2>0,\qquad
\lambda_1-\lambda_2>0,\qquad \lambda_3>0.}
$$

前两个不等式相加时，取第二式的两倍，即得 $3\lambda_1>0$。故条件也可写成

$$
\boxed{\lambda_1>0,\qquad \lambda_3>0,\qquad
-\frac{\lambda_1}{2}<\lambda_2<\lambda_1.}
$$

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:式(10.10)的前两项构成三个独立变量 $u_{xx},u_{yy},u_{zz}$ 的一个二次型.这个二次型为正的条件是其系数行列式、它的一个子式和系数 $\lambda_{xxxx}$ 均为正.此外,式(10.10)的第三项也必须为正.由这些条件得出如下不等式

$$
\lambda_ {1} > 0, \quad \lambda_ {3} > 0, \quad - \frac {\lambda_ {1}}{2} <   \lambda_ {2} <   \lambda_ {1},
$$

式中记号为： $\lambda_{1} = \lambda_{xxxx},\lambda_{2} = \lambda_{xxyy},\lambda_{3} = \lambda_{xyxy}$

---
