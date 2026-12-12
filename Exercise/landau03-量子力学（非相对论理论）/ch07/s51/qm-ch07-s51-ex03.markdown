## 题面

> [中文第 3 卷 · §51 · 第 3 题 · 原书 PDF 第 188 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex) / [英文第 3 卷 · §51 · 第 3 题 · 原书 PDF 第 204 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch07-ex-s51-problems.tex)

与第 1 题相同，只求非谐振子两个能量态之间跃迁矩阵元的准经典指数因子。势能为
$$
U(x)=\frac{m\omega^2}{2}x^2+\beta x^4,
$$
其中 $\beta>0$，两态能量满足
$$
\hbar\omega\ll E_1<E_2\ll\frac{m^2\omega^4}{\beta}.
$$

## 解答

### 解题思路

两态作用量中与能量无关的部分在取差时抵消。最大的对数来自两转向点之外、四次项尚未占优的区域，在那里禁区动量对能量的导数约为 $-1/(\omega|x|)$。

### 找到作用量差中的大对数

势能为偶函数。设 $a(E)>0$ 满足 $U(a(E))=E$，定义右侧禁区的截断作用量
$$
\mathcal A(E;L)=\int_{a(E)}^L\sqrt{2m[U(x)-E]}\,\mathrm dx.
$$
将本节的准经典矩阵元公式用于有限运动时，两个禁区端点取在 $x\to+\infty$ 和 $x\to-\infty$。由空间对称性，两端各自给出相同的作用量差 $\mathcal A(E_1;L)-\mathcal A(E_2;L)$。这里相加的是矩阵元的贡献。若算符和两态的宇称使这两个贡献相消，矩阵元为零。

用能量导数取差，可以直接消去单个作用量在 $L\to\infty$ 时的发散部分。由于动量在转向点为零，微分没有下限项，故
$$
-\lim_{L\to\infty}\frac{\partial\mathcal A(E;L)}{\partial E}
=m\int_{a(E)}^\infty\frac{\mathrm dx}{\sqrt{2m[U(x)-E]}}.
$$
转向点和四次项开始显著的坐标尺度分别为
$$
a(E)\simeq\sqrt{\frac{2E}{m\omega^2}},\qquad
x_b\sim\sqrt{\frac{m\omega^2}{\beta}}.
$$
在 $a(E)\ll x\ll x_b$ 内，$m\omega^2 x^2/2$ 同时远大于 $E$ 和 $\beta x^4$，所以上式的被积式近似为 $1/(\omega x)$。在靠近转向点的一段，平方根奇性可积。进入四次项占优的区域后，被积式按 $x^{-2}$ 衰减。这两段均只贡献 $O(1/\omega)$，大对数由中间区间给出。令 $E_b=m^2\omega^4/\beta$，有
$$
-\frac{\partial\mathcal A}{\partial E}
=\frac{1}{\omega}\ln\frac{x_b}{a(E)}+O(1/\omega)
=\frac{1}{2\omega}\ln\frac{E_b}{E}+O(1/\omega).
$$

### 写出能量形式和量子数形式

在 $E_1$ 到 $E_2$ 之间积分。利用 $\int\ln(E_b/E)\,\mathrm dE=E\ln(E_b/E)+E$，并保留对数增强的项，得到
$$
\ln |f_{12}|\big|_{\text{指数}}
=
-\frac{1}{2\hbar\omega}
\left[E_2\ln\frac{E_b}{E_2}-E_1\ln\frac{E_b}{E_1}\right]
+O\!\left(\frac{E_2-E_1}{\hbar\omega}\right).
$$
因此在对数精度下，
$$
\boxed{
|f_{12}|\sim
\exp\left[
-\frac{E_2}{2\hbar\omega}\ln\frac{m^2\omega^4}{\beta E_2}
+\frac{E_1}{2\hbar\omega}\ln\frac{m^2\omega^4}{\beta E_1}
\right]
}.
$$
这里对近似的对数积分应在 $a(E)$ 与 $x_b$ 附近截断。中文 OCR 的“舍去”容易误读为丢掉整个积分，实际保留的正是这段积分给出的大对数。上下限若相差一个数量级为 $1$ 的常数倍，只改变上式中未保留的项。

