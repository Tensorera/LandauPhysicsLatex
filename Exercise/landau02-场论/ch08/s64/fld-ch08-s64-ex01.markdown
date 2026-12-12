## 题面

> [中文第 2 卷 · §64 · 第 1 题 · 原书 PDF 第 198 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s64-problems.tex) / [英文第 2 卷 · §64 · 第 1 题 · 原书 PDF 第 176 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch08-ex-s64-problems.tex)

在高斯单位制中，将真空中作匀速直线运动的点电荷所产生的电磁场展开为平面波。

## 解答

### 解题思路

点电荷的密度只是随时间平移，因而它的每个空间傅里叶分量都带有已知的时间相位。用这个相位求解势的波动方程，再把空间和时间微分变成相应的乘法，即可求出电场和磁场的谱。

### 求标势和矢势的傅里叶分量

令电荷 $e$ 在 $t=0$ 经过原点，恒定速度为 $\boldsymbol v$，且 $|\boldsymbol v|<c$。于是

$$
\rho(\boldsymbol r,t)=e\,\delta^{(3)}(\boldsymbol r-\boldsymbol vt),
\qquad
\boldsymbol j=\boldsymbol v\rho.
$$

对任意场量 $f$，采用空间傅里叶展开

$$
f(\boldsymbol r,t)=\int e^{i\boldsymbol k\cdot\boldsymbol r}
f_{\boldsymbol k}(t)\frac{\mathrm{d}^3k}{(2\pi)^3},
\qquad k=|\boldsymbol k|.
$$

因此 $\rho_{\boldsymbol k}=e\,e^{-i\omega_{\boldsymbol k}t}$，其中 $\omega_{\boldsymbol k}=\boldsymbol k\cdot\boldsymbol v$，并且 $\boldsymbol j_{\boldsymbol k}=\boldsymbol v\rho_{\boldsymbol k}$。在洛伦兹规范下，标势和矢势分别满足

$$
\left(\nabla^2-\frac{1}{c^2}\partial_t^2\right)\varphi=-4\pi\rho,
\qquad
\left(\nabla^2-\frac{1}{c^2}\partial_t^2\right)\boldsymbol A
=-\frac{4\pi}{c}\boldsymbol j.
$$

例如标势的空间傅里叶分量满足

$$
\frac{1}{c^2}\ddot\varphi_{\boldsymbol k}
+k^2\varphi_{\boldsymbol k}=4\pi e\,e^{-i\omega_{\boldsymbol k}t}.
$$

所求的是随匀速电荷平移的源场，取与源同频的特解。时间二阶导数乘上 $-\omega_{\boldsymbol k}^2$。记 $D_{\boldsymbol k}=k^2-\omega_{\boldsymbol k}^2/c^2$，则

$$
\varphi_{\boldsymbol k}(t)=
\frac{4\pi e}{D_{\boldsymbol k}}e^{-i\omega_{\boldsymbol k}t},
\qquad
\boldsymbol A_{\boldsymbol k}(t)=
\frac{4\pi e\,\boldsymbol v}{cD_{\boldsymbol k}}e^{-i\omega_{\boldsymbol k}t}.
$$

矢势前的 $\boldsymbol v/c$ 来自波动方程的源项 $\boldsymbol j/c=\rho\boldsymbol v/c$。对任意 $\boldsymbol k\ne\boldsymbol 0$，都有 $D_{\boldsymbol k}>0$。

### 电场和磁场的平面波展开

由 $\boldsymbol E=-\nabla\varphi-c^{-1}\partial_t\boldsymbol A$ 和 $\boldsymbol H=\nabla\times\boldsymbol A$，分别得到

$$
\begin{aligned}
\boldsymbol E_{\boldsymbol k}
&=-i\boldsymbol k\varphi_{\boldsymbol k}
+\frac{i\omega_{\boldsymbol k}}{c}\boldsymbol A_{\boldsymbol k}\\
&=\frac{4\pi i e}{D_{\boldsymbol k}}
\left(-\boldsymbol k+
\frac{\omega_{\boldsymbol k}}{c^2}\boldsymbol v\right)
e^{-i\omega_{\boldsymbol k}t},
\\[4pt]
\boldsymbol H_{\boldsymbol k}
&=i\boldsymbol k\times\boldsymbol A_{\boldsymbol k}
=\frac{4\pi i e}{cD_{\boldsymbol k}}
(\boldsymbol k\times\boldsymbol v)e^{-i\omega_{\boldsymbol k}t}.
\end{aligned}
$$

