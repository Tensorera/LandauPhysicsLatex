## 题面

> [中文第 6 卷 · §90 · 第 1 题 · 原书 PDF 第 404 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s90-problems.tex) / [英文第 6 卷 · §90 · 第 1 题 · 原书 PDF 第 353 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s90-problems.tex)

一列平面声波从激波后方，即被压缩气体的一侧，垂直入射到激波上。求反射声波与入射声波的压强振幅之比。

## 解答

### 解题思路

在未扰动激波的静止系中，入射声波和反射声波的速度扰动符号相反，但两者的压强扰动直接相加。线性化激波守恒条件可把下游总速度扰动与总压强扰动联系起来，消去激波自身的速度扰动后即可求反射因子。

### 声波关系与激波边界条件

令未扰动激波位于 $x=0$，气体沿 $+x$ 方向流动。下标 1 表示上游，下标 2 表示下游。通常的压缩激波上游为超声速，下游为亚声速。下游入射波以 $v_2-c_2<0$ 的速度接近激波，反射波以 $v_2+c_2>0$ 的速度离开激波。取上游无外加扰动，记激波处入射、反射声波的压强振幅为 $\delta p^{(0)}$、$\delta p^{(s)}$。

下游还会产生随流带走的熵波。在均匀下游介质中，纯熵波有 $\delta p^{(\mathrm{ent})}=\delta v^{(\mathrm{ent})}=0$，但可以有比容扰动。一维线性欧拉方程给出声波关系 $\delta v=\pm\delta p/(\rho_2c_2)$，符号依其相对于气体的传播方向取正或负。所以激波处的下游总扰动满足

$$
\delta p=\delta p^{(0)}+\delta p^{(s)},\qquad
\delta v=\frac{V_2}{c_2}\bigl(\delta p^{(s)}-\delta p^{(0)}\bigr),
\qquad V_2=\frac1{\rho_2}.
\tag{1}
$$

设 $j=\rho_1v_1=\rho_2v_2$ 为未扰动质量通量，$\delta j$ 为相对于瞬时激波面的质量通量扰动。瞬时跳跃条件中，激波面的速度在两侧流速之差中抵消，故 $v_2-v_1=j(V_2-V_1)$。又有 $p_2-p_1=-j^2(V_2-V_1)$。固定上游状态，线性化这两个关系得

$$
\delta v=(V_2-V_1)\delta j+j\,\delta V,\qquad
\delta p=-2j(V_2-V_1)\delta j-j^2\delta V.
$$

其中 $\delta V$ 包含入射波、反射波和熵波的贡献。消去 $\delta j$ 后，有

$$
2j\,\delta v=j^2\delta V-\delta p.
$$

上游状态固定，能量跳跃条件要求受扰动的下游状态仍位于同一条雨果尼奥曲线上。定义该曲线上下游状态点的无量纲斜率

$$
h=j^2\left(\frac{\mathrm d V}{\mathrm d p}\right)_{\!H,2}.
$$

于是 $j^2\delta V=h\,\delta p$，激波给出的边界关系为 $\delta v=-(1-h)\delta p/(2j)$。

### 压强反射因子

将边界关系与式（1）合并，并用 $jV_2=v_2$，得到

$$
2M_2\bigl(\delta p^{(s)}-\delta p^{(0)}\bigr)
=-(1-h)\bigl(\delta p^{(s)}+\delta p^{(0)}\bigr),
\qquad M_2=\frac{v_2}{c_2}.
$$

因此压强振幅反射因子为

$$
\boxed{
\frac{\delta p^{(s)}}{\delta p^{(0)}}
=-\frac{1-2M_2-h}{1+2M_2-h}.
}
\tag{2}
$$

负号表示反射压强与入射压强反相。当 $h=1+2M_2$ 时，分母为零，分子仍非零，线性定频反射因子出现极点。

### 多方气体的弱激波和强激波极限

对比热比 $\gamma$ 为常数的多方气体，令 $P=p_2/p_1$。把 $w=\gamma pV/(\gamma-1)$ 代入雨果尼奥关系 $2(w_2-w_1)=(p_2-p_1)(V_1+V_2)$，解得

$$
\frac{V_2}{V_1}=\frac{N}{D},\qquad
N=(\gamma-1)P+\gamma+1,\qquad
D=(\gamma+1)P+\gamma-1.
$$

