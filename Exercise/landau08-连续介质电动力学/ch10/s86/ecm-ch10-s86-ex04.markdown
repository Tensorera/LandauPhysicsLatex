## 题面

> [中文第 8 卷 · §86 · 第 4 题 · 原书 PDF 第 385 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex) / [英文第 8 卷 · §86 · 第 4 题 · 原书 PDF 第 313 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s86-problems.tex)

厚度为 $h$ 的物质 $2$ 构成一个平面平行层，位于真空（介质 $1$）与任意介质 $3$ 之间。电场平行于入射面或垂直于入射面的光从真空入射到该层。用光从真空入射到物质 $2$ 或物质 $3$ 的半无限介质时的反射量，表示平行层的反射系数 $R$。

## 解答

### 解题思路

先用第二个界面上的反射振幅，将层内的返行波与前行波联系起来，往返传播会带来因子 $e^{2\mathrm{i}k_{2z}h}$。再用零厚度时的反射振幅 $r_{13}$ 消去层内界面的反射振幅。

### 单个界面与层内往返传播

取两个界面为 $z=0$ 和 $z=h$，时间因子为 $e^{-\mathrm{i}\omega t}$。对于垂直偏振，取切向电场 $E_y$ 为振幅 $A$，令辅助切向场 $F=-H_x$。对于平行偏振，取 $A=H_y$、$F=E_x$。在介质 $j$ 中，沿正、负法向的波分别满足 $F=\pm Y_j A$，其中

$$
Y_j=
\begin{cases}
k_{jz}/(k_0\mu_j), & \text{垂直偏振},\\
k_{jz}/(k_0\varepsilon_j), & \text{平行偏振},
\end{cases}
\qquad k_0=\frac{\omega}{c}.
$$

在单个 $i$–$j$ 界面，设介质 $i$ 中的入射振幅为 $1$，反射振幅为 $r_{ij}$，介质 $j$ 中只有振幅为 $t_{ij}$ 的透射波。$A$ 和 $F$ 连续给出 $1+r_{ij}=t_{ij}$ 和 $Y_i(1-r_{ij})=Y_jt_{ij}$，因此

$$
r_{ij}=\frac{Y_i-Y_j}{Y_i+Y_j},\qquad
t_{ij}=1+r_{ij},\qquad r_{ji}=-r_{ij}.
$$

设 $z=0$ 处的入射、反射振幅为 $A_0,A_1$，层内沿正、负法向的振幅为 $A_2,A_2'$。记单程相位为 $\psi=k_{2z}h$。本节取 $\mu_2=1$ 时，有

$$
\psi=\frac{\omega h}{c}\sqrt{\varepsilon_2-\sin^2\theta_0},
$$

其中 $\theta_0$ 为真空中的入射角。第二个界面上的前行和返行振幅分别是 $A_2e^{\mathrm{i}\psi}$ 和 $A_2'e^{-\mathrm{i}\psi}$。介质 $3$ 中只有向外传播或衰减的透射波，故

$$
A_2'e^{-\mathrm{i}\psi}=r_{23}A_2e^{\mathrm{i}\psi},
\qquad
A_2'=r_{23}e^{2\mathrm{i}\psi}A_2.
$$

在第一界面，切向场连续给出

