## 题面

> [中文第 6 卷 · §90 · 第 2 题 · 原书 PDF 第 405 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch09-ex-s90-problems.tex) / [英文第 6 卷 · §90 · 第 2 题 · 原书 PDF 第 354 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch09-ex-s90-problems.tex)

一列平面声波从激波前方（未压缩气体一侧）垂直入射到激波上。求透射声波与入射声波的压强振幅之比。

## 解答

### 解题思路

入射声波会改变激波前的压强和比体积，因此要对前、后两侧的状态同时线性化于戈尼奥关系。用它消去波后的总比体积扰动，再在质量和动量跃变条件中代入声波的压强与速度关系，即可求出透射因子。

### 激波两侧的扰动与跃变条件

取未扰动激波的静止系，令 $x$ 轴从激波前的 1 区指向激波后的 2 区。记 $p_i$、$V_i=1/\rho_i$、$v_i$ 和 $c_i$ 分别为各区未扰动的压强、比体积、流速和声速。质量通量密度和马赫数为

$$
j=\frac{v_1}{V_1}=\frac{v_2}{V_2},\qquad M_i=\frac{v_i}{c_i}.
$$

对普通压缩激波，$v_1>c_1$，所以激波前的两支声学特征都指向激波。题设给定沿 $+x$ 传播的入射声波，激波激发的声波不能向上游传回。波后则有一支沿 $+x$ 离开激波的透射声波，以及随流体输运的熵波。由沿 $+x$ 传播的线性声波关系和等熵压缩关系，

$$
\delta p_1=\delta p^{(0)},\qquad
\delta v_1=\frac{V_1}{c_1}\delta p_1,\qquad
\delta V_1=-\frac{V_1^2}{c_1^2}\delta p_1.
$$

熵波只有熵和密度扰动，因而波后的压强、速度扰动都来自透射声波，而比体积扰动有两项：

$$
\delta p_2=\delta p^{(\mathrm{s})},\qquad
\delta v_2=\frac{V_2}{c_2}\delta p_2,\qquad
\delta V_2=\delta V^{(\mathrm{s})}+\delta V^{(\mathrm{ent})}.
$$

在激波瞬时静止系中，质量、动量守恒给出 $v_1-v_2=j(V_1-V_2)$ 和 $p_2-p_1=j^2(V_1-V_2)$。速度差在两个参考系中相同，所以消去瞬时质量通量后，可以直接对速度差作变分：

$$
\begin{aligned}
v_1-v_2&=\sqrt{(p_2-p_1)(V_1-V_2)},\\
\delta v_2-\delta v_1
&=-\frac{1}{2j}
\bigl[\delta p_2-\delta p_1-j^2(\delta V_2-\delta V_1)\bigr].
\end{aligned}
$$

把能量跃变给出的于戈尼奥关系写为 $V_2=V_2(p_2;p_1,V_1)$。对三个自变量求全微分，并代入上游声波的 $\delta V_1$，得到

$$
\begin{aligned}
\delta V_2&=\frac{h}{j^2}\delta p_2+\frac{q}{j^2}\delta p_1,\\
h&=j^2\left(\frac{\partial V_2}{\partial p_2}\right)_{\mathrm H},\\
q&=j^2\left[
-\frac{V_1^2}{c_1^2}\left(\frac{\partial V_2}{\partial V_1}\right)_{\mathrm H}
+\left(\frac{\partial V_2}{\partial p_1}\right)_{\mathrm H}
\right].
\end{aligned}
$$

下标 $\mathrm H$ 表示在于戈尼奥关系上求偏导，每次固定另外两个自变量。英文材料中全微分等式左边的 $\delta V_1$ 应为 $\delta V_2$，因为被微分的是波后比体积函数 $V_2(p_2;p_1,V_1)$。

### 透射因子

将比体积扰动代入速度差的跃变式，并用 $jV_i/c_i=M_i$，可得

$$
2M_2\delta p_2-2M_1\delta p_1
=-(1-h)\delta p_2+(1+M_1^2+q)\delta p_1.
$$

移项后即得压强振幅透射因子：

$$
\boxed{
\frac{\delta p^{(\mathrm{s})}}{\delta p^{(0)}}
=\frac{(1+M_1)^2+q}{1+2M_2-h}
}.
$$