在上述能量范围内，振子接近简谐，且量子数很大，可取 $n_i\simeq E_i/(\hbar\omega)$。代入并整理得到
$$
\boxed{
|f_{12}|\sim
\frac{n_2^{\,n_2/2}}{n_1^{\,n_1/2}}
\left(\frac{\beta\hbar}{m\omega^3}\right)^{(n_2-n_1)/2}
}.
$$
这一写法给出的是大对数控制的衰减。还要求 $f(x)$ 在大 $|x|$ 处增长得足够慢，使其增长本身不改变该指数。若 $f(x)$ 是多项式，按英文题解给出的尺度条件，其次数应远小于 $n_2-n_1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The generalization of the analysis given in the text to the case of finite motion shows that (51.6) remains valid. As $x_{0}$ we must take the points $x \to \pm\infty$ , both of which give contributions of the same order. Then

$$
f _ {1 2} \sim \exp \left(- \frac {1}{\hbar} \left[ \int_ {e _ {2}} ^ {- \pi} \sqrt {[ 2 m (U - E _ {2}) ]} d x - \int_ {a _ {1}} ^ {- \pi} \sqrt {[ 2 m (U - E _ {1}) ]} d x \right]\right).
$$

With the condition (1), the main contribution comes from the range

$$
\sqrt {\left(E _ {1} / m \omega^ {2}\right)}, \quad \sqrt {\left(E _ {2} / m \omega^ {2}\right)} \ll | x | \ll \sqrt {(m \omega^ {2} / \beta)},\tag{2}
$$

in which

$$
\frac {1}{2} m \omega^ {2} x ^ {2} \gg E _ {1}, E _ {2}, \beta x ^ {4}.
$$

Expanding the exponent in powers of $E_{12} / U$ (the zero-order terms cancel) and neglecting $\beta x^4$ , we have

$$
f _ {1 2} \sim \exp \left(- \frac {E _ {2}}{\hbar \omega} \int \frac {\mathrm{d} | x |}{| x |} + \frac {E _ {1}}{\hbar \omega} \int \frac {\mathrm{d} | x |}{| x |}\right).
$$

The logarithmically divergent integrals are to be cut off at the ends of the range (2): $x \sim \sqrt{(m\omega^2 / \beta)}$ above and $x \sim a_2 \sim \sqrt{E_2 / m\omega^2}$ , $x \sim a_1 \sim \sqrt{E_1 / m\omega^2}$ below. The result is

$$
f _ {1 2} \sim \exp \left(- \frac {E _ {2}}{2 \hbar \omega} \log \frac {m ^ {2} \omega^ {4}}{\beta E _ {2}} + \frac {E _ {1}}{2 \hbar \omega} \log \frac {m ^ {2} \omega^ {4}}{\beta E _ {1}}\right).
$$

With the state numbers $n_1 \approx (E_1 / \hbar \omega_1, n_2 \approx (E_2 / \hbar \omega_2)$ , we can write this as

$$
f _ {1 2} \sim \frac {n _ {2} ^ {n _ {1} - 2}}{n _ {1} ^ {n _ {1} - 2}} \left(\frac {\beta \hbar}{m \omega^ {3}}\right) ^ {n _ {1} - n _ {2} - 2}
$$

Since large values of x are important in the solution, the result is valid if $f(x)$ does not increase too rapidly at infinity. If $f(x)$ is a polynomial, its degree must be much less than $n_{2}-n_{1}$ .

[Source: Quantum Mechanics, §51, Problem 3, English PDF pp. 204–205.]

---
