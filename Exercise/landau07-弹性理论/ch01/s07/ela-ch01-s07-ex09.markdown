## 题面

> [中文第 7 卷 · §7 · 第 9 题 · 原书 PDF 第 36 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex) / [英文第 7 卷 · §7 · 第 9 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch01-ex-s07-problems.tex)

导出无体力时均匀各向同性弹性体的平衡方程，要求只用应力张量的分量表示。

## 解答

### 解题思路

应力的三个散度方程直接来自力平衡。还要保证应力经胡克定律换算出的六个应变分量能由同一个位移场产生，因此应先消去位移，得到应变的相容条件，再把它改写成应力方程。

### 应变相容条件

取笛卡儿坐标，记 $\partial_i=\partial/\partial x_i$，重复指标求和，$\Delta=\partial_l\partial_l$。无体力时的三个力平衡方程为

$$
\partial_k\sigma_{ik}=0.
$$

小应变由同一个位移场给出，$\varepsilon_{ik}=(\partial_k u_i+\partial_i u_k)/2$。代入此定义并交换混合偏导的次序，可以逐项验证

$$
\partial_l\partial_m\varepsilon_{ik}
+\partial_i\partial_k\varepsilon_{lm}
=\partial_k\partial_m\varepsilon_{il}
+\partial_i\partial_l\varepsilon_{km}.
$$

例如，取 $(i,k,l,m)=(1,1,2,2)$，就得到 $\partial_2^2\varepsilon_{11}+\partial_1^2\varepsilon_{22}=2\partial_1\partial_2\varepsilon_{12}$。三维中有六个独立关系，对应指标组合 $1122$、$1133$、$2233$、$1123$、$2213$ 和 $3312$。令 $m=l$ 并求和，得到等价的六个缩并条件

$$
\Delta\varepsilon_{ik}
+\partial_i\partial_k\varepsilon_{ll}
=\partial_k\partial_l\varepsilon_{il}
+\partial_i\partial_l\varepsilon_{kl}.
$$

三个对角缩并式分别给出 $1122$、$1133$、$2233$ 三个关系左、右差的两两之和，三式联立可恢复各个差。三个非对角缩并式分别给出另三个关系。缩并式左边的第二项是应变迹 $\varepsilon_{ll}$ 的二阶导数，给出的英文式在此处出现了错误的指标。

### 只含应力的方程

设 $E$ 为杨氏模量，$\nu$ 为泊松比，记应力迹 $S=\sigma_{ll}$。逆胡克定律给出

$$
E\varepsilon_{ik}=(1+\nu)\sigma_{ik}-\nu\delta_{ik}S,\qquad
E\varepsilon_{ll}=(1-2\nu)S.
$$

由平衡方程，还有 $E\partial_l\varepsilon_{il}=-\nu\partial_i S$。将这些式子代入缩并的相容条件，得到

$$
(1+\nu)\Delta\sigma_{ik}
-\nu\delta_{ik}\Delta S+\partial_i\partial_k S=0.
$$

对 $i,k$ 取迹，得 $2(1-\nu)\Delta S=0$。对稳定的各向同性弹性材料，$\nu<1/2$，故 $\Delta S=0$。所求方程可写成

$$
\boxed{
\partial_k\sigma_{ik}=0,\qquad
(1+\nu)\Delta\sigma_{ik}
+\partial_i\partial_k\sigma_{ll}=0.
}
$$

应力迹 $\sigma_{ll}$ 为调和函数。再对第二式作用一次 $\Delta$，由 $\Delta S=0$ 得到 $\Delta^2\sigma_{ik}=0$，即每个应力分量都是双调和函数。

若另有空间上恒定的体力密度 $f_i$，力平衡改为 $\partial_k\sigma_{ik}+f_i=0$。推导应力相容方程时只用到应力散度的导数，而 $\partial_j f_i=0$，所以第二式仍然成立。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required system of equations contains the three equations

$$
\partial \sigma_ {i k} / \partial x _ {k} = 0\tag{1}
$$

and also the equations resulting from the fact that the six different components of $u_{ik}$ are not independent quantities. To derive these equations, we first write down the system of differential relations satisfied by the components of the tensor $u_{ik}$ . It is easy to see that the quantities

$$
u _ {i k} = \frac {1}{2} \left(\frac {\partial u _ {i}}{\partial x _ {k}} + \frac {\partial u _ {k}}{\partial x _ {i}}\right)
$$

satisfy identically the relations

$$
\frac {\partial^ {2} u _ {i k}}{\partial x _ {l} \partial x _ {m}} + \frac {\partial^ {2} u _ {l m}}{\partial x _ {i} \partial x _ {k}} = \frac {\partial^ {2} u _ {i l}}{\partial x _ {k} \partial x _ {m}} + \frac {\partial^ {2} u _ {k m}}{\partial x _ {i} \partial x _ {l}}.
$$

Here there are only six essentially different relations, namely those corresponding to the following values of i, k, l, m: 1122, 1133, 2233, 1123, 2213, 3312. All these are retained if the above tensor equation is contracted with respect to l and m:

$$
\triangle u _ {i k} + \frac {\partial^ {2} u _ {i l}}{\partial x _ {i} \partial x _ {k}} = \frac {\partial^ {2} u _ {i l}}{\partial x _ {k} \partial x _ {l}} + \frac {\partial^ {2} u _ {k l}}{\partial x _ {i} \partial x _ {l}}.\tag{2}
$$

Substituting here $u_{ik}$ in terms of $\sigma_{ik}$ according to (5.12) and using (1), we obtain the required equations:

$$
(1 + \sigma) \triangle \sigma_ {i k} + \frac {\partial^ {2} \sigma_ {l l}}{\partial x _ {i} \partial x _ {k}} = 0.\tag{3}
$$

These equations remain valid in the presence of external forces constant throughout the body.

Contracting equation (3) with respect to the suffixes $i$ and $k$ , we find that $\triangle \sigma_{ii} = 0$ , i.e. $\sigma_{ii}$ is a harmonic function. Taking the Laplacian of equation (3), we then find that $\triangle \triangle \sigma_{ik} = 0$ , i.e. the components $\sigma_{ik}$ are biharmonic functions. These results follow also from (7.6) and (7.7), since $\sigma_{ik}$ and $u_{ik}$ are linearly related.

---
