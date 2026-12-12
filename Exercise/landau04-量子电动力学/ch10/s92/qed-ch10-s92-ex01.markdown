## 题面

> [中文第 4 卷 · §92 · 第 1 题 · 原书 PDF 第 408 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex) / [英文第 4 卷 · §92 · 第 1 题 · 原书 PDF 第 410 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex)

在玻恩近似下，求两个荷质比 $e_1/m_1$ 与 $e_2/m_2$ 不同的粒子作非相对论库仑碰撞时的轫致辐射截面。$e_1,e_2$ 为带符号的电荷，采用高斯单位制，计算中取 $\hbar=c=1$。

## 解答

### 解题思路

先在质心系把两个粒子的电偶极矩写成相对坐标的函数。计算辐射所需的偶极矩阵元时，先求偶极矩二阶导数的矩阵元，因为它正比于库仑力，可以直接用玻恩近似的平面波求傅里叶变换。

### 质心系中的偶极矩阵元

令 $M=m_1+m_2$、$\mu=m_1m_2/M$、$\boldsymbol r=\boldsymbol r_1-\boldsymbol r_2$。质心系中 $\boldsymbol r_1=(m_2/M)\boldsymbol r$，$\boldsymbol r_2=-(m_1/M)\boldsymbol r$。记 $\Delta=e_1/m_1-e_2/m_2$，则

$$
\boldsymbol d=e_1\boldsymbol r_1+e_2\boldsymbol r_2=\mu\Delta\boldsymbol r,
\qquad
\ddot{\boldsymbol d}=-\Delta e_1e_2\nabla\frac1r .
$$

第二式用了相对运动方程 $\mu\ddot{\boldsymbol r}=-\nabla(e_1e_2/r)$。对能量分别为 $p^2/(2\mu)$ 和 $p'^2/(2\mu)$ 的初、末态，矩阵元的时间依赖为 $\exp(-\mathrm i\omega t)$，其中