固定 $p_1,V_1$ 并沿此曲线求导，再利用动量跳跃条件，得到

$$
\left(\frac{\mathrm dV}{\mathrm dp}\right)_{\!H,2}
=-\frac{4\gamma V_1}{p_1D^2},\qquad
j^2=\frac{p_2-p_1}{V_1-V_2}=\frac{p_1D}{2V_1}.
$$

由 $c_i^2=\gamma p_iV_i$ 和 $v_i=jV_i$ 可得

$$
M_1^2=\frac{D}{2\gamma},\qquad
M_2^2=\frac{N}{2\gamma P},\qquad
h=-\frac{2\gamma}{D}=-\frac{1}{M_1^2}.
$$

对弱激波，记 $\epsilon=P-1\ll1$，$a=(\gamma+1)/(2\gamma)$。由 $M_1^2=1+a\epsilon$ 和 $M_2^2=1-a\epsilon/(1+\epsilon)$ 得

$$
\begin{aligned}
M_1^{-2}&=1-a\epsilon+a^2\epsilon^2+O(\epsilon^3),\\
2M_2&=2-a\epsilon+\left(a-\frac{a^2}{4}\right)\epsilon^2
+O(\epsilon^3).
\end{aligned}
$$

式（2）分子中的常数项和一次项均抵消，分母趋于 4。于是

$$
\frac{\delta p^{(s)}}{\delta p^{(0)}}
=\frac{(\gamma+1)(3\gamma-5)}{64\gamma^2}\,\epsilon^2
+O(\epsilon^3).
$$

一般情况下反射因子按压强跃变的平方趋于零。$\gamma=5/3$ 时二次项也抵消，展开到下一阶得到 $-\epsilon^3/125+O(\epsilon^4)$。

对强激波，$P\to\infty$，故 $h\to0$，$M_2^2\to(\gamma-1)/(2\gamma)$。直接代入式（2），得到

$$
\boxed{
\frac{\delta p^{(s)}}{\delta p^{(0)}}
\longrightarrow
-\frac{\sqrt{\gamma}-\sqrt{2(\gamma-1)}}
{\sqrt{\gamma}+\sqrt{2(\gamma-1)}}.
}
$$

英文材料末式把分母排成了一个总根号。由式（2）的分母 $1+2M_2-h$ 取强激波极限，得到的是中文式所示的两个平方根之和。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We consider the process in coordinates for which the shock wave is at rest and the gas moves through it in the positive x-direction; the incident sound wave is propagated in the negative x-direction. For normal incidence (and therefore normal reflection) the velocity in the reflected entropy wave is $\delta v^{(enl)} = 0$ . The pressure perturbation is $\delta p = \delta p^{(n)} + \delta p^{(n)}$ , where the superscripts 0 and s refer to the incident and reflected sound waves respectively. The velocity $\delta v_{x} \equiv \delta v$ is

$$
\delta v = (V _ {2} / c _ {2}) (\delta p ^ {(s)} - \delta p ^ {(0)});
$$

the difference appears instead of the sum, because of the opposite directions of propagation of the two waves. The second boundary condition (90.7) has its previous form (but now with $\delta V = \delta V^{(0)} + \delta V^{(s)} + \delta V^{(\text{ent})}$ ; with (90.8) and (85.6), it can be written as

$$
\delta v = - \frac {1 - h}{2 j} (\delta p ^ {(s)} + \delta p ^ {(0)}).
$$

<!-- Source PDF p. 354 -->

Equating the two expressions for $\delta v$ , we obtain as the required ratio of the pressure amplitudes in the reflected and incident sound waves

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} = - \frac {1 - 2 \mathrm{M} _ {2} - h}{1 + 2 \mathrm{M} _ {2} - h},\tag{1}
$$

where $\mathbf{M}_2 = v_2 / c_2$ . This becomes infinite at the upper boundary of the range (90.17).

For a polytropic gas, $h = -1 / \mathbf{M}_1^2$ . When the shock wave is weak ( $p_2 - p_1 \ll p_1$ ), the ratio (1) tends to zero as $(p_2 - p_1)^2$ , and in the opposite case of a strong shock it tends to a constant,

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} \cong - \frac {\sqrt {\gamma} - \sqrt {(2 \gamma - 2)}}{\sqrt {\gamma + (2 \gamma - 2)}}.
$$

---
