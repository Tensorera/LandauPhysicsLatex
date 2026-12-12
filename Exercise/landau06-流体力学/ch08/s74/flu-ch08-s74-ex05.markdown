## 题面

> [中文第 6 卷 · §74 · 第 5 题 · 原书 PDF 第 340 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex) / [英文第 6 卷 · §74 · 第 5 题 · 原书 PDF 第 299 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch08-ex-s74-problems.tex)

半径为 $R$ 的球体在理想可压缩流体中作任意平动，球速远小于声速。求球体运动所引起的流动。

## 解答

### 解题思路

球面上给定的法向速度为 $\boldsymbol u(t)\cdot\boldsymbol n$，具有偶极角分布。对一个向外传播的矢量球面波取散度，就能构造出这种分布，再由球面条件求出偶极系数随时间的变化。

### 构造偶极势并施加边界条件

设 $c$ 为声速，$\rho$ 为平衡密度，$\boldsymbol u(t)$ 为球心速度。求由球的运动产生、无入射声波的流动。令 $s=t-(r-R)/c$，其中 $r$ 从延迟时刻 $s$ 的球心量起，$\boldsymbol n$ 为相应的径向单位矢量。在球速远小于 $c$ 的线性近似下，求导时可把这个原点视为固定。球心运动给导数带来的相对修正为球速与声速之比的量级，乘上本身已是一阶扰动的势后属于高阶项。

取每个分量都是向外球面波的矢量 $\boldsymbol f(s)/r$。空间导数与波动算符可交换，所以它的散度也是球外波动方程的解。由 $\nabla s=-\boldsymbol n/c$ 得

$$
\varphi(r,t)=\nabla\cdot\frac{\boldsymbol f(s)}{r}
=-\frac{\boldsymbol f(s)\cdot\boldsymbol n}{r^2}
-\frac{\boldsymbol f'(s)\cdot\boldsymbol n}{cr}.
$$

这里撇号表示对 $\boldsymbol f$ 的时间自变量求导。径向求导时 $\boldsymbol n$ 固定，因此

$$
v_r
=\boldsymbol n\cdot
\left(\frac{2\boldsymbol f(s)}{r^3}
+\frac{2\boldsymbol f'(s)}{cr^2}
+\frac{\boldsymbol f''(s)}{c^2r}\right).
$$

在 $r=R$ 处有 $s=t$，且不可穿透条件 $v_r=\boldsymbol u(t)\cdot\boldsymbol n$ 对所有方向 $\boldsymbol n$ 成立。将三个径向系数乘以 $c^2R$，得到矢量方程

$$
\boldsymbol f''(t)+\frac{2c}{R}\boldsymbol f'(t)
+\frac{2c^2}{R^2}\boldsymbol f(t)=Rc^2\boldsymbol u(t).
$$

### 求解时间响应与流速场

记 $\alpha=c/R$。齐次方程的特征根为 $-\alpha\pm i\alpha$，所以因果格林函数在 $\sigma>0$ 时为 $G(\sigma)=e^{-\alpha\sigma}\sin(\alpha\sigma)/\alpha$，在 $\sigma<0$ 时为零。其归一化由 $G(0^+)=0$、$G'(0^+)=1$ 确定。将它与右端卷积，得到

$$
\boxed{
\boldsymbol f(s)=cR^2\int_{-\infty}^{s}
e^{-c(s-\tau)/R}\sin\left(\frac{c(s-\tau)}{R}\right)
\boldsymbol u(\tau)\,\mathrm d\tau .
}
$$

如果球从静止开始运动，积分在启动前为零。如果驱动自远过去就持续存在，公式给出由该历史决定的有界响应。例如，恒定球速给出恒定的 $\boldsymbol f=R^3\boldsymbol u/2$，此时 $\boldsymbol f$ 在远过去也取该常值。

对 $\varphi$ 求完整的空间梯度时，还须对角度因子求导。利用固定向量 $\boldsymbol b$ 所满足的 $\nabla(\boldsymbol b\cdot\boldsymbol n)=[\boldsymbol b-(\boldsymbol b\cdot\boldsymbol n)\boldsymbol n]/r$，并保留 $\boldsymbol f(s)$ 对传播延迟的导数，可得

$$
\boxed{
\boldsymbol v(r,t)=
\frac{3(\boldsymbol f\cdot\boldsymbol n)\boldsymbol n-\boldsymbol f}{r^3}
+\frac{3(\boldsymbol f'\cdot\boldsymbol n)\boldsymbol n-\boldsymbol f'}{cr^2}
+\frac{(\boldsymbol f''\cdot\boldsymbol n)\boldsymbol n}{c^2r},
}
$$

其中 $\boldsymbol f,\boldsymbol f',\boldsymbol f''$ 均取在 $s=t-(r-R)/c$。压强和密度扰动分别由 $p'=-\rho\,\partial_t\varphi$、$\rho'=p'/c^2$ 得到。恒速时只剩 $r^{-3}$ 项，在球面上确实给出 $v_r=\boldsymbol u\cdot\boldsymbol n$。随时间变化的运动还产生按 $1/r$ 衰减的径向辐射项。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We seek a solution in the form

$$
\phi = \operatorname{div} [ \mathbf {f} (t ^ {\prime}) / r ],\tag{1}
$$

where r is the distance from the origin, taken at the position of the centre of the sphere at the time $t' = t - (r - R)/c$ ; since the velocity u of the sphere is small compared with the velocity of sound, the movement of the origin may be neglected. The fluid velocity is

$$
\mathbf {v} = \operatorname{grad} \phi = \frac {3 (\mathbf {f} \cdot \mathbf {n}) \mathbf {n} - \mathbf {f}}{r ^ {3}} + \frac {3 (\mathbf {f} ^ {\prime} \cdot \mathbf {n}) \mathbf {n} - \mathbf {f} ^ {\prime}}{c r ^ {2}} + \frac {(\mathbf {f} ^ {\prime \prime} \cdot \mathbf {n}) \mathbf {n}}{c ^ {2} r},\tag{2}
$$

where n is a unit vector in the direction of r, and the prime denotes differentiation with respect to the argument of f. The boundary condition is $v_{r} = u \cdot n$ for r = R, whence $\mathbf{f}''(t) + (2c/R)\mathbf{f}'(t) + (2c^{2}/R^{2})\mathbf{f}(t) = Rc^{2}\mathbf{u}(t)$ . Solving this equation by variation of the parameters, we obtain for the function $\mathbf{f}(t)$ the general expression

$$
\mathbf {f} (t) = c R ^ {2} e ^ {- c t / R} \int_ {- \infty} ^ {t} \mathbf {u} (\tau) \sin \frac {c (t - \tau)}{R} e ^ {c \tau / R} d \tau .\tag{3}
$$

In substituting in (1), we must replace $t$ by $t'$ . The lower limit is taken as $-\infty$ so that $\mathbf{f}$ shall be zero for $t = -\infty$ .

---
