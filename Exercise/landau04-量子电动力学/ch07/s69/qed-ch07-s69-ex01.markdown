## 题面

> [中文第 4 卷 · §69 · 第 1 题 · 原书 PDF 第 289 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s69-problems.tex) / [英文第 4 卷 · §69 · 第 1 题 · 原书 PDF 第 287 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch07-ex-s69-problems.tex)

利用式 (69.6) 对双光子系统的可能状态进行分类。

## 解答

### 解题思路

双光子态既要满足玻色交换对称性，也要满足总角动量对螺旋性差的限制。先用这两个条件筛出允许的螺旋性组合，再将宇称算符对角化，就能按 $J^P$ 分类。

### 交换对称性和角动量限制

在双光子质心系中，两个光子的动量方向相反。用 $\psi_{JM;\lambda_1,\lambda_2}$ 表示总角动量为 $J$、固定轴投影为 $M$ 的角动量态，其中 $\lambda_1,\lambda_2=\pm1$。沿第一个光子的动量方向，总角动量投影为 $\Lambda=\lambda_1-\lambda_2$，所以

$$
J\ge|\lambda_1-\lambda_2|.
$$

式 (69.6) 给出的交换律为

$$
\hat X_{12}\psi_{JM;\lambda_1,\lambda_2}
=(-1)^J\psi_{JM;\lambda_2,\lambda_1}.
$$

物理态要求 $\hat X_{12}=+1$。两个光子螺旋性相同时，交换不改变螺旋性标签，因此 $++$ 和 $--$ 只在偶数 $J$ 时允许。两光子螺旋性相反时，$J$ 必须至少为 2，且允许的组合为

$$
\psi_{JM;+,-}+(-1)^J\psi_{JM;-,+}.
$$

偶数 $J$ 取对称组合，奇数 $J$ 取反对称组合。后者的螺旋性标签交换带来一个负号，恰好抵消奇数 $J$ 时交换律中的负号。

### 宇称和允许的 $J^P$

按式 (69.4) 的相位约定，双光子宇称变换为

$$
\hat P\psi_{JM;\lambda_1,\lambda_2}
=(-1)^J\psi_{JM;-\lambda_1,-\lambda_2}.
$$

对于相反螺旋性的允许组合，翻转两个螺旋性会再产生一个 $(-1)^J$，故其宇称恒为 $+1$。对于偶数 $J$ 的同螺旋性态，宇称互换 $++$ 和 $--$，因此

$$
\begin{aligned}
\psi_{JM;+,+}+\psi_{JM;-,-}&\quad\text{具有宇称 }+1,\\
\psi_{JM;+,+}-\psi_{JM;-,-}&\quad\text{具有宇称 }-1.
\end{aligned}
$$

每个 $J,M$ 的独立态数如下。

| 总角动量 $J$ | 正宇称态数 | 负宇称态数 |
|---|---:|---:|
| $0$ | 1 | 1 |
| $1$ | 0 | 0 |
| 偶数 $J\ge2$ | 2 | 1 |
| 奇数 $J\ge3$ | 1 | 0 |

$J=0$ 时只有 $\Lambda=0$ 的两种同螺旋性分量。$J=1$ 时，交换对称性排除了同螺旋性态，而相反螺旋性态需要 $|\Lambda|=2$，所以双光子系统没有 $J=1$ 态。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In this case $\lambda_1, \lambda_2 = \pm 1$ . For even $J (>0)$ , according to (69.6), three states symmetric in $\lambda_1, \lambda_2$ are allowed:

$$
(a) \psi_ {J M 1 1}, \quad (b) \psi_ {J M, - 1, - 1}, \quad (c) \psi_ {J M 1, - 1} + \psi_ {J M, - 1, 1}.
$$

For odd $J (>1)$ , one antisymmetric state is allowed:

$$
\psi_ {J M 1, - 1} - \psi_ {J M, - 1, 1}. \tag {d}
$$

States (c) and (d) also have a definite parity (+1): according to (69.4),

$$
\hat {P} \left(\psi_ {J M 1, - 1} \pm \psi_ {J M, - 1, 1}\right) = \pm (- 1) ^ {J} \left(\psi_ {J M 1, - 1} \pm \psi_ {J M, - 1, 1}\right);
$$

the factor $\pm (-1)^J = 1$ , since the upper sign refers to even values of $J$ and the lower sign to odd values. States (a) and (b) themselves have no definite parity, but even and odd states are obtained by taking the combinations

$$
\left(\mathbf {a} ^ {\prime}\right) \psi_ {J M 1 1} + \psi_ {J M, - 1, - 1}, \quad \left(\mathbf {b} ^ {\prime}\right) \psi_ {J M 1 1} - \psi_ {J M, - 1, - 1}.
$$

When $J = 0$ , only $\lambda_1 = \lambda_2$ is allowed by the condition $|\lambda_1 - \lambda_2| \leqslant J$ , so that state (c) does not occur, leaving one even and one odd state, (a') and (b'). Finally, if $J = 1$ , state (d), which is the only possible state for odd $J$ , is forbidden because it has $\lambda = 2 > J$ . Thus we arrive at the table (9.5) for the permissible states.

---
