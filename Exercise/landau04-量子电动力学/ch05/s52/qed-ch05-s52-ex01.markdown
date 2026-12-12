## 题面

> [中文第 4 卷 · §52 · 第 1 题 · 原书 PDF 第 213 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s52-problems.tex) / [英文第 4 卷 · §52 · 第 1 题 · 原书 PDF 第 209 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s52-problems.tex)

求氢原子能级的斯塔克分裂。设分裂小于精细结构能级间隔，但大于兰姆位移。

## 解答

### 解题思路

电场太弱，不能显著混合不同 $j$ 的精细结构能级，但可以混合同一 $n,j$ 下由兰姆位移微弱分开的两个相反宇称态。沿电场取量子化轴后，每个 $m$ 对应一个二阶矩阵，只需求出两态之间的电偶极矩阵元。

### 固定 $n,j,m$ 的微扰矩阵

取 $\mathbf E=E\mathbf e_z$，$E\ge0$。用 $e>0$ 表示元电荷大小，则电子的偶极矩为 $d_z=-ez$，斯塔克微扰为 $V=-Ed_z$。这里 $m$ 是总角动量在 $z$ 方向的磁量子数。

对固定的 $n,j$，令 $l=j+\tfrac12$。若 $l\le n-1$，同一 $n,j$ 下有两个轨道角动量分别为 $l$、$l-1$ 的态。它们的宇称相反，而 $d_z$ 是奇宇称算符，故两个对角元都为零。$d_z$ 是偶极算符的零球分量，只连接相同的 $m$。忽略这一对态的兰姆位移差，记

$$
d_{12}=\langle n,j,l-1,m|d_z|n,j,l,m\rangle.
$$

相对于这一对能级的共同未扰能量，能移 $\Delta$ 满足

$$
\det\begin{pmatrix}
-\Delta&-Ed_{12}\\
-Ed_{12}^{*}&-\Delta
\end{pmatrix}=0,
\qquad
\Delta_\pm=\pm E|d_{12}|.
$$

### 电偶极矩阵元的角向与径向因子

计算领先阶的矩阵元时，可使用非相对论氢原子径向函数 $R_{nl}$，并保留轨道与自旋耦合成 $j$ 的角向系数。令 $u=m-\tfrac12$、$v=m+\tfrac12$，分别为自旋向上和向下部分的轨道磁量子数。对同一个轨道磁量子数 $q$，

$$
\langle l-1,q|\cos\theta|l,q\rangle
=\sqrt{\frac{l^2-q^2}{(2l-1)(2l+1)}}.
$$

在 $l$ 态中，$j=l-\tfrac12$；在 $l-1$ 态中，$j=(l-1)+\tfrac12$。用这两种耦合的克莱布施–戈尔丹系数，并取 $l$ 态的自旋向上系数为负、自旋向下系数为正。两条自旋保持的通道分别贡献 $-(l^2-u^2)/[(2l-1)(2l+1)]$ 和 $(l^2-v^2)/[(2l-1)(2l+1)]$，故角向因子为

$$
\langle j,l-1,m|\cos\theta|j,l,m\rangle
=\frac{u^2-v^2}{(2l-1)(2l+1)}
=-\frac{m}{2j(j+1)}.
$$

玻尔半径记作 $a_0$。径向积分在通常的氢原子径向相位约定下为

$$
\int_0^\infty R_{n,l-1}(r)R_{nl}(r)\,r^3\,\mathrm dr
=-\frac32 n a_0\sqrt{n^2-l^2}.
$$

这个积分可由拉盖尔多项式的正交性得到。令 $x=2r/(na_0)$、$N=n-l-1$、$\alpha_L=2l+1$。写入两个径向函数后，积分的多项式部分是以 $x^{\alpha_L}e^{-x}$ 为权重的 $L_N^{\alpha_L}$ 与 $xL_{N+1}^{\alpha_L-2}$ 的内积。利用

$$
L_{N+1}^{\alpha_L-2}
=L_{N+1}^{\alpha_L}-2L_N^{\alpha_L}+L_{N-1}^{\alpha_L},
$$

其中 $L_{-1}^{\alpha_L}=0$，再用 $xL_k^{\alpha_L}$ 的三项递推，所得 $L_N^{\alpha_L}$ 项的系数为
$-(N+1+\alpha_L)-2(2N+\alpha_L+1)-N=-6n$。乘以正交积分 $(n+l)!/N!$ 和径向归一化因子 $\dfrac{na_0}{4n}\sqrt{\dfrac{(N+1)!\,N!}{(n+l-1)!\,(n+l)!}}$，即得到上式。

### 能移与两支的间隔

将径向积分、角向因子和电荷因子相乘，代入久期方程，得到

$$
\boxed{
\Delta_\pm(n,j,m)=
\pm\frac34\,eEa_0\,
\frac{n|m|}{j(j+1)}
\sqrt{n^2-\left(j+\tfrac12\right)^2}.
}
$$

两支之间的能量间隔为 $2|\Delta_\pm|$。由于 $\pm$ 已同时列出两支，也可用 $m$ 代替 $|m|$，这只会交换 $m<0$ 时的分支标号。采用原子单位时，$e=a_0=1$，能移式中的 $eEa_0$ 就写作 $E$。

当 $j=n-\tfrac12$ 时，只有 $l=n-1$ 的态，所需的相反宇称伙伴不存在。此时没有上述线性双重分裂，该能级的对角一阶斯塔克位移也为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Under the conditions stated, there remains a twofold degeneracy of the unperturbed levels with $l = j \pm \frac{1}{2}$ , and the Stark splitting is therefore again linear in the field. The splitting $\Delta$ is determined from the secular equation

$$
\left| \begin{array}{c c} - \Delta & - E (d _ {z}) _ {1 2} \\ - E (d _ {z}) _ {2 1} & - \Delta \end{array} \right| = 0, \quad \Delta = \pm E | (d _ {z}) _ {1 2} |;
$$

the suffixes 1 and 2 correspond to states with $l = j \pm \frac{1}{2}$ and a given magnetic quantum number m; the perturbation $V = -Ed_{z}$ is diagonal in m and has no elements diagonal in l. The matrix element of the orbital quantity $d_{z}$ is calculated by means of formulae (29.7) and (109.3) in QM:

$$
\begin{array}{l} \langle j, l - 1, m | d _ {z} | j l m \rangle = \frac {m}{\sqrt {[ j (j + 1) (2 j + 1) ]}} \langle j, l - 1 \| d \| j l \rangle , \\ \langle j, l - 1 \| d \| j l \rangle = - (2 j + 1) \left\{ \begin{array}{c c c} l - 1 & j & \frac {1}{2} \\ j & l & 1 \end{array} \right\} \langle l - 1 \| d \| l \rangle , \end{array}
$$

where we must put $l = j + \frac{1}{2}$ ; the quantity $\langle l - 1 \| d \| l \rangle$ is taken from (52.6), and the result is

$$
\Delta = \pm \frac {3}{4} \sqrt {\left[ n ^ {2} - (j + \frac {1}{2}) ^ {2} \right]} \frac {n m}{j (j + 1)} E.
$$

---
