## 题面

> [中文第 3 卷 · §17 · 第 1 题 · 原书 PDF 第 60 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s17-problems.tex) / [英文第 3 卷 · §17 · 第 1 题 · 原书 PDF 第 66 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s17-problems.tex)

试求伽利略变换下波函数的变换规律。

## 解答

### 解题思路

先比较同一个自由粒子在两个参考系中的平面波相位。若相位差与粒子的动量无关，就能在任意波函数的平面波展开中把这个相位因子提出来。

### 推导

设参考系 $K'$ 相对于 $K$ 以恒定速度 $\mathbf V$ 运动，两系原点在 $t=0$ 重合。对同一时空点，有 $\mathbf r=\mathbf r'+\mathbf Vt$，两系的时间相同。质量为 $m$ 的自由粒子在两系中的平面波分别为

$$
\Psi(\mathbf r,t)=C\exp\left[\frac{i}{\hbar}(\mathbf p\cdot\mathbf r-Et)\right],
\qquad
\Psi'(\mathbf r',t)=C\exp\left[\frac{i}{\hbar}(\mathbf p'\cdot\mathbf r'-E't)\right].
$$

由速度变换可得 $\mathbf p=\mathbf p'+m\mathbf V$。再用自由粒子的动能 $E=\mathbf p^2/(2m)$，得到

$$
E=E'+\mathbf V\cdot\mathbf p'+\frac12mV^2,
\qquad V=|\mathbf V|.
$$

将坐标、动量和能量的变换一并代入相位，含有 $\mathbf V\cdot\mathbf p'$ 的两项恰好抵消。

$$
\begin{aligned}
\mathbf p\cdot\mathbf r-Et
&=(\mathbf p'+m\mathbf V)\cdot(\mathbf r'+\mathbf Vt)
-\left(E'+\mathbf V\cdot\mathbf p'+\frac12mV^2\right)t\\
&=\mathbf p'\cdot\mathbf r'-E't
+m\mathbf V\cdot\mathbf r'+\frac12mV^2t.
\end{aligned}
$$

相位差与 $\mathbf p'$ 无关，因此在任一固定时刻对波函数作平面波展开时，每个分量都乘以同一个相位因子。于是，取两系波函数的整体常相位一致，任意态都满足

$$
\boxed{
\Psi(\mathbf r,t)=
\exp\left[\frac{i}{\hbar}
\left(m\mathbf V\cdot\mathbf r-\frac12mV^2t\right)\right]
\Psi'(\mathbf r-\mathbf Vt,t)
}.
$$

若用 $\mathbf r'$ 写相位，右侧的波函数应取 $\Psi'(\mathbf r',t)$，以保证两系描述的是同一时空点。相位因子的模为 $1$，所以 $|\Psi(\mathbf r,t)|^2=|\Psi'(\mathbf r-\mathbf Vt,t)|^2$。

对于多粒子系统，每个坐标都作 $\mathbf r_j'=\mathbf r_j-\mathbf Vt$ 的变换。将多粒子波函数按各坐标作平面波展开，就得到总相位

$$
\Psi(\{\mathbf r_j\},t)=
\exp\left[\frac{i}{\hbar}\sum_j
\left(m_j\mathbf V\cdot\mathbf r_j-\frac12m_jV^2t\right)\right]
\Psi'(\{\mathbf r_j-\mathbf Vt\},t).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us apply the transformation to the wave function for free motion of a particle (a plane wave). Since any function $\Psi$ can be expanded in plane waves, this will also give the transformation law for any wave function.

The plane waves in the frames of reference K and $K'$ ( $K'$ moving with velocity V relative to K) are

$$
\Psi (\mathbf {r}, t) = \text { constant } \times e ^ {(i / h) - (\mathbf {p} \cdot \mathbf {r} - E t)},
$$

$$
\Psi^ {\prime \prime} (\mathbf {r} ^ {\prime}, t) = \text { constant } \times e ^ {(i / A) (P - r - E t)},
$$

where $r = r' + Vt$ ; the particle momenta and energies in the two frames are related by

$$
\mathbf {p} = \mathbf {p} ^ {\prime} + m \mathbf {V}, E = E ^ {\prime} + \mathbf {V}. \mathbf {p} ^ {\prime} + \frac {1}{2} m V ^ {2}
$$

(see Mechanics, §8). Substitution of these expressions in $\Psi$ gives

$$
\begin{array}{r l} \Psi (\mathbf {r}, t) & = \Psi^ {\prime} (\mathbf {r} ^ {\prime}, t) \exp \left[ \frac {i}{\hbar} (m \mathbf {V}. \mathbf {r} ^ {\prime} + \frac {1}{2} m V ^ {2} t) \right] \\ & = \Psi^ {\prime \prime} (\mathbf {r} - \mathbf {V} t, t) \exp \left[ \frac {i}{\hbar} (m \mathbf {V}. \mathbf {r} - \frac {1}{2} m V ^ {2} t) \right]. \end{array}\tag{1}
$$

This formula does not contain the parameters of the free motion of the particle, and gives the required general transformation law for the wave function of any state of the particle. For a system of particles, the exponent in (1) contains a summation over the particles.

[Source: Quantum Mechanics, §17, Problem 1, English PDF p. 66.]

---