$$
A_0+A_1=A_2+A_2',\qquad
Y_1(A_0-A_1)=Y_2(A_2-A_2').
$$

令 $b=r_{23}e^{2\mathrm{i}\psi}$，$r=A_1/A_0$。将 $A_2'=bA_2$ 代入并消去 $A_2$，得到 $Y_1(1-r)(1+b)=Y_2(1+r)(1-b)$，从而

$$
\boxed{
r=\frac{r_{12}+r_{23}e^{2\mathrm{i}\psi}}
        {1+r_{12}r_{23}e^{2\mathrm{i}\psi}},
\qquad R=|r|^2.
}
$$

若层内有吸收，取 $\operatorname{Im} k_{2z}>0$，往返因子的模为 $e^{-2\operatorname{Im}k_{2z}h}$，与传播衰减一致。

### 用两个半无限介质的反射振幅表示

令 $h=0$，两界面合并，$r$ 等于真空与半无限介质 $3$ 之间的反射振幅 $r_{13}$。因此

$$
r_{13}=\frac{r_{12}+r_{23}}{1+r_{12}r_{23}},
\qquad
r_{23}=\frac{r_{13}-r_{12}}{1-r_{12}r_{13}}.
$$

代入上式即得

$$
\boxed{
R=\left|
\frac{r_{12}(1-r_{12}r_{13})+(r_{13}-r_{12})e^{2\mathrm{i}\psi}}
     {1-r_{12}r_{13}+r_{12}(r_{13}-r_{12})e^{2\mathrm{i}\psi}}
\right|^2 .
}
$$

这里需要半无限界面的**反射振幅** $r_{12}$ 和 $r_{13}$。只有强度反射系数 $R_{12}=|r_{12}|^2$ 和 $R_{13}=|r_{13}|^2$ 时，通常还缺少决定干涉的相位信息，即使振幅为实数也需要知道它们的符号。

### 透明介质与零反射条件

若介质 $2$、$3$ 均无耗散且波在两者中均沿法向传播，则 $\psi$、$r_{12}$ 和 $r_{23}$ 都是实数。透明介质中也可能出现倏逝波，此时应使用上面的复振幅公式。对实数情形，取模平方并用 $\cos 2\psi=1-2\sin^2\psi$，得到

$$
R=\frac{(r_{12}+r_{23})^2-4r_{12}r_{23}\sin^2\psi}
        {(1+r_{12}r_{23})^2-4r_{12}r_{23}\sin^2\psi}.
$$

这是 $\sin^2\psi$ 的分式线性函数，在无奇点的区间内单调或恒定。两个端点值为

$$
\left(\frac{r_{12}+r_{23}}{1+r_{12}r_{23}}\right)^2,\qquad
\left(\frac{r_{12}-r_{23}}{1-r_{12}r_{23}}\right)^2.
$$

第一个值在 $\psi$ 为 $\pi$ 的整数倍时取得，等于 $|r_{13}|^2$，所以英文材料中该端点的两因子之间应为除号。

对于非磁性介质的正入射，取电场振幅，令 $n_j$ 为各介质的折射率，则 $r_{ij}=(n_i-n_j)/(n_i+n_j)$，这里 $n_1=1$。令两个界面的反射振幅相等，交叉相乘得 $n_2^2=n_1n_3$。再取 $\psi=(m+1/2)\pi$，其中 $m$ 为非负整数，则 $e^{2\mathrm{i}\psi}=-1$，两项反射振幅相消，$R=0$。最薄的这种减反射层厚度为 $h=\lambda_0/(4n_2)$，其中 $\lambda_0=2\pi c/\omega$。

### 两侧均为真空时的反射与透射

若介质 $3$ 也是真空，则 $r_{13}=0$、$r_{23}=-r_{12}$。记 $r_0=r_{12}$，反射振幅为

$$
r=\frac{r_0(1-e^{2\mathrm{i}\psi})}{1-r_0^2e^{2\mathrm{i}\psi}}
=\frac{r_0(e^{-2\mathrm{i}\psi}-1)}{e^{-2\mathrm{i}\psi}-r_0^2}.
$$

当 $r_0\ne0$ 时，第二式也可写为 $-\sinh(\mathrm{i}\psi)/\sinh\bigl(\mathrm{i}\psi+\ln(-r_0)\bigr)$。若 $\psi$ 和 $r_0$ 为实数，令 $R_{12}=r_0^2$，则

$$
R=\frac{4R_{12}\sin^2\psi}
        {(1-R_{12})^2+4R_{12}\sin^2\psi}.
$$

为求透射振幅 $d$，以 $z=h$ 处的透射场作为 $A_3$。在第一界面，前行波由真空入射波和层内返行波分别贡献，所以 $A_2=(1+r_0)A_0-r_0A_2'$。在第二界面，$A_3=(1-r_0)A_2e^{\mathrm{i}\psi}$。结合 $A_2'=-r_0e^{2\mathrm{i}\psi}A_2$，得到

$$
\boxed{
d=\frac{A_3}{A_0}
=\frac{(1-r_0^2)e^{\mathrm{i}\psi}}{1-r_0^2e^{2\mathrm{i}\psi}}
=\frac{1-r_0^2}{e^{-\mathrm{i}\psi}-r_0^2e^{\mathrm{i}\psi}},
\qquad D=|d|^2.
}
$$

英文材料中的透射式指数漏了 $\mathrm{i}$。这里的指数来自 $e^{\mathrm{i}k_{2z}h}$，在 $k_{2z}$ 为实数时，它只改变相位。两侧都是真空，入射和透射能流使用同一归一化。层内无耗散时 $D=1-R$，有吸收时 $1-R-D$ 为吸收份额。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We denote by $A_0$ and $A_1$ the amplitudes of the field (E or H, whichever is parallel to the layer) in the incident and reflected waves. The field in the layer consists of the refracted wave (amplitude $A_2$ ) and the wave reflected from region 3 (amplitude $A_2'$ ). The boundary condition between regions 1 and 2 gives

$$
A _ {2} ^ {\prime} = a (A _ {1} - r _ {1 2} A _ {0})\tag{1}
$$

where $a$ and $r_{12}$ are constants. In reflection from a semi-infinite medium of the substance in region 2, $A_2'$ is zero, and so from (1) we have $r_{12} = A_1 / A_0$ , i.e. $r_{12}$ is the amplitude of reflection in that case. Another equation is obtained from (1) by interchanging $A_1$ and $A_0$ and replacing $A_2'$ by $A_2$ , which corresponds simply to a reversal of the z-component of the wave vector.

$$
A _ {2} = a (A _ {0} - r _ {1 2} A _ {1}).\tag{2}
$$

In region 3 there is only the transmitted wave, whose amplitude $A_{3}$ satisfies the conditions

$$
A _ {2} e ^ {i \psi} = a A _ {3}, \qquad A _ {2} ^ {\prime} e ^ {- i \psi} = - a r _ {3 2} A _ {3}\tag{3}
$$

analogous to (1), (2) with $A_{1} = 0$ . The exponential factors take account of the change in the wave phase over the thickness $h$ of the layer, with

$$
\psi = (\omega h / c) \sqrt {(\varepsilon_ {2} - \sin^ {2} \theta_ {0})}.\tag{4}
$$

Eliminating $A_{3}$ from equations (3), we obtain

$$
A _ {2} ^ {\prime} e ^ {- i \psi} = r _ {2 3} A _ {2} e ^ {i \psi},\tag{5}
$$

where $r_{23} = -r_{32}$ .

From equations (1), (2) and (5) we find the amplitude of reflection from the layer:

$$
r = \frac {A _ {1}}{A _ {0}} = \frac {r _ {1 2} e ^ {- 2 i \psi} + r _ {2 3}}{e ^ {- 2 i \psi} + r _ {1 2} r _ {2 3}},\tag{6}
$$

and the reflection coefficient $R = |r|^2$ . The significance of $r_{23}$ is found from the fact that, for $h = 0, r$ must be the amplitude of reflection $r_{13}$ from a semi-infinite medium of the substance in region 3. Hence

$$
r _ {2 3} = (r _ {1 2} - r _ {1 3}) / (r _ {1 2} r _ {1 3} - 1).\tag{7}
$$

Formulae (6) and (7) give the required solution. It should be emphasized that their derivation involves no assumptions concerning the properties of regions 2 and 3, which may be either transparent or not.

If regions 2 and 3 are transparent, then $\psi, r_{12}$ and $r_{13}$ are all real, and $r_{23}$ is the amplitude of reflection at the boundary between semi-infinite media of the substances in regions 2 and 3. From (6) we have

$$
R = \frac {(r _ {1 2} + r _ {2 3}) ^ {2} - 4 r _ {1 2} r _ {2 3} \sin^ {2} \psi}{(r _ {1 2} r _ {2 3} + 1) ^ {2} - 4 r _ {1 2} r _ {2 3} \sin^ {2} \psi}.\tag{8}
$$

As $\psi$ varies, $R$ varies between the limits $[(r_{12} + r_{23})(r_{12}r_{23} + 1)]^2$ and $[(r_{12} - r_{23}) / (r_{12}r_{23} - 1)]^2$ . For normal incidence $r_{12} = (n_1 - n_2) / (n_1 + n_2)$ , and $r_{13}$ and $r_{23}$ are given by similar relations. If $n_2^2 = n_1n_3$ , then $r_{12} = r_{23}$ , and $R$ may be zero for some value of the thickness of the layer. If region 3 is a vacuum, then $r_{13} = 0$ , $r_{23} = -r_{12}$ , and (6) gives

$$
r = \frac {r _ {1 2} (e ^ {- 2 i \psi} - 1)}{e ^ {- 2 i \psi} - r _ {1 2} ^ {2}} = - \frac {\sinh i \psi}{\sinh [ i \psi + \log (- r _ {1 2}) ]}.\tag{9}
$$

If also region 2 is transparent, we have

$$
R = \frac {4 R _ {1 2} \sin^ {2} \psi}{(1 - R _ {1 2}) ^ {2} + 4 R _ {1 2} \sin^ {2} \psi}.
$$

The transmission coefficient $D$ for the layer (between vacua) is $1 - R$ only if region 2 is transparent. Otherwise $D$ must be calculated from equations (1)-(3), putting $r_{32} = r_{12}$ . The amplitude of transmission $d$ is

$$
d = \frac {A _ {3}}{A _ {0}} = \frac {1 - r _ {1 2} ^ {2}}{e ^ {- \psi} - r _ {1 2} ^ {2} e ^ {\psi}},\tag{10}
$$

and the transmission coefficient $D = |d|^{2}$ .

---