中文材料中式 (2) 多出的整体负号与上面的跃变式不符，也与该材料随后给出的多方气体结果不符。

### 多方气体及强、弱激波极限

对比热比为常数 $\gamma$ 的多方气体，令 $A=\gamma+1$、$B=\gamma-1$，并记 $N=A p_1+B p_2$、$D=A p_2+B p_1$。将比焓 $w=\gamma pV/(\gamma-1)$ 代入激波能量关系 $w_2-w_1=(p_2-p_1)(V_1+V_2)/2$，解得

$$
\frac{V_2}{V_1}=\frac{N}{D},\qquad
V_1-V_2=\frac{2V_1(p_2-p_1)}{D},\qquad
j^2=\frac{D}{2V_1}.
$$

对 $V_2=V_1N/D$ 求偏导：

$$
\left(\frac{\partial V_2}{\partial p_2}\right)_{\mathrm H}
=-\frac{4\gamma V_1p_1}{D^2},\qquad
\left(\frac{\partial V_2}{\partial p_1}\right)_{\mathrm H}
=\frac{4\gamma V_1p_2}{D^2},\qquad
\left(\frac{\partial V_2}{\partial V_1}\right)_{\mathrm H}
=\frac{N}{D}.
$$

由 $c_i^2=\gamma p_i V_i$，有 $M_1^2=D/(2\gamma p_1)$、$M_2^2=N/(2\gamma p_2)$。令 $m=M_1^2$，则 $p_2/p_1=1+2\gamma(m-1)/A$。因此

$$
h=-\frac{1}{m},\qquad
q=-\frac{N}{2\gamma p_1}+\frac{p_2}{mp_1}
=-\frac{\gamma-1}{\gamma+1}\frac{(m-1)^2}{m}.
$$

利用 $(m-1)^2/m=(1+M_1)^2(1-1/M_1)^2$，得到

$$
\boxed{
\frac{\delta p^{(\mathrm{s})}}{\delta p^{(0)}}
=\frac{(1+M_1)^2}{1+2M_2+1/M_1^2}
\left[
1-\frac{\gamma-1}{\gamma+1}
\left(1-\frac{1}{M_1}\right)^2
\right]
}.
$$

对弱激波，令 $\epsilon=(p_2-p_1)/p_1\ll1$、$\lambda=(\gamma+1)/(2\gamma)$。由上述马赫数关系，$M_1^2=1+\lambda\epsilon$，$M_2^2=1-\lambda\epsilon+O(\epsilon^2)$，且 $q=O(\epsilon^2)$。透射因子的分子和分母分别为 $4+2\lambda\epsilon+O(\epsilon^2)$ 和 $4-2\lambda\epsilon+O(\epsilon^2)$，因而

$$
\frac{\delta p^{(\mathrm{s})}}{\delta p^{(0)}}
=1+\frac{\gamma+1}{2\gamma}\frac{p_2-p_1}{p_1}
+O(\epsilon^2).
$$

对强激波，$M_1^2\sim (\gamma+1)p_2/(2\gamma p_1)$，$M_2^2\to(\gamma-1)/(2\gamma)$，方括号趋于 $2/(\gamma+1)$，所以

$$
\frac{\delta p^{(\mathrm{s})}}{\delta p^{(0)}}
\sim
\frac{1}{\gamma+\sqrt{2\gamma(\gamma-1)}}\frac{p_2}{p_1}.
$$

在弱、强两种激波极限中，透射声波的压强振幅均大于入射声波的压强振幅。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The perturbation in gas 1 in front of the shock wave is

$$
\delta p _ {1} = \delta p ^ {(0)}, \quad \delta V _ {1} = \delta V ^ {(0)} = - (V _ {1} ^ {2} / c _ {1} ^ {2}) \delta p _ {1}, \quad \delta v _ {1} = (V _ {1} / c _ {1}) \delta p _ {1},
$$

and in gas 2 behind it

$$
\delta p _ {2} = \delta p ^ {(s)}, \quad \delta V _ {2} = \delta V ^ {(s)} + \delta V ^ {(\mathrm{ent})}, \quad \delta v _ {2} = (V _ {2} / c _ {2}) \delta p _ {2};
$$

