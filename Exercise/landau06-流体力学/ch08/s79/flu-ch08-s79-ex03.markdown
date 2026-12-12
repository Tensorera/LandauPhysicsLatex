## 题面

> [中文第 6 卷 · §79 · 第 3 题 · 原书 PDF 第 361 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex) / [英文第 6 卷 · §79 · 第 3 题 · 原书 PDF 第 316 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s79-problems.tex)

求声音在热导率极高的介质中传播时的色散关系。

## 解答

### 解题思路

热传导会使流体质点的比熵发生变化，因此要把线性热传导方程和声波的动力学方程联立。以压强扰动和温度扰动为未知量，代入平面波形式，两式的相容条件就给出波数与频率的关系。

### 建立色散方程

设介质原先均匀静止，平衡密度和温度为 $\rho,T$，撇号表示小扰动。记热导率为 $\varkappa$，热扩散率为 $\chi=\varkappa/(\rho c_p)$，其中 $c_p,c_v$ 分别为单位质量的定压、定容热容。考察热传导效应时忽略黏性。由线性连续性方程和动量方程，

$$
\partial_t\rho'+\rho\nabla\cdot\boldsymbol v'=0,
\qquad
\rho\partial_t\boldsymbol v'=-\nabla p',
$$

消去速度即得 $\partial_t^2\rho'=\Delta p'$。英文材料把左端的 $\rho'$ 识别成了 $p'$，这里的密度二阶时间导数由连续性方程确定。线性熵方程为

$$
\partial_t s'=\frac{\varkappa}{\rho T}\Delta T'.
$$

定义等温和绝热声速，以及体膨胀系数

$$
c_T^2=\left(\frac{\partial p}{\partial\rho}\right)_T,
\qquad
c_s^2=\left(\frac{\partial p}{\partial\rho}\right)_s,
\qquad
\alpha=-\frac{1}{\rho}\left(\frac{\partial\rho}{\partial T}\right)_p.
$$

由 $c_p=T(\partial s/\partial T)_p$ 和麦克斯韦关系 $(\partial s/\partial p)_T=-(\partial(1/\rho)/\partial T)_p=-\alpha/\rho$，有

$$
\rho'=\frac{p'}{c_T^2}-\rho\alpha T',
\qquad
s'=\frac{c_p}{T}T'-\frac{\alpha}{\rho}p'.
$$

令 $s'=0$，将此时的 $T'/p'$ 代回密度关系，可得

$$
\frac{1}{c_s^2}=\frac{1}{c_T^2}-\frac{\alpha^2T}{c_p}.
$$

再由绝热与等温压缩率之比 $\kappa_s/\kappa_T=c_v/c_p$，有 $c_T^2/c_s^2=c_v/c_p$。

对正实频率 $\omega$，取扰动正比于 $\exp[\mathrm i(kx-\omega t)]$，并记 $K=k^2$。两个线性方程化为

$$
\begin{aligned}
\left(K-\frac{\omega^2}{c_T^2}\right)p'+\omega^2\rho\alpha T'&=0,\\
\frac{\mathrm i\omega\alpha T}{\rho c_p}p'
+\left(\chi K-\mathrm i\omega\right)T'&=0.
\end{aligned}
$$

令系数行列式为零，除以 $\chi$，得到

$$
\left(K-\frac{\omega^2}{c_T^2}\right)
\left(K-\frac{\mathrm i\omega}{\chi}\right)
-\frac{\mathrm i\omega^3}{\chi}\frac{\alpha^2T}{c_p}=0.
$$

代入声速关系，得到所求的色散关系

$$
\boxed{
k^4-k^2\left(\frac{\omega^2}{c_T^2}
+\frac{\mathrm i\omega}{\chi}\right)
+\frac{\mathrm i\omega^3}{\chi c_s^2}=0
}.
$$

沿 $+x$ 方向传播的衰减声波取 $\operatorname{Re}k>0$、$\operatorname{Im}k\geq 0$，振幅吸收系数为 $\operatorname{Im}k$。

### 声波支的低频和高频极限

低频时，$\omega\chi/c_T^2\ll1$。将色散方程写成

$$
K\left(K-\frac{\omega^2}{c_T^2}\right)
-\frac{\mathrm i\omega}{\chi}
\left(K-\frac{\omega^2}{c_s^2}\right)=0.
$$

声波根的首项是 $K_0=\omega^2/c_s^2$。在第一项中代入 $K_0$，在第二项中保留 $K-K_0$，再对 $K$ 开平方，得到

$$
k\simeq\frac{\omega}{c_s}
+\mathrm i\frac{\omega^2\chi}{2c_s}
\left(\frac{1}{c_T^2}-\frac{1}{c_s^2}\right).
$$

用 $c_s^2/c_T^2=c_p/c_v$ 可将虚部写成 $\omega^2\chi(c_p/c_v-1)/(2c_s^3)$。一个周期内的热扩散距离量级为 $\sqrt{\chi/\omega}$，远小于波长量级 $c_s/\omega$，所以声速趋于绝热值 $c_s$。

高频时，$\omega\chi/c_T^2\gg1$。令 $K=\omega^2/c_T^2+\Delta K$，在色散方程中保留 $\Delta K$ 的主导项，

$$
\frac{\omega^2}{c_T^2}\Delta K
\simeq\frac{\mathrm i\omega^3}{\chi}
\left(\frac{1}{c_T^2}-\frac{1}{c_s^2}\right).
$$

由此得

