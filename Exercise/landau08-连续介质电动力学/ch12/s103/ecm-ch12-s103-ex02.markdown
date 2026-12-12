## 题面

> [中文第 8 卷 · §103 · 第 2 题 · 原书 PDF 第 464 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s103-problems.tex) / [英文第 8 卷 · §103 · 第 2 题 · 原书 PDF 第 376 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s103-problems.tex)

导出具有空间色散的介质中，准单色波的时间平均能流密度公式 (103.15)。

## 解答

### 解题思路

从坡印廷定理出发，对准单色波的快振荡作时间平均。空间色散使 $\partial_t\mathbf D$ 多出一项与电场包络的空间梯度成正比的贡献，把这一项写成散度即可读出能流修正。

### 展开缓变包络的材料响应

采用高斯单位制。在 §103 的场表示中，物质响应统一包含在 $\mathbf D$ 中，麦克斯韦方程取 $\mathbf H=\mathbf B$ 的形式。设介质均匀，波包所占的频带内可以忽略吸收，且没有外加电流。以 $\mathbf E,\mathbf B,\mathbf D$ 表示复数场，物理场取其实部。对快振荡周期平均后，坡印廷定理成为

$$
-\nabla\cdot\frac{c}{8\pi}\operatorname{Re}(\mathbf E\times\mathbf B^*)
=\frac{1}{8\pi}\operatorname{Re}
\left(E_i^*\partial_t D_i+B_i^*\partial_t B_i\right).
\tag{1}
$$

重复的笛卡儿指标求和。设电场为

$$
\mathbf E(t,\mathbf r)=\mathbf E_0(t,\mathbf r)
e^{\mathrm{i}(\mathbf k_0\cdot\mathbf r-\omega_0 t)}.
$$

包络的傅里叶分量具有因子 $e^{\mathrm{i}(\mathbf q\cdot\mathbf r-\alpha t)}$，其中 $|\alpha|\ll\omega_0$、$|\mathbf q|\ll|\mathbf k_0|$。记 $\hat\varepsilon_{ij}$ 为将 $E_j$ 映到 $D_i$ 的响应算符。算符 $\partial_t\hat\varepsilon_{ij}$ 在频率 $\omega$、波矢 $\mathbf k$ 的傅里叶分量上等于乘以

$$
f_{ij}(\omega,\mathbf k)=-\mathrm{i}\omega\varepsilon_{ij}(\omega,\mathbf k).
$$

对波包中的各傅里叶分量，在载波处作一阶展开。下面将载波的下标 $0$ 省去，

$$
f_{ij}(\omega+\alpha,\mathbf k+\mathbf q)
\simeq f_{ij}(\omega,\mathbf k)
+\alpha\,\partial_\omega f_{ij}
+q_a\,\partial_{k_a}f_{ij}.
$$

逆变换时，作用在包络上的 $\alpha$ 对应 $\mathrm{i}\partial_t$，$q_a$ 对应 $-\mathrm{i}\partial_a$，其中 $\partial_a=\partial/\partial r_a$。因此，保留包络的一阶导数，

$$
\partial_t D_i\simeq
-\mathrm{i}\omega\varepsilon_{ij}E_j
+e^{\mathrm{i}(\mathbf k\cdot\mathbf r-\omega t)}
\left[
\frac{\partial(\omega\varepsilon_{ij})}{\partial\omega}
\,\partial_t E_{0j}
-\omega\frac{\partial\varepsilon_{ij}}{\partial k_a}
\,\partial_a E_{0j}
\right].
\tag{2}
$$

### 从守恒式读出平均能流

在无吸收条件下，$\varepsilon_{ij}$ 是厄米矩阵，式 (2) 中的零阶项乘以 $E_i^*$ 后实部为零。其余两项的系数矩阵也都是厄米的，并且在均匀介质中取值于固定的载波参数。对这样的矩阵 $M$，有

$$
2\operatorname{Re}\!\left(E_{0i}^*M_{ij}\partial_\xi E_{0j}\right)
=\partial_\xi\!\left(E_{0i}^*M_{ij}E_{0j}\right),
$$

其中 $\xi$ 可以是时间，也可以是任一空间坐标。磁场项同样满足 $\operatorname{Re}(B_i^*\partial_t B_i)=\tfrac12\partial_t|\mathbf B|^2$。将这些结果代入式 (1)，得到 $\partial_t\overline U+\nabla\cdot\overline{\mathbf S}=0$，其中

$$
\overline U
=\frac{1}{16\pi}\left[
|\mathbf B|^2+
E_i^*\frac{\partial(\omega\varepsilon_{ij})}{\partial\omega}E_j
\right],
$$

$$
\boxed{
\overline S_a=
\frac{c}{8\pi}\operatorname{Re}(\mathbf E\times\mathbf B^*)_a
-\frac{\omega}{16\pi}
E_i^*\frac{\partial\varepsilon_{ij}}{\partial k_a}E_j .
}
\tag{103.15}
$$