the superscripts 0, s and ent refer to the incident sound wave, the transmitted sound wave, and the transmitted entropy wave. The perturbations $\delta p_{2}$ and $\delta V_{2}$ are related in a way which follows from the equation of the shock adiabatic: if this equation is written as $V_{2} = V_{2}(p_{2}; p_{1}, V_{1})$ , then

$$
\begin{array}{r l} \delta V _ {1} & = \left(\frac {\partial V _ {2}}{\partial p _ {2}}\right) _ {H} \delta p _ {2} + \left(\frac {\partial V _ {2}}{\partial V _ {1}}\right) _ {H} \delta V _ {1} + \left(\frac {\partial V _ {2}}{\partial p _ {1}}\right) _ {H} \delta p _ {1} \\ & = \left(\frac {\partial V _ {2}}{\partial p _ {2}}\right) _ {H} \delta p _ {2} + \left[ - \frac {V _ {1} ^ {2}}{c _ {1} ^ {2}} \left(\frac {\partial V _ {2}}{\partial V _ {1}}\right) _ {H} + \left(\frac {\partial V _ {2}}{\partial p _ {1}}\right) _ {H} \right] \delta p _ {1}, \end{array}
$$

where the suffix $H$ to the derivatives means that they are taken along the Hugoniot adiabatic. The boundary condition (90.7) is now replaced by

$$
\begin{array}{r l} \delta v _ {2} - \delta v _ {1} & = - \frac {1}{2} (v _ {1} - v _ {2}) \left[ \frac {\delta p _ {2} - \delta p _ {1}}{p _ {2} - p _ {1}} - \frac {\delta V _ {2} - \delta V _ {1}}{V _ {1} - V _ {2}} \right] \\ & = - \frac {1}{2 j} [ \delta p _ {2} - \delta p _ {1} - j ^ {2} (\delta V _ {2} - \delta V _ {1}) ]. \end{array}
$$

Equating the two expressions for $\delta v_{2}-\delta v_{1}$ , we obtain as the required ratio of amplitudes in the transmitted and incident sound waves

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} = \frac {(1 + \mathbf {M} _ {1}) ^ {2} + q}{1 + 2 \mathbf {M} _ {2} - h},\tag{2}
$$

where $h$ is as before and

$$
q = j ^ {2} \left[ - \left(V _ {1} / c _ {1}\right) ^ {2} \left(\partial V _ {2} / \partial V _ {1}\right) _ {H} + \left(\partial V _ {2} / \partial p _ {1}\right) _ {H} \right].
$$

For a polytropic gas,

$$
q = - \frac {\gamma - 1}{\gamma + 1} \frac {(\mathbf {M} _ {1} ^ {2} - 1) ^ {2}}{\mathbf {M} _ {1} ^ {2}}
$$

and the transmission coefficient is

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} = \frac {(1 + \mathbf {M} _ {1}) ^ {2}}{1 + 2 \mathbf {M} _ {2} + 1 / \mathbf {M} _ {1} {} ^ {2}} \left[ 1 - \frac {\gamma - 1}{\gamma + 1} \left(1 - \frac {1}{\mathbf {M} _ {1}}\right) ^ {2} \right].
$$

<!-- Source PDF p. 355 -->

For a weak shock, this gives

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} \cong 1 + \frac {\gamma + 1}{2 \gamma} \cdot \frac {p _ {2} - p _ {1}}{p _ {1}},
$$

and in the opposite case of a strong shock

$$
\frac {\delta p ^ {(s)}}{\delta p ^ {(0)}} \cong \frac {1}{\gamma + \sqrt {[ 2 \gamma (\gamma - 1) ]}} \frac {p _ {2}}{p _ {1}}.
$$

In either case, the pressure amplitude in the transmitted sound wave is greater than in the incident wave.

<!-- Source footnote, PDF p. 354 -->
† This problem was discussed for a polytropic gas by D. I. Blokhintsev (1945) and J. M. Burgers (1946). ‡ The derivative $(\partial V_{2}/\partial p_{2})_{H}$ is what was previously denoted by $dV_{2}/dp_{2}$ simply, it being implied that the derivative is taken at constant $p_{1}$ and $V_{1}$ .

---
