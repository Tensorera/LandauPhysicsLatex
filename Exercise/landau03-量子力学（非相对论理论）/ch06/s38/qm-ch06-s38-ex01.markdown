## 题面

> [中文第 3 卷 · §38 · 第 1 题 · 原书 PDF 第 137 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex) / [英文第 3 卷 · §38 · 第 1 题 · 原书 PDF 第 150 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch06-ex-s38-problems.tex)

在与时间无关的非简并微扰理论中，求本征函数的二级修正 $\psi_n^{(2)}$。本征函数须归一化到二级精度。

## 解答

### 解题思路

将薛定谔方程投影到未扰动本征态上，先求二级修正中沿各个 $m\ne n$ 态的分量。沿原态的分量由归一化决定，因为一级修正的范数平方已经是二级量。

### 求与原态正交的分量

写 $\hat H=\hat H_0+\lambda\hat V$，用 $\lambda$ 标记微扰阶数。记 $\lvert m\rangle=\lvert\psi_m^{(0)}\rangle$，$V_{mk}=\langle m|\hat V|k\rangle$，并定义

$$
\Delta_{nm}=E_n^{(0)}-E_m^{(0)}=\hbar\omega_{nm}.
$$

展开 $|\psi_n\rangle=|n\rangle+\lambda|\psi_n^{(1)}\rangle+\lambda^2|\psi_n^{(2)}\rangle+\cdots$ 和 $E_n=E_n^{(0)}+\lambda E_n^{(1)}+\lambda^2 E_n^{(2)}+\cdots$，令 $c_m^{(j)}=\langle m|\psi_n^{(j)}\rangle$。选取相位，使 $\langle n|\psi_n\rangle$ 在 $\lambda=0$ 附近为实数且为正。一级归一化由此给出 $c_n^{(1)}=0$。一级薛定谔方程投影到各本征态上，得

$$
E_n^{(1)}=V_{nn},
\qquad
c_m^{(1)}=\frac{V_{mn}}{\Delta_{nm}}\quad(m\ne n).
$$

将二级方程投影到 $\langle m|$，对 $m\ne n$ 有

$$
\Delta_{nm}c_m^{(2)}
=\sum_{k\ne n}V_{mk}c_k^{(1)}-E_n^{(1)}c_m^{(1)}.
$$

代入一级结果，

$$
c_m^{(2)}
=\sum_{k\ne n}\frac{V_{mk}V_{kn}}{\Delta_{nm}\Delta_{nk}}
-\frac{V_{nn}V_{mn}}{\Delta_{nm}^2}.
$$

### 用归一化确定沿原态的分量

将 $\langle\psi_n|\psi_n\rangle=1$ 展开到二级，得到

$$
2\operatorname{Re}c_n^{(2)}+\langle\psi_n^{(1)}|\psi_n^{(1)}\rangle=0.
$$

在所选的相位下，$c_n^{(2)}$ 为实数。利用未扰动态的正交归一性，得

$$
c_n^{(2)}=-\frac12\sum_{m\ne n}
\frac{|V_{mn}|^2}{\Delta_{nm}^2}.
$$

合并各方向上的分量，二级修正为

$$
\begin{aligned}
\psi_n^{(2)}
={}&\sum_{m\ne n}\sum_{k\ne n}
\frac{V_{mk}V_{kn}}{\hbar^2\omega_{nm}\omega_{nk}}\,\psi_m^{(0)}
-\sum_{m\ne n}
\frac{V_{nn}V_{mn}}{\hbar^2\omega_{nm}^2}\,\psi_m^{(0)}
\\
&-\frac12\psi_n^{(0)}
\sum_{m\ne n}\frac{|V_{mn}|^2}{\hbar^2\omega_{nm}^2}.
\end{aligned}
$$

英文材料把前两项的基函数写成了 $\psi_n^{(0)}$，而这两项来自对 $\langle m|$ 的投影，基函数应为 $\psi_m^{(0)}$。频率 $\omega_{nm}$ 等于能量差除以 $\hbar$，从而 $\hbar\omega_{nm}$ 与矩阵元 $V_{mk}$ 都具有能量量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The coefficients $c_k^{(1)}$ ( $k \neq n$ ) are calculated from equations (38.4) with $k \neq n$ , written out up to terms of the second order, and the coefficient $c_n^{(2)}$ is chosen so that the function $\psi_n = \psi_n^{(0)} + \psi_n^{(1)} + \psi_n^{(2)}$ is normalized up to terms of the second order. As a result we find

$$
\psi_ {n} ^ {(2)} = \sum_ {m} ^ {\prime} \sum_ {k} ^ {\prime} \frac {V _ {m k} V _ {k n}}{\hbar^ {2} \omega_ {n k} \omega_ {n m}} \psi_ {n} ^ {(0)} - \sum_ {m} ^ {\prime} \frac {V _ {n n} V _ {m n}}{\hbar^ {2} \omega_ {n m} {} ^ {2}} \psi_ {n} ^ {(0)} - \frac {1}{2} \psi_ {n} ^ {(0)} \sum_ {m} ^ {\prime} \frac {| V _ {m n} | ^ {2}}{\hbar^ {2} \omega_ {n m} {} ^ {2}},
$$

where we have introduced the frequencies

$$
\omega_ {n m} = (E _ {n} ^ {(0)} - E _ {m} ^ {(0)}) \hbar
$$

[Source: Quantum Mechanics, §38, Problem 1, English PDF p. 150.]

---
