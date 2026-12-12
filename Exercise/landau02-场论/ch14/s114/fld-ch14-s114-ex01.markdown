## 题面

> [中文第 2 卷 · §114 · 第 1 题 · 原书 PDF 第 430 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch14-ex-s114-problems.tex) / [英文第 2 卷 · §110 · 第 1 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s110-problems.tex)

星系的绝对亮度随宇宙时间 $t$ 按指数规律 $I_{\mathrm{abs}}=\mathrm{const}\cdot e^{\alpha t}$ 变化。求星系的视亮度作为红移函数的展开式的头两项。（H. Robertson，1955）

## 解答

### 解题思路

视亮度的主项来自几何扩散，与距离的平方成反比。要得到下一项，需要把红移与距离的关系保留到二阶，同时把源的亮度演化和光子的红移效应保留到一阶。

### 展开红移与共动距离的关系

设观测时刻为 $\eta$，径向共动坐标为 $\chi$。用 $d\eta=c\,dt/a(t)$ 定义共形时间，径向光线的发射时刻就是 $\eta-\chi$。以下无下标的 $a$、$H$ 都取观测时刻的值。记
$$
H=\frac{\dot a}{a},\qquad Q=-\frac{a\ddot a}{\dot a^2},\qquad B=\frac{aH}{c},
$$
其中点表示对宇宙时间 $t$ 求导。对共形时间求导则有 $a'/a=B$、$a''/a=(1-Q)B^2$。因此
$$
\frac{a(\eta-\chi)}{a(\eta)}
=1-B\chi+\frac{1-Q}{2}B^2\chi^2+O(\chi^3).
$$
红移定义为 $1+z=\lambda_{\mathrm{obs}}/\lambda_{\mathrm{em}}=a(\eta)/a(\eta-\chi)$。将上式取倒数，再反解，得
$$
z=B\chi+\frac{1+Q}{2}B^2\chi^2+O(\chi^3),
\qquad
B\chi=z-\frac{1+Q}{2}z^2+O(z^3).
$$
这里取膨胀阶段，且观测时刻 $H\ne 0$。

### 合并亮度演化、红移和几何因子

令 $S_k(\chi)=\sin\chi$ 对应封闭模型，$S_k(\chi)=\sinh\chi$ 对应开放模型。光到达时铺展在面积为 $4\pi a^2S_k^2(\chi)$ 的球面上，每个光子的能量和单位时间到达的光子数又分别减少一个 $1+z$ 因子。因此
$$
I=\frac{I_{\mathrm{abs}}(t)}{4\pi a^2}
\frac{\exp\!\bigl(\alpha[t(\eta-\chi)-t(\eta)]\bigr)}
{S_k^2(\chi)(1+z)^2}.
$$
这里将 $I_{\mathrm{abs}}$ 作为各向同性的总光度。由于 $dt/d\eta=a/c$，
$$
t(\eta-\chi)-t(\eta)=-\frac{a}{c}\chi+O(\chi^2)
=-\frac{z}{H}+O(z^2).
$$
两个模型都有 $S_k(\chi)=\chi+O(\chi^3)$，所以球面面积中的显式曲率修正从相对二阶才开始。所需的三个因子分别为
$$
\begin{aligned}
\frac{1}{S_k^2(\chi)}
&=\frac{B^2}{z^2}\bigl[1+(1+Q)z+O(z^2)\bigr],\\
(1+z)^{-2}&=1-2z+O(z^2),\\
\exp\!\bigl(\alpha[t(\eta-\chi)-t(\eta)]\bigr)
&=1-\frac{\alpha}{H}z+O(z^2).
\end{aligned}
$$
相乘即得
$$
\boxed{
I(z)=\frac{I_{\mathrm{abs}}(t)H^2}{4\pi c^2z^2}
\left[1-\left(1-\frac q2+\frac{\alpha}{H}\right)z+O(z^2)\right].
}
$$

这里采用本节无宇宙学常数的尘埃模型，书中的 $q$ 等于 $2Q$。由 $\ddot a/a=-4\pi G\mu/3$，有 $q=\mu/\mu_k$，其中 $\mu_k=3H^2/(8\pi G)$，$\mu$ 按质量密度计。也可以用 $Q=1-aa''/(a')^2$，分别代入封闭模型的 $a\propto 1-\cos\eta$ 和开放模型的 $a\propto\cosh\eta-1$，得到
$$
q_{\mathrm{封闭}}=\frac{2}{1+\cos\eta}>1,\qquad
q_{\mathrm{开放}}=\frac{2}{1+\cosh\eta}<1.
$$
亮度演化项的无量纲系数由发射与观测之间的时间差决定。若指数中的时间用通常的时间单位，系数是 $\alpha/H$。若把时间坐标写成长度 $ct$，相应的指数系数 $\alpha_{\ell}$ 以逆长度计，同一比值写成 $\alpha_{\ell} c/H$，这给出了英文式中额外因子 $c$ 所对应的单位换算。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: The dependence on distance $\chi$ of the apparent brightness of a galaxy at the "instant" $\eta$ , is given (for the closed model) by the formula

$$
I = \mathrm{const} \cdot e ^ {\alpha [ t (\eta - \chi) - t (\eta) ]} \frac {a ^ {2} (\eta - \chi)}{a ^ {4} (\eta) \sin^ {2} \chi}.
$$

We define the red shift as the relative change in wave length:

$$
z = \frac {\lambda - \lambda_ {0}}{\lambda_ {0}} = \frac {\omega_ {0} - \omega}{\omega} = \frac {a (\eta) - a (\eta - \chi)}{a (\eta - \chi)}.
$$

Expanding I and z in powers of $\chi$ [using the functions $a(\eta)$ and $t(\eta)$ from (108.9) and (108.10)] and then eliminating $\chi$ from the resulting equations, we find the result:

$$
I = \mathrm{const} \cdot \frac {1}{z ^ {2}} \left[ 1 - \left(1 - \frac {q}{2} + \frac {\alpha c}{h}\right) z \right],
$$

where we have introduced the notation

$$
q = \frac {2}{1 + \cos \eta} = \frac {\mu}{\mu_ {k}} > 1.
$$

For the open model, we get the same formula with

$$
q = \frac {2}{1 + \cosh \eta} = \frac {\mu}{\mu_ {k}} <   1.
$$

[Source: The Classical Theory of Fields, §110, Problem 1, English PDF p. 361.]

---
