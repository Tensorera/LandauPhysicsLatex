## 题面

> [中文第 8 卷 · §103 · 第 1 题 · 原书 PDF 第 464 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s103-problems.tex) / [英文第 8 卷 · §103 · 第 1 题 · 原书 PDF 第 375 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch12-ex-s103-problems.tex)

对于各向同性介质，求通常的介电函数 $\varepsilon(\omega)$、磁导率 $\mu(\omega)$ 与计及空间色散时的纵向、横向介电函数 $\varepsilon_l(\omega,k)$、$\varepsilon_t(\omega,k)$ 在 $k\to0$ 时的关系。

## 解答

### 解题思路

两种介质描述都必须给出同一个平均微观电流。先用法拉第定律把磁化电流写成电场的函数，再分别比较平行和垂直于 $\mathbf k$ 的电流，就能看出 $\varepsilon$ 和 $\mu$ 各自出现在哪一阶。

### 比较纵向和横向电流

采用高斯单位制，取单色场的相位为 $e^{\mathrm{i}(\mathbf k\cdot\mathbf r-\omega t)}$，并在固定 $\omega\ne0$ 时令 $k=|\mathbf k|\to0$。将电场分解为

$$
\mathbf E_l=\frac{\mathbf k(\mathbf k\cdot\mathbf E)}{k^2},
\qquad
\mathbf E_t=\mathbf E-\mathbf E_l.
$$

把全部物质电流纳入介电张量时，式 (103.5) 给出平均微观电流

$$
\overline{\mathbf j}
=-\frac{\mathrm{i}\omega}{4\pi}
\left[(\varepsilon_l-1)\mathbf E_l
+(\varepsilon_t-1)\mathbf E_t\right].
$$

采用局域的 $\mathbf D=\varepsilon\mathbf E$、$\mathbf B=\mu\mathbf H$ 时，式 (79.3) 将同一电流写成极化电流和磁化电流之和

$$
\overline{\mathbf j}
=-\frac{\mathrm{i}\omega}{4\pi}(\varepsilon-1)\mathbf E
+\frac{\mathrm{i}c}{4\pi}(\mu-1)\mathbf k\times\mathbf H .
$$

法拉第定律给出 $\mathbf k\times\mathbf E=(\omega/c)\mathbf B$，因而

$$
\mathbf k\times\mathbf H
=\frac{c}{\omega\mu}\mathbf k\times(\mathbf k\times\mathbf E)
=-\frac{ck^2}{\omega\mu}\mathbf E_t.
$$

比较两种电流表达式中 $\mathbf E_l$ 和 $\mathbf E_t$ 的系数，得到局域 $\varepsilon,\mu$ 模型所对应的介电函数

$$
\varepsilon_l(\omega,k)=\varepsilon(\omega),
\qquad
\varepsilon_t(\omega,k)=\varepsilon(\omega)
+\frac{c^2k^2}{\omega^2}
\left(1-\frac{1}{\mu(\omega)}\right).
$$

磁化电流只改变横向响应。两种响应在零波矢处有共同极限，而磁导率要从它们的二阶差值中读取。在上述局域模型下，

$$
\lim_{k\to0}\varepsilon_l(\omega,k)
=\lim_{k\to0}\varepsilon_t(\omega,k)
=\varepsilon(\omega),
\qquad
1-\frac{1}{\mu(\omega)}
=\frac{\omega^2}{c^2}\lim_{k\to0}
\frac{\varepsilon_t(\omega,k)-\varepsilon_l(\omega,k)}{k^2}.
$$

英文材料的差商中重复出现了 $\varepsilon_t$。电流比较表明，分子应为 $\varepsilon_t-\varepsilon_l$，其顺序由上面双重叉积的负号确定。

### 二阶空间色散与磁导率的适用范围

一般介质还可能有局域模型之外的二阶修正。若将这些修正分别写成 $a_lk^2$、$a_tk^2$，实际的二阶差商就是

$$
\lim_{k\to0}\frac{\varepsilon_t-\varepsilon_l}{k^2}
=\frac{c^2}{\omega^2}\left(1-\frac{1}{\mu}\right)+a_t-a_l.
$$

因此，用差商定义有效磁导率时，其他纵横响应的二阶差异也会被吸收到这个参数中。若磁性贡献占主导，差商才可近似用来提取局域磁导率。例如，若 $a_l,a_t$ 在低频保持有限，而 $1-1/\mu$ 趋于非零值，磁性对应的 $k^2$ 系数就会因 $\omega^{-2}$ 因子而在低频占优。高频下缺少这种增强，通常应直接使用 $\varepsilon_l(\omega,k)$ 和 $\varepsilon_t(\omega,k)$ 描述空间色散。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We compare the expressions for the averaged microscopic current $\bar{\rho}\overline{\nu}$ in the forms (103.5) and (79.3). For a monochromatic field, we have in the first case

$$
\overline {{\rho v _ {i}}} = - \mathrm{i} \omega [ \varepsilon_ {i k} (\omega , \mathbf {k}) - \delta_ {i k} ] E _ {k} / 4 \pi ,
$$

and in the second case

$$
\overline {{\rho \mathbf {v}}} = - i \omega [ \varepsilon (\omega) - 1 ] \mathbf {E} / 4 \pi + i c [ \mu (\omega) - 1 ] \mathbf {k} \times \mathbf {H} / 4 \pi .
$$

Substituting in the first $\varepsilon_{ik}(\omega, \mathbf{k})$ from (103.12), and in the second $\mathbf{H} = ck \times \mathbf{E}/\omega\mu$ in accordance with Maxwell's equation, and equating the two expressions (for $k \to 0$ ), we find

$$
1 - \frac {1}{\mu (\omega)} = \frac {\omega^ {2}}{c ^ {2}} \lim _ {k \rightarrow 0} \frac {\varepsilon_ {t} (\omega , k) - \varepsilon_ {t} (\omega , k)}{k ^ {2}}
$$

by comparing the terms in $\mathbf{k}(\mathbf{k}\cdot\mathbf{E})$ . Together with (101.13), this gives the required relation

---