$$
\omega=\frac{p^2-p'^2}{2\mu},
\qquad
\boldsymbol d_{fi}=-\frac{(\ddot{\boldsymbol d})_{fi}}{\omega^2}.
$$

在非相对论偶极近似下，能量关系中略去质心反冲动能。令 $\boldsymbol p=\mu\boldsymbol v$、$\boldsymbol p'=\mu\boldsymbol v'$，并定义 $\boldsymbol q=\boldsymbol p'-\boldsymbol p$。因 $\ddot{\boldsymbol d}$ 已含一次库仑相互作用，计算其最低阶矩阵元时可用平面波。以末态为左指标，分部积分给出

$$
\int \mathrm d^3r\,e^{-\mathrm i\boldsymbol q\cdot\boldsymbol r}
\nabla\frac1r
=\mathrm i\boldsymbol q\int\mathrm d^3r\,
\frac{e^{-\mathrm i\boldsymbol q\cdot\boldsymbol r}}r
=\frac{4\pi\mathrm i\boldsymbol q}{q^2}.
$$

因此 $\boldsymbol d_{fi}=4\pi\mathrm i\,\Delta e_1e_2\boldsymbol q/(\omega^2q^2)$。这里的指标顺序 $\boldsymbol p'\boldsymbol p$ 与所定义的动量转移 $\boldsymbol q$ 相配。

### 微分截面与频谱

记光子方向为 $\boldsymbol n=\boldsymbol k/\omega$，单位极化矢量为 $\boldsymbol e$。在高斯单位制下，偶极跃迁的单光子耦合给出因子 $2\pi\omega|\boldsymbol e^*\cdot\boldsymbol d_{fi}|^2$，光子的态密度为 $\omega^2\mathrm d\omega\,\mathrm d\Omega_{\boldsymbol k}/(2\pi)^3$。再乘费米黄金律的 $2\pi$ 与末态相对运动的态密度 $\mathrm d^3p'/(2\pi)^3$，除以入射流 $v$。能量 $\delta$ 函数将 $p'^2\mathrm dp'$ 的积分化为 $\mu p'$，于是固定光子极化的截面为

$$
\mathrm d\sigma_{\boldsymbol k\boldsymbol p'}
=
\frac{e_1^2e_2^2\Delta^2}{\pi^2}\frac{v'}v
\frac{\mu^2}{q^4}
|\boldsymbol e^*\cdot\boldsymbol q|^2
\frac{\mathrm d\omega}{\omega}
\,\mathrm d\Omega_{\boldsymbol p'}\,\mathrm d\Omega_{\boldsymbol k}.
$$

设 $\Theta$ 为光子方向与 $\boldsymbol q$ 的夹角，$\theta$ 为 $\boldsymbol p$ 与 $\boldsymbol p'$ 的夹角。$\boldsymbol q$ 位于散射平面内。对两个横向极化求和得到 $q^2-(\boldsymbol n\cdot\boldsymbol q)^2=q^2\sin^2\Theta$。利用 $\int\sin^2\Theta\,\mathrm d\Omega_{\boldsymbol k}=8\pi/3$，再对末动量的方位角积分，得到

$$
\mathrm d\sigma_{\omega\theta}
=\frac{16}{3}e_1^2e_2^2\Delta^2\frac{v'}v
\frac{\mathrm d\omega}{\omega}
\frac{\sin\theta\,\mathrm d\theta}
{v^2+v'^2-2vv'\cos\theta}.
$$

固定 $\omega$ 时，$v'= \sqrt{v^2-2\omega/\mu}$。令 $u=\cos\theta$，散射角积分为

$$
\int_{-1}^{1}\frac{\mathrm du}{v^2+v'^2-2vv'u}
=\frac1{vv'}\ln\frac{v+v'}{v-v'}.
$$

所以对两个末态方向都积分后的频谱为

$$
\boxed{
\mathrm d\sigma_\omega
=\frac{16}{3}e_1^2e_2^2
\left(\frac{e_1}{m_1}-\frac{e_2}{m_2}\right)^2
\frac1{v^2}\ln\frac{v+v'}{v-v'}\,
\frac{\mathrm d\omega}{\omega}
},
\qquad 0<\omega<\frac{\mu v^2}{2}.
$$

当 $m_2\to\infty$ 且 $e_2$ 固定时，$\mu\to m_1$，$\Delta\to e_1/m_1$，结果化为固定库仑中心的轫致辐射截面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The dipole moment of two particles with charges $e_{1}$ , $e_{2}$ and masses $m_{1}$ , $m_{2}$ , in their centre-of-mass system, is

$$
\mathbf {d} = \mu \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) \mathbf {r},
$$

where $\mu = m_1m_2 / (m_1 + m_2)$ , $\mathbf{r} = \mathbf{r}_1 - \mathbf{r}_2$ . Hence

$$
\ddot {\mathbf {d}} = \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) \mu \ddot {\mathbf {r}} = - \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) \nabla \frac {e _ {1} e _ {2}}{r}.
$$

The matrix element is

$$
\mathbf {d} _ {\mathbf {p} ^ {\prime} \mathbf {p}} = - \frac {1}{\omega^ {2}} (\ddot {\mathbf {d}}) _ {\mathbf {p} ^ {\prime} \mathbf {p}}, \quad \omega = (p ^ {2} - p ^ {\prime 2}) / 2 \mu ,
$$

where $\mathbf{p} = \mu \mathbf{v}$ , $\mathbf{p}' = \mu \mathbf{v}'$ are the momenta of relative motion, and it is calculated from the plane waves‡

$$
\psi_ {\mathbf {p}} = e ^ {i \mathbf {p} \cdot \mathbf {r}}, \quad \psi_ {\mathbf {p} ^ {\prime}} = e ^ {i \mathbf {p} ^ {\prime} \cdot \mathbf {r}}
$$

by means of the formula

$$
\left(\nabla \frac {1}{r}\right) _ {\mathbf {p} ^ {\prime} \mathbf {p}} = \frac {4 \pi i \mathbf {q}}{q ^ {2}}, \quad \mathbf {q} = \mathbf {p} ^ {\prime} - \mathbf {p}.
$$

‡ The replacement of two particles by a single particle having the reduced mass is, of course, permissible only in the non-relativistic case.

The result is

$$
d \sigma_ {\mathbf {k p} ^ {\prime}} = \frac {e _ {1} ^ {2} e _ {2} ^ {2}}{\pi^ {2}} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {v ^ {\prime}}{v} \frac {\mu^ {2}}{q ^ {4}} (\mathbf {e} \cdot \mathbf {q}) (\mathbf {e} ^ {*} \cdot \mathbf {q}) \frac {d \omega}{\omega} d o _ {\mathbf {p} ^ {\prime}} d o _ {\mathbf {k}}.
$$

After summation over polarizations, the angular distribution of the radiation is given by a factor $\sin^{2}\Theta$ , where $\Theta$ is the angle between the direction of the photon k and the vector q, which lies in the scattering plane (see (45.4a)).

After integration over the directions of the photon we have

$$
d \sigma_ {\omega \theta} = \frac {1 6}{3} e _ {1} ^ {2} e _ {2} ^ {2} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {v ^ {\prime}}{v} \frac {d \omega}{\omega} \frac {\sin \theta d \theta}{v ^ {2} + v ^ {\prime 2} - 2 v v ^ {\prime} \cos \theta},
$$

where $\theta$ is the scattering angle. Finally, integration with respect to $\theta$ gives

$$
d \sigma_ {\omega} = \frac {1 6}{3} e _ {1} ^ {2} e _ {2} ^ {2} \left(\frac {e _ {1}}{m _ {1}} - \frac {e _ {2}}{m _ {2}}\right) ^ {2} \frac {1}{v ^ {2}} \log \frac {v + v ^ {\prime}}{v - v ^ {\prime}} \frac {d \omega}{\omega}.
$$

For radiation in the field of a fixed centre of Coulomb force, this formula is equivalent to (92.16).

---