$$
k\simeq\frac{\omega}{c_T}
+\mathrm i\frac{c_T}{2\chi}
\left(1-\frac{c_T^2}{c_s^2}\right).
$$

此时热扩散能在一个周期内抹平波长尺度上的温差，声速趋于等温值 $c_T$。振幅吸收系数的主项与频率无关，和热导率成反比。由 $1/c_s^2=1/c_T^2-\alpha^2T/c_p$ 可知，通常 $c_T<c_s$，在 $\alpha=0$ 时两者相等，热传导引起的声吸收也消失。这里的高频是相对于热扩散尺度而言的，仍采用忽略黏性的流体力学近似。

### 热波支

两根之和为 $\omega^2/c_T^2+\mathrm i\omega/\chi$。低频时，从中减去声波根，得到 $K_{\mathrm{热}}\simeq \mathrm i\omega/\chi$。高频时，从两根之和减去 $\omega^2/c_T^2+\Delta K$，则得 $K_{\mathrm{热}}\simeq \mathrm i\omega c_T^2/(\chi c_s^2)$。取随 $x$ 增大而衰减的平方根，

$$
k_{\mathrm{热}}\simeq
\begin{cases}
(1+\mathrm i)\sqrt{\dfrac{\omega}{2\chi}},
& \omega\chi/c_T^2\ll1,\\[6pt]
(1+\mathrm i)\sqrt{\dfrac{\omega c_v}{2\chi c_p}},
& \omega\chi/c_T^2\gg1.
\end{cases}
$$

热波的衰减率与空间相位变化率同量级，因而在一个空间周期内就会显著衰减。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the presence of a large thermal conductivity the flow in a sound wave is not adiabatic. Hence, instead of the condition of constant entropy, we now have

$$
\dot {s} ^ {\prime} = \kappa \triangle T ^ {\prime} / \rho T,\tag{1}
$$

which is the linearized form of equation (49.4) without the viscosity terms. As a second equation we take

$$
\ddot {\boldsymbol {p}} ^ {\prime} = \triangle \boldsymbol {p} ^ {\prime},\tag{2}
$$

which is obtained by eliminating v from equations (64.2) and (64.3). Taking as the fundamental variables $p'$ and $T'$ , we write $\rho'$ and $s'$ in the form

$$
\rho^ {\prime} = (\partial \rho / \partial T) _ {p} T ^ {\prime} + (\partial \rho / \partial p) _ {T} p ^ {\prime}, \quad s ^ {\prime} = (\partial s / \partial T) _ {p} T ^ {\prime} + (\partial s / \partial p) _ {T} p ^ {\prime}.
$$

We substitute these expressions in (1) and (2), and then seek $T'$ and $p'$ in a form proportional to $e^{i(kx - \omega t)}$ . The compatibility condition for the resulting two equations for $p'$ and $T'$ can (by using various relations between the derivatives of thermodynamic quantities) be brought to the form

$$
k ^ {4} - k ^ {2} \left(\frac {\omega^ {2}}{c _ {T} {} ^ {2}} + \frac {i \omega}{\chi}\right) + \frac {i \omega^ {3}}{\chi c _ {s} {} ^ {2}} = 0,\tag{3}
$$

which gives the required relation between $k$ and $\omega$ . We have here used the notation

$$
c _ {s} ^ {2} = (\partial p / \partial \rho) _ {s}, \quad c _ {T} ^ {2} = (\partial p / \partial \rho) _ {T} = c _ {s} ^ {2} / \gamma ,
$$

where $\gamma = c_{p}/c_{v}$ is the ratio of specific heats.

In the limiting case of low frequencies ( $\omega \ll c^{2}/\chi$ ), equation (3) gives

$$
k = \frac {\omega}{c _ {s}} + i \frac {\omega^ {2} \chi}{2 c _ {s}} \left(\frac {1}{c _ {T} ^ {2}} - \frac {1}{c _ {s} ^ {2}}\right),
$$

which corresponds to the propagation of sound with the ordinary "adiabatic" velocity $c_{s}$ and a small absorption coefficient which is the second term in (79.6). This is as it should be, since the condition $\omega \ll c^2 / \chi$ means that, during one period, heat can be transmitted only over a distance $\sim \sqrt{(\chi/\omega)}$ (cf. (51.7)) which is small compared with the wavelength $c/\omega$ .

<!-- Source PDF p. 317 -->

In the opposite limiting case of large frequencies, we find from (3)

$$
k = \frac {\omega}{c _ {T}} + i \frac {c _ {T}}{2 \chi c _ {s} ^ {2}} (c _ {s} ^ {2} - c _ {T} ^ {2}).
$$

In this case the sound is propagated with the “isothermal” velocity $c_{T}$ , which is always less than $c_{s}$ . The absorption coefficient is again small compared with the reciprocal of the wavelength, and is independent of the frequency and inversely proportional to the thermal conductivity.†

<!-- Source footnote, PDF p. 317 -->
† The second root of equation (3), which is quadratic in $k^2$, corresponds to thermal waves which are rapidly damped with increasing $x$. In the limit $\omega\chi\ll c^2$ this root gives

$$
k=\sqrt{\mathrm{i}\omega/\chi}=(1+\mathrm{i})\sqrt{\omega/2\chi},
$$

in agreement with (52.15). In the case $\omega\chi\gg c^2$ we have

$$
k=(1+\mathrm{i})\sqrt{\omega c_v/2\chi c_p}.
$$

---
