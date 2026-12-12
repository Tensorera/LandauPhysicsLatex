## 题面

> [中文第 4 卷 · §60 · 第 2 题 · 原书 PDF 第 251 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex) / [英文第 4 卷 · §60 · 第 2 题 · 原书 PDF 第 248 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex)

在上一题的自由取向散射中，把入射线偏振光改为自然光，即给定传播方向上的非偏振光。分别求标量、对称无迹和反对称散射的角分布，以及散射平面内与垂直于散射平面的线偏振强度之比。

## 解答

### 解题思路

把自然光看成沿同一入射方向传播的两个等强、互不相干的正交线偏振分量。分别求它们在给定出射偏振上的投影，平均后代入各型散射的偏振权重。

### 入射偏振平均

设入射、散射方向为 $\mathbf n,\mathbf n'$，夹角为 $\theta$。两种正交入射偏振的平均满足

$$
\langle e_i e_j^*\rangle=\frac12(\delta_{ij}-n_i n_j).
$$

对任一实的单位出射偏振矢量 $\mathbf e'$，有 $u=q=|\mathbf e'\cdot\mathbf e|^2$，所以

$$
\overline u=\overline q=\frac12\bigl(1-|\mathbf e'\cdot\mathbf n|^2\bigr).
$$

散射平面内的横向偏振 $\mathbf e'_\parallel$ 与 $\mathbf n$ 的点积模为 $\sin\theta$。垂直于散射平面的偏振 $\mathbf e'_\perp$ 与 $\mathbf n$ 正交。因此

$$
\overline u_\parallel=\tfrac12\cos^2\theta,\qquad
\overline u_\perp=\tfrac12.
$$

取向平均后的体系关于散射平面具有反射对称性，两个偏振分量的交叉项在反射下变号，因而为零。这两个方向就是散射光的线偏振主轴。

### 三种散射的强度和偏振比

上一题得到的权重 $F_0=u$、$F_s=1+q-2u/3$ 和 $F_a=1-q$ 都对 $u,q$ 线性，可以直接代入偏振平均值。为便于比较，每一行的两个权重同时乘以相同常数，得到

| 散射类型 | $I_\parallel$ 的相对权重 | $I_\perp$ 的相对权重 |
|---|---:|---:|
| 标量 | $\cos^2\theta$ | $1$ |
| 对称无迹 | $6+\cos^2\theta$ | $7$ |
| 反对称 | $1+\sin^2\theta$ | $1$ |

将 $I=I_\parallel+I_\perp$ 归一化到方向平均为 $1$，并用 $\langle\cos^2\theta\rangle=1/3$，得到

$$
\begin{array}{c|c|c}
\text{散射类型}&I(\theta)&I_\parallel/I_\perp\\ \hline
\text{标量}&\dfrac34(1+\cos^2\theta)&\cos^2\theta\\[4pt]
\text{对称无迹}&\dfrac{3}{40}(13+\cos^2\theta)&
\dfrac{6+\cos^2\theta}{7}\\[5pt]
\text{反对称}&\dfrac38(2+\sin^2\theta)&1+\sin^2\theta
\end{array}
$$

正向和反向散射时两分量等强，这与这两个方向上任一横向轴都可作为偏振基底一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Formula (60.7) can be applied to natural (unpolarized) incident light by the substitution

$$
e _ {i} e _ {k} ^ {*} \rightarrow \frac {1}{2} (\delta_ {i k} - n _ {i} n _ {k}),
$$

which corresponds to averaging over the direction of polarization e with a given direction of incidence n. The scattered light will be partly polarized, and from considerations of symmetry it is evident that its two independent components will be linearly polarized in the scattering plane of n and $n'$ (intensity $I_{\parallel}$ ) and perpendicularly to this plane (intensity $I_{\perp}$ ). The scattering angle between n and $n'$ will be denoted by $\vartheta$ .

For scalar scattering

$$
I = I _ {\perp} + I _ {\parallel} = \frac {3}{4} (1 + \cos^ {2} \vartheta), \quad I _ {\parallel} / I _ {\perp} = \cos^ {2} \vartheta .
$$

For symmetric scattering

$$
I = \frac {3}{4 0} (1 3 + \cos^ {2} \vartheta), \quad I _ {\parallel} / I _ {\perp} = (6 + \cos^ {2} \vartheta) / 7.
$$

For antisymmetric scattering

$$
I = \frac {3}{8} (2 + \sin^ {2} \vartheta), \quad I _ {\|} / I _ {\perp} = 1 + \sin^ {2} \vartheta .
$$

---
