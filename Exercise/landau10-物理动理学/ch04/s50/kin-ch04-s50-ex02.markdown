## 题面

> [中文第 10 卷 · §50 · 第 2 题 · 原书 PDF 第 206 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s50-problems.tex) / [英文第 10 卷 · §50 · 第 2 题 · 原书 PDF 第 218 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s50-problems.tex)

求相对论性洛伦兹等离子体的直流电导率。取离子质量趋于无穷大，忽略电子之间的碰撞，只保留电子受到离子的散射。采用高斯单位制，温度以能量为单位。

## 解答

### 解题思路

均匀恒定电场驱动的分布扰动正比于 $\boldsymbol E\cdot\boldsymbol v$，属于角分布的一阶谐波。先用输运截面求这个谐波的弛豫频率，再对扰动分布取电流矩。

### 从小角散射求电导率

设 $p=|\boldsymbol p|$，$\mathcal E(p)=\sqrt{m^2c^4+p^2c^2}$，$v=pc^2/\mathcal E$。平衡分布 $f_0\propto e^{-\mathcal E/T_{\mathrm e}}$，归一化为 $\int f_0\,d^3p=N_{\mathrm e}$。电子的电荷为 $-e$，因而稳态线性化方程为

$$
-e\boldsymbol E\cdot\nabla_{\boldsymbol p} f_0
=-\nu_{\mathrm{ei}}(p)\,\delta f,\qquad
\delta f=-\frac{e\,\boldsymbol E\cdot\boldsymbol v}
{T_{\mathrm e}\nu_{\mathrm{ei}}(p)}f_0.
$$

经过单个离子时，相对论性电子在小偏转近似下获得横向冲量 $2ze^2/(bv)$，所以散射角 $\chi\simeq 2ze^2/(bvp)$。取 $1-\cos\chi\simeq\chi^2/2$，有

$$
\sigma_{\mathrm t}
\simeq\int\frac{\chi^2}{2}\,2\pi b\,db
=\frac{4\pi z^2e^4L}{v^2p^2},
\qquad
\nu_{\mathrm{ei}}(p)=N_{\mathrm i}v\sigma_{\mathrm t}
=\frac{4\pi z^2e^4N_{\mathrm i}L}{vp^2},
$$

其中 $L$ 在库仑对数近似下取代表值。由 $\boldsymbol j=-e\int\boldsymbol v\,\delta f\,d^3p$，对各向同性分布作角平均得

$$
\sigma
=\frac{e^2N_{\mathrm e}}{3T_{\mathrm e}}
\left\langle \frac{v^2}{\nu_{\mathrm{ei}}(p)}\right\rangle
=\boxed{\frac{\langle v^3p^2\rangle}{12\pi ze^2T_{\mathrm e}L}}.
$$

这里 $\langle\cdots\rangle$ 表示以 $f_0/N_{\mathrm e}$ 加权，最后一步用了准中性条件 $N_{\mathrm e}=zN_{\mathrm i}$。因此散射频率中的电荷因子为 $z^2$，电导率分母中剩下一个 $z$。

### 极端相对论性极限

当 $T_{\mathrm e}\gg mc^2$ 时，取 $v=c$ 和 $\mathcal E=pc$。令 $a=c/T_{\mathrm e}$，则

$$
\left\langle p^2\right\rangle
=\frac{\int_0^\infty p^4e^{-ap}\,dp}{\int_0^\infty p^2e^{-ap}\,dp}
=\frac{4!}{2!}\,a^{-2}=12\left(\frac{T_{\mathrm e}}c\right)^2.
$$

代入得到

$$
\boxed{\sigma=\frac{cT_{\mathrm e}}{\pi ze^2L}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. When we neglect ce collisions and go to the limit $M \to \infty$ , the process of solution in the relativistic case is the same as for the non-relativistic problem in §44. The correction to the distribution function in a constant ( $\omega = 0$ ) electric field is again

$$
\delta f = - [ e \mathbf {E} \cdot \mathbf {v} / T _ {c} \nu_ {d} (p) ] f _ {0}
$$

(cf. (44.5)), the only difference being that the collision frequency is now determined by the relativistic Rutherford scattering cross-section:

$$
v _ {i i} (p) = N _ {t} e \sigma_ {t}, \quad \sigma_ {t} \simeq \int_ {2} ^ {1} x ^ {2} d \sigma = 4 \pi z ^ {2} e ^ {4} L / v ^ {2} p ^ {2}.
$$

Calculating the current as the integral $-e\int v\delta f d^1 p$ , we find as the conductivity

$$
\sigma = \langle v ^ {3} p ^ {2} \rangle / 1 2 \pi z e ^ {2} T _ {e} L.
$$

In the ultra-relativistic case, $v \simeq c$ , $(p^2) = 12(T_e / c)^2$ , and so

$$
\sigma = c T d \pi z e ^ {2} L.
$$

---