频率偏导在固定 $\mathbf k$ 时取，波矢偏导在固定 $\omega$ 时取。各二次型中的载波相位相消，所以也可直接用包络计算。当介电张量与 $\mathbf k$ 无关时，第二项消失，平均能流化为通常的坡印廷通量。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We start, as in §80, from formula (80.2), putting there $\mathbf{H} = \mathbf{B}$ in accordance with the description of the field by equations (103.3) and (103.4), expressing all quantities in complex form and averaging over time:

$$
- \operatorname{div} \frac {c}{8 \pi} \operatorname{re} (\mathbf {E} \times \mathbf {H} ^ {*}) = \frac {1}{8 \pi} \operatorname{re} \left(\mathbf {E} ^ {*} \cdot \frac {\partial \mathbf {D}}{\partial t} + \mathbf {B} ^ {*} \cdot \frac {\partial \mathbf {B}}{\partial t}\right).\tag{1}
$$

Let us consider an almost monochromatic plane wave with

$$
\mathbf {E} = \mathbf {E} _ {0} (t, \mathbf {r}) e ^ {i (\mathbf {k} _ {0} \cdot \mathbf {r} - \omega_ {0} t)},
$$

where $\mathbf{E}_0(t,\mathbf{r})$ is a function varying slowly in space and time. The derivative $\partial D_i / \partial t$ is written as $\hat{f}_{ik}E_k$ , with the operator

$$
\hat {f} _ {i k} = \frac {\partial}{\partial t} \hat {\varepsilon} _ {i k};\tag{2}
$$

for a strictly monochromatic wave,

$$
\hat {f} _ {i k} E _ {k} = f _ {i k} E _ {k} = - i \omega \varepsilon_ {i k} (\omega , \mathbf {k}) E _ {k}.
$$

Expanding $\mathbf{E}_{0}(t,\mathbf{r})$ as a Fourier integral with respect to time and coordinates, we can express it as a superposition of components $E_{\alpha\alpha q}e^{i(\mathbf{q}\cdot\mathbf{r}-\alpha t)}$ , with $\alpha\ll\omega_{0}$ and $q\ll k_{0}$ . We then proceed as in the derivation of (80.10). Applying the operator (2) to the function

$$
\mathbf {E} _ {\omega_ {0} + \alpha , \mathbf {k} _ {0} + \mathbf {q}} = \mathbf {E} _ {0 \alpha \mathbf {q}} \exp [ i (\mathbf {k} _ {0} + \mathbf {q}) \cdot \mathbf {r} - i (\omega_ {0} + \alpha) t ]
$$

gives

$$
\begin{array}{r l} & {\widehat {f} _ {i k} \mathbf {E} _ {\omega_ {0} + \alpha , \mathbf {k} _ {0} + \mathbf {q}} = f _ {i k} (\omega_ {0} + \alpha , \mathbf {k} _ {0} + \mathbf {q}) \mathbf {E} _ {\omega_ {0} + \alpha , \mathbf {k} _ {0} + \mathbf {q}}} \\ & {\quad \cong \left[ f _ {i k} (\omega_ {0}, \mathbf {k} _ {0}) + \alpha \frac {\partial f _ {i k} (\omega_ {0} , \mathbf {k} _ {0})}{\partial \omega_ {0}} + \mathbf {q} \cdot \frac {\partial f _ {i k} (\omega_ {0} , \mathbf {k} _ {0})}{\partial \mathbf {k} _ {0}} \right] \mathbf {E} _ {\omega_ {0} + \alpha , \mathbf {k} _ {0} + \mathbf {q}}.} \end{array}
$$

Now carrying out the inverse summation of the Fourier components, substituting $f_{ik}(\omega, \mathbf{k}) = -i\omega \varepsilon_{ik}(\omega, \mathbf{k})$ and omitting the suffix 0 from $\omega_0$ and $\mathbf{k}_0$ , we find

$$
\frac {\partial D _ {i}}{\partial t} = - i \omega \varepsilon_ {i k} E _ {k} + \left[ \frac {\partial (\omega \varepsilon_ {i k})}{\partial \omega} \frac {\partial E _ {0 k}}{\partial t} - \omega \frac {\partial \varepsilon_ {i k}}{\partial \mathbf {k}} \cdot \mathbf {g r a d} E _ {0 k} \right] e ^ {i (\mathbf {k} \cdot \mathbf {r} - \omega t)}.\tag{3}
$$

The second term in the square brackets is the difference between this expression and (80.10). Substitution of (3) in (1) brings the latter to the energy conservation equation:

$$
\partial \overline {{U}} / \partial t = - \mathrm{div}   \overline {{S}},
$$

with $\overline{U}$ and $\overline{S}$ given by (103.14), (103.15).

---
