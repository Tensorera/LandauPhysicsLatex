## 题面

> [中文第 6 卷 · §141 · 第 1 题 · 原书 PDF 第 608 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex) / [英文第 6 卷 · §141 · 第 1 题 · 原书 PDF 第 543 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch16-ex-s141-problems.tex)

一块平板在氦 II 中沿垂直于板面的方向振动。求平板发射的第一声与第二声的强度比。

## 解答

### 解题思路

把板外的流动分解为两列向外传播的声波。板面要求两分量的法向速度都等于板速，因此两列波中的相对速度必须在板面抵消，这就确定了第二声的振幅。

### 两种声波中的同向运动和相对运动

取 $x$ 轴垂直板面并指向流体，板位于 $x=0$，振动速度为 $v_0\cos\omega t$。设第 $i$ 种出射波的声速为 $u_i$，其超流速度的振幅为 $A_i$，正常速度的振幅为 $a_iA_i$，两者均乘以波形 $\cos\omega(t-x/u_i)$。边界条件给出

$$
A_1+A_2=v_0,\qquad a_1A_1+a_2A_2=v_0.
$$

为求波的速度关系，记 $\rho=\rho_{\mathrm n}+\rho_{\mathrm s}$，$s$ 为单位质量的熵，$T$ 为平衡温度，$c=T(\partial s/\partial T)_p$ 为定压比热，$\beta=-(1/\rho)(\partial\rho/\partial T)_p$ 为体膨胀系数。定义质量平均速度和相对速度

$$
V=\frac{\rho_{\mathrm s}v_{\mathrm s}+\rho_{\mathrm n}v_{\mathrm n}}{\rho},
\qquad W=v_{\mathrm n}-v_{\mathrm s}.
$$

对任一以速度 $u$ 向外传播的平面波，撇号表示热力学扰动。由线性化的质量、总动量、超流和熵方程，分别得到

$$
\rho'=\frac{\rho V}{u},\qquad
p'=\rho uV,\qquad
sT'=\frac{\rho_{\mathrm n}}{\rho}\,uW,\qquad
s'=\frac{\rho_{\mathrm s}}{\rho}\frac{sW}{u}.
$$

例如超流方程给出 $uv_{\mathrm s}=p'/\rho-sT'$，再用 $v_{\mathrm s}=V-(\rho_{\mathrm n}/\rho)W$ 即得第三式。由 $s'=(c/T)T'-(\beta/\rho)p'$，消去 $s'$ 和 $W$ 后有

$$
\frac{c}{T}\left(1-\frac{U_2^2}{u^2}\right)T'
=\frac{\beta}{\rho}p',
\qquad
U_2^2=\frac{\rho_{\mathrm s}}{\rho_{\mathrm n}}\frac{Ts^2}{c}.
$$

$U_2$ 是忽略热膨胀时的第二声速度。在小热膨胀、$u_2\ll u_1$ 的近似下，$U_2\simeq u_2$。第一声主要是两分量同向运动，但它的小温度扰动 $T'_1\simeq\beta T p'_1/(\rho c)$ 会造成相对运动，其振幅满足

$$
\frac{W_1}{V_1}\simeq\frac{\rho s\beta T}{\rho_{\mathrm n}c}.
$$

### 由边界条件求强度比

边界条件用振幅写为 $V_1+V_2=v_0$、$W_1+W_2=0$。声波的瞬时二阶能流为 $p'V+\rho_{\mathrm s}sT'W$，前一项是压强做功，后一项来自随正常分量输运的熵扰动。代入行波关系并对时间平均，得第 $i$ 种声波的强度

$$
I_i=\frac{u_i}{2}
\left(\rho V_i^2+\frac{\rho_{\mathrm s}\rho_{\mathrm n}}{\rho}W_i^2\right)
=\frac{u_i A_i^2}{2}(\rho_{\mathrm s}+\rho_{\mathrm n}a_i^2).
$$

第一声的强度取同向运动项，第二声的强度取相对运动项。再用 $W_2=-W_1$，得到

$$
\frac{I_2}{I_1}
\simeq \frac{u_2}{u_1}\frac{\rho_{\mathrm s}\rho_{\mathrm n}}{\rho^2}
\left(\frac{\rho s\beta T}{\rho_{\mathrm n}c}\right)^2
=\frac{\beta^2T u_2^3}{c u_1}.
$$

因此题目所问的第一声与第二声之比为

$$
\boxed{\frac{I_1}{I_2}\simeq\frac{c u_1}{\beta^2T u_2^3}}.
$$

在上述近似适用的范围内，振动平板主要发射第一声。若取 $\beta=0$，两种声波解耦，纯机械振动在此模型中只激发第一声。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek the velocities $v_{s}$ (along the x-axis, which is perpendicular to the plane) in the first and second sound waves in the forms

$$
v _ {s 1} = A _ {1} \cos \omega (t - x / u _ {1}), \quad v _ {s 2} = A _ {2} \cos \omega (t - x / u _ {2})
$$

respectively. At the surface of the oscillating plane, the velocities $v_{s}$ and $v_{a}$ must be equal to the velocity of the plane, which we denote by $v_{0}\cos\omega t$ . This gives the equations $A_{1}+A_{2}=v_{0}$ , $a_{1}A_{1}+a_{2}A_{2}=v_{0}$ , where the coefficients $a_{1}$ and $a_{2}$ are given by (141.11). The (time) average energy density in a sound wave in helium II is $\rho_{s}\overline{v_{s}}^{2}+\rho_{s}v_{s}^{2}=\frac{1}{2}A^{2}(\rho_{s}+\rho_{s}a^{3})$ ; the energy flux (intensity) is obtained by multiplying by the corresponding velocity of sound u. The ratio of the intensities of the second and first sound waves is found to be

$$
\frac {I _ {2}}{I _ {1}} = \frac {A _ {2} ^ {2} (\rho_ {s} + \rho_ {n} a _ {2} ^ {2}) u _ {2}}{A _ {1} ^ {2} (\rho_ {s} + \rho_ {n} a _ {1} ^ {2}) u _ {1}} \cong \frac {\beta^ {2} T u _ {2} ^ {3}}{c u _ {1}}.
$$

Here we have assumed that $u_{2} \ll u_{1}$ , which is valid down to very low temperatures. The ratio is always small.

---