将这两个分量分别代入傅里叶展开，即得 $\boldsymbol E(\boldsymbol r,t)$ 和 $\boldsymbol H(\boldsymbol r,t)$。每个分量的总相位为 $\boldsymbol k\cdot(\boldsymbol r-\boldsymbol vt)$，对应的频率 $\omega_{\boldsymbol k}$ 由源的平移决定。由于 $|\omega_{\boldsymbol k}|<ck$，这些分量属于随电荷一起运动的场。静止极限给出库仑场的分量 $-4\pi i e\,\boldsymbol k/k^2$ 和零磁场。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We proceed in similar fashion to that used in § 51. We write the charge density in the form $\varrho = e\delta (\mathbf{r} - \mathbf{v}t)$ , where $\mathbf{v}$ is the velocity of the particle. Taking Fourier components of the equation $\square \phi = -4\pi e\delta (\mathbf{r} - \mathbf{v}t)$ , we find $(\square \phi)_{\mathbf{k}} = -4\pi ee^{-i(\mathbf{v}\cdot \mathbf{k})t}$ .

On the other hand, from

$$
\phi = \int e ^ {i \mathbf {k} \cdot \mathbf {r}} \phi_ {\mathbf {k}} \frac {d ^ {3} k}{(2 \pi) ^ {3}}
$$

we have

$$
(\Box \phi) _ {\mathbf {k}} = - k ^ {2} \phi_ {\mathbf {k}} - \frac {1}{c ^ {2}} \frac {\partial^ {2} \phi_ {\mathbf {k}}}{\partial t ^ {2}}.
$$

Thus,

$$
\frac {1}{c ^ {2}} \frac {\partial^ {2} \phi_ {\mathbf {k}}}{\partial t ^ {2}} + k ^ {2} \phi_ {\mathbf {k}} = 4 \pi e e ^ {- i (\mathbf {k} \cdot \mathbf {v}) t},
$$

from which, finally

$$
\phi_ {\mathbf {k}} = 4 \pi e \frac {e ^ {- i (\mathbf {k} \cdot \mathbf {v}) t}}{k ^ {2} - \left(\frac {\mathbf {k} \cdot \mathbf {v}}{c}\right) ^ {2}}.
$$

From this it follows that the wave with wave vector $\mathbf{k}$ has the frequency $\omega = \mathbf{k} \cdot \mathbf{v}$ . Similarly, we obtain for the vector potential,

$$
\mathbf {A} _ {\mathbf {k}} = 4 \pi e - \frac {\mathbf {v} e ^ {- i (\mathbf {k} \cdot \mathbf {v}) t}}{k ^ {2} - \left(\frac {\mathbf {k} \cdot \mathbf {v}}{c}\right) ^ {2}}.
$$

Finally, we have for the fields,

$$
\mathbf {E} _ {\mathbf {k}} = - i \mathbf {k} \phi_ {\mathbf {k}} + i \frac {\mathbf {k} \cdot \mathbf {v}}{c} \mathbf {A} _ {\mathbf {k}} = 4 \pi e i \frac {- \mathbf {k} + \frac {(\mathbf {k} \cdot \mathbf {v})}{c ^ {2}} \mathbf {v}}{k ^ {2} - \left(\frac {\mathbf {k} \cdot \mathbf {v}}{c}\right) ^ {2}} e ^ {- i (\mathbf {k} \cdot \mathbf {v}) t},
$$

$$
\mathbf {H} _ {\mathbf {k}} = i \mathbf {k} \times \mathbf {A} _ {\mathbf {k}} = \frac {4 \pi e}{c} i \frac {\mathbf {k} \times \mathbf {v}}{k ^ {2} - \left(\frac {\mathbf {k} \cdot \mathbf {v}}{c}\right) ^ {2}} e ^ {- i (\mathbf {k} \cdot \mathbf {v}) t}.
$$

[Source: The Classical Theory of Fields, §64, Problem 1, English PDF pp. 176–177.]

---
